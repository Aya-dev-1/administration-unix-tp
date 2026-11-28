# TP n°5 : Intégration dans les réseaux sous Linux

**Module :** Administration Unix (4IIR)
**Environnement :** Red Hat Enterprise Linux 9.9 (VM VMware, NAT)
**Outils :** `ip` (iproute2), `nmcli`, `nmtui`, fichiers de configuration réseau

---

## Objectifs

- Configurer et observer les interfaces réseau avec la commande classique `ip`.
- Gérer des connexions **persistantes** avec NetworkManager (`nmcli`, `nmtui`).
- Comprendre la différence entre **périphérique (device)** et **connexion (profil)**.
- Explorer les fichiers de configuration réseau (`resolv.conf`, `.nmconnection`, `hostname`, `hosts`).

---

## 0. Configuration initiale

Avant toute modification, on relève la configuration de départ pour pouvoir y revenir.

```bash
ip a
ip route show
nmcli connection show
cat /etc/resolv.conf
```

| Paramètre | Valeur |
|---|---|
| Interface (device) | `ens160` (nom alternatif `enp3s0`) |
| Connexion (profil NM) | `ens160` |
| Adresse MAC | `00:0c:29:a0:7b:45` (préfixe `00:0c:29` = VMware) |
| IPv4 | `192.168.216.133/24`, obtenue par **DHCP** |
| Passerelle | `192.168.216.2` (routeur NAT de VMware) |
| DNS | `192.168.216.2` |

![Configuration initiale](captures/01-config-initiale.png)

**Sauvegarde du profil avant modification :**
```bash
nmcli connection show ens160 > /root/backup-ens160.txt
cp /etc/NetworkManager/system-connections/ens160.nmconnection /root/
```

![Sauvegarde](captures/01b-sauvegarde-config.png)

---

## Atelier 1 : La commande `ip`

`ip` fait partie du paquet **iproute2**, qui remplace l'ancien `ifconfig` (net-tools). Elle agit **directement sur le noyau**, et ses modifications **ne sont pas persistantes** : elles sont perdues au redémarrage ou dès que NetworkManager réapplique un profil.

### 1.1 Lister les interfaces : `ip a`

```bash
ip a        # équivalent de : ip addr show
```

![ip a](captures/00-nom-interface.png)

![Analyse de la sortie](captures/00b-explication-interface.png)

**Lecture de la sortie :**

| Élément | Signification |
|---|---|
| `lo` | Interface de boucle locale, `127.0.0.1/8` |
| `<BROADCAST,MULTICAST,UP,LOWER_UP>` | `UP` : activée par l'admin ; `LOWER_UP` : lien physique présent |
| `state UP` | État de l'interface |
| `link/ether` | Adresse MAC |
| `inet 192.168.216.133/24` | Adresse IPv4 et masque (/24 = 255.255.255.0) |
| `brd 192.168.216.255` | Adresse de broadcast |
| `dynamic` + `valid_lft 1766sec` | Adresse obtenue par **DHCP**, avec un bail limité dans le temps |
| `noprefixroute` | La route est gérée par **NetworkManager**, pas créée automatiquement par le noyau |
| `inet6 fe80::...` `scope link` | Adresse IPv6 lien-local |

### 1.2 Désactiver l'interface

```bash
ip link set ens160 down
ip a
ping -c 3 8.8.8.8
```

![link down](captures/02-link-down.png)

**Observations :**
- Les flags `UP,LOWER_UP` disparaissent et l'interface passe en `state DOWN`.
- **L'adresse IPv4 reste affichée**, mais elle est inutilisable : le noyau a supprimé les routes qui passent par `ens160`.
- Le ping renvoie `Network is unreachable`, parce qu'il n'existe plus aucune route vers la destination.
- L'IPv6 passe en `tentative`, car la vérification d'adresse dupliquée (DAD) ne peut pas aboutir sans lien.

### 1.3 Réactiver l'interface

```bash
ip link set ens160 up
ip a
ip route show
ping -c 3 8.8.8.8
```

![link up](captures/03-link-up.png)

**Observations :**
- `state UP` revient.
- Le bail DHCP repasse à environ 1800 s : **NetworkManager a détecté le retour du lien et renouvelé le bail DHCP**.
- La route par défaut `via 192.168.216.2 proto dhcp` est recréée par NetworkManager. `ip link set up` ne réactive que le lien, il ne recrée pas la configuration.

### 1.4 Ajouter une adresse IP temporaire

```bash
ip addr add 192.168.1.200/24 dev ens160
ip a show ens160
ip route show
```

![ip addr add](captures/04-ip-add.png)

**Une interface peut porter plusieurs adresses IP.** L'ancienne adresse est conservée.

| | IP DHCP `192.168.216.133` | IP ajoutée `192.168.1.200` |
|---|---|---|
| `dynamic` | oui | non |
| `valid_lft` | décompte | `forever` |
| `brd` | présent | **absent** (il faut ajouter `brd +` pour le calculer) |
| `noprefixroute` | oui (NM) | non : le noyau crée la route lui-même |

Le noyau ajoute automatiquement la route `192.168.1.0/24 dev ens160 proto kernel`.

### 1.5 Supprimer l'adresse ajoutée

```bash
ip addr del 192.168.1.200/24 dev ens160
ip a show ens160
ip route show
```

![ip addr del](captures/05-ip-del.png)

L'adresse et la route `192.168.1.0/24` disparaissent ensemble.

### 1.6 Passerelle par défaut

Comme le demande l'énoncé, on utilise l'IP de l'interface elle-même comme passerelle :

```bash
ip route add default via 192.168.216.133
ip route show
ping -c 3 8.8.8.8
```

![route add + show + ping](captures/06-route-add-show.png)

**Observations :**
- **Aucune erreur** : la route DHCP existante a une métrique de `100`, alors que la nouvelle route a une métrique de `0` par défaut. Les métriques étant différentes, le noyau accepte les deux. Le message `RTNETLINK answers: File exists` n'apparaît que si la métrique est identique.
- On obtient **deux routes par défaut**, et le noyau choisit celle qui a la **métrique la plus basse**.
- Le ping échoue avec `From 192.168.216.133 ... Destination Host Unreachable` : la machine s'envoie les paquets à elle-même. Comme elle n'est pas un routeur, elle ne peut pas les faire suivre.

> **Conclusion :** la passerelle doit être un **routeur réel** du réseau (`192.168.216.2`). Avec une mauvaise passerelle, on perd l'accès à Internet, mais le réseau local continue de fonctionner grâce à la route `192.168.216.0/24`.

**Restauration :**
```bash
ip route del default via 192.168.216.133
```

![Restauration](captures/07-restauration-atelier1.png)

---

## Atelier 2 : NetworkManager et `nmcli`

### Device ou connexion ?

| | **Device (périphérique)** | **Connexion (profil)** |
|---|---|---|
| Nature | Matériel physique ou virtuel | Configuration logicielle |
| Exemples | `ens160`, `lo`, `wlan0` | `ens160`, `ens160-static`, `ens160-dhcp` |
| Contenu | — | IP, masque, passerelle, DNS, méthode |
| Identifiant | Nom de l'interface | **UUID** (le nom n'est qu'un libellé) |
| Relation | Un device peut avoir **plusieurs** profils | Un **seul** profil est actif à la fois par device |
| Commande | `nmcli device ...` | `nmcli connection ...` |

Dans ce TP, le profil et le device s'appellent tous les deux `ens160`, mais ce sont deux objets différents.

### 2.1 État des périphériques

```bash
nmcli device status
```

- `ens160` est `connected` avec le profil `ens160`.
- `lo` est `connected (externally)` : l'interface fonctionne, mais elle est configurée en dehors de NetworkManager, par le noyau.

### 2.2 et 2.3 Déconnecter puis reconnecter le device

```bash
nmcli device disconnect ens160
nmcli device status
ip a show ens160
ping -c 3 8.8.8.8

nmcli device connect ens160
```

![device status + disconnect](captures/08-nmcli-device-status-disconnect.png)
![connect](captures/09-nmcli-connect.png)

**Comparaison importante :**

| | `ip link set ens160 down` | `nmcli device disconnect ens160` |
|---|---|---|
| État du lien | `DOWN` | **reste `UP,LOWER_UP`** |
| Adresse IP | reste affichée | **supprimée** |
| Niveau d'action | matériel / noyau | logique : NM **désactive le profil** |

À la reconnexion, NM réactive le profil grâce à son UUID (`successfully activated with '6e9e2bec-...'`).

### 2.4 Lister les profils

```bash
nmcli connection show
```

![connection show](captures/10-nmcli-connection-show.png)

### 2.5 et 2.6 Passer le profil en IP statique

```bash
nmcli connection modify ens160 ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 ipv4.dns 8.8.8.8 ipv4.method manual
nmcli connection show ens160 | grep ipv4
```

![modify](captures/11-nmcli-modify.png)
![vérification](captures/12-nmcli-modify-verif.png)

> ⚠️ **`modify` enregistre le profil sans l'appliquer.** Tant que le profil n'est pas réactivé, `ip a` affiche toujours l'ancienne IP.

### 2.7 et 2.8 Appliquer : `down` puis `up`

```bash
nmcli connection down ens160
nmcli connection up ens160
ip a show ens160
ip route show
cat /etc/resolv.conf
ping -c 3 8.8.8.8
```

![down](captures/13-connection-down.png)
![up statique](captures/14-connection-up-static.png)

| | Avant (DHCP) | Après (statique) |
|---|---|---|
| IP | `192.168.216.133/24 dynamic` | `192.168.1.100/24`, sans `dynamic` |
| Durée de validité | bail | `forever` |
| Route par défaut | `via 192.168.216.2 proto dhcp` | `via 192.168.1.1 proto static` |
| DNS (`resolv.conf`) | `192.168.216.2` | `8.8.8.8`, réécrit automatiquement par NM |

- Cette fois, `brd` est calculé automatiquement par NetworkManager, contrairement à `ip addr add`.
- Le ping échoue, car la passerelle `192.168.1.1` n'existe pas sur le réseau VMware.
- **Cette configuration est persistante** : elle est écrite dans le fichier `.nmconnection` et survit à un reboot.

### 2.9 à 2.11 Retour en DHCP : le piège de la double IP

```bash
nmcli connection modify ens160 ipv4.method auto
nmcli connection show ens160 | grep -E "ipv4.method|ipv4.addresses|ipv4.gateway|ipv4.dns"
nmcli networking off
nmcli networking on
ip a show ens160
ip route show
```

![modify auto](captures/15-modify-auto.png)
![double IP](captures/16-double-ip.png)

**Observations :**
- `ipv4.method` passe à `auto`, mais **`ipv4.addresses`, `ipv4.gateway` et `ipv4.dns` gardent leurs anciennes valeurs**.
- L'interface se retrouve avec **deux IP** : `192.168.1.100` (statique, restée dans le profil) et `192.168.216.133` (DHCP).
- La route par défaut reste `via 192.168.1.1` : quand `ipv4.gateway` est défini, il est **prioritaire sur la passerelle fournie par le DHCP**. Il n'y a toujours pas d'accès à Internet.

**Nettoyage :**
```bash
nmcli connection modify ens160 ipv4.gateway ""
nmcli connection modify ens160 -ipv4.addresses 192.168.1.100/24   # « - » retire une valeur, « + » en ajoute une
nmcli connection modify ens160 ipv4.dns ""
nmcli networking off
nmcli networking on
```

![DHCP restauré](captures/17-dhcp-restaure.png)

Résultat : une seule IP `192.168.216.133 dynamic`, la route `via 192.168.216.2 proto dhcp`, le DNS VMware et un ping qui répond.

> **À retenir :** pour repasser de statique à DHCP, il faut changer la méthode **et** vider les adresses, la passerelle et le DNS.

---

### Application : deux profils pour la même carte

```bash
nmcli connection add type ethernet con-name "ens160-static" ifname ens160 \
  ipv4.addresses 192.168.1.100/24 ipv4.gateway 192.168.1.1 \
  ipv4.dns "8.8.8.8,1.1.1.1" ipv4.method manual

nmcli connection add type ethernet con-name "ens160-dhcp" ifname ens160 ipv4.method auto

nmcli connection show
```

![add + trois profils](captures/18-connection-add-trois-profils.png)

| Option | Rôle |
|---|---|
| `type ethernet` | Type de connexion |
| `con-name` | Nom du profil |
| `ifname` | Device auquel le profil est rattaché |
| `ipv4.method manual / auto` | IP statique ou DHCP |

On obtient trois profils `ethernet` pour le même device, mais **un seul possède une valeur dans la colonne `DEVICE`**.

**Bascule entre les profils :**
```bash
nmcli connection up ens160-static     # IP 192.168.1.100, pas d'Internet
nmcli connection up ens160-dhcp       # IP 192.168.216.133, Internet OK
nmcli connection down ens160-dhcp
nmcli device status
```

![up static](captures/19-up-static.png)
![up dhcp](captures/20-up-dhcp.png)
![down](captures/21-down.png)

**Observations :**
1. **Un seul profil actif par device** : activer un profil désactive automatiquement le précédent.
2. **Autoconnect** : après `down ens160-dhcp`, NetworkManager a **réactivé tout seul `ens160-static`**, parce que les profils ont `connection.autoconnect: yes` par défaut. NM ne laisse pas un device sans profil si un profil éligible existe.
3. **L'adresse IPv6 change selon le profil** :

| Profil | `addr-gen-mode` | IPv6 lien-local |
|---|---|---|
| `ens160` (créé à l'installation) | `eui64` | `fe80::20c:29ff:fea0:7b45`, construite à partir de la MAC |
| `ens160-static` / `ens160-dhcp` | `default`, soit stable-privacy | `fe80::c131:...` / `fe80::5eda:...`, sans révéler la MAC |

**EUI-64 :** MAC `00:0c:29:a0:7b:45` → on insère `ff:fe` au milieu → on inverse le 7ᵉ bit (`00` devient `02`) → `020c:29ff:fea0:7b45`, ce qui donne `fe80::20c:29ff:fea0:7b45`.

---

### Alternative : `nmtui`

```bash
nmtui
```

Navigation : flèches, `Tab`, `Entrée`. Les boutons `<Cancel>` et `<OK>` sont côte à côte, on passe de l'un à l'autre avec la **flèche droite**.

Menus : **Edit a connection**, **Activate a connection**, **Set system hostname**.

**Démonstration que nmtui, nmcli et les fichiers partagent les mêmes profils :**
- **nmtui → nmcli** : `ens160-dhcp` activé dans nmtui apparaît aussitôt comme actif dans `nmcli connection show`.
- **nmcli → fichier → nmtui** : le DNS modifié avec nmcli est écrit dans le fichier et visible dans nmtui.

```bash
nmcli connection modify ens160-static ipv4.dns "9.9.9.9,1.1.1.1"
nmcli connection show ens160-static | grep ipv4.dns     # 9.9.9.9,1.1.1.1
grep dns /etc/NetworkManager/system-connections/ens160-static.nmconnection   # dns=9.9.9.9;1.1.1.1;
```

![nmtui activate dhcp](captures/23-nmtui-activate-dhcp.png)
![vérification nmcli](captures/22-nmtui-activate-verify.png)
![nmtui réactivation](captures/24-nmtui-reactive.png)
![nmcli modify dns](captures/22b-nmcli-modify-dns.jpeg)

---

## Atelier 3 : Fichiers de configuration réseau

### 3.1 `/etc/resolv.conf`

```bash
cat /etc/resolv.conf
```
```
# Generated by NetworkManager
search localdomain
nameserver 192.168.216.2
```

![resolv.conf](captures/25-resolv-conf.png)

- `nameserver` : serveur DNS utilisé pour la résolution de noms.
- `search` : domaine ajouté automatiquement aux noms courts.
- Le fichier est **réécrit par NetworkManager** (on l'a vu passer à `8.8.8.8` en mode statique). Il ne faut pas le modifier à la main : il faut modifier `ipv4.dns` du profil.

### 3.2 `/etc/NetworkManager/system-connections/`

```bash
ls -l /etc/NetworkManager/system-connections/
```
```
-rw-------. 1 root root 189 ens160-dhcp.nmconnection
-rw-------. 1 root root 203 ens160.nmconnection
-rw-------. 1 root root 281 ens160-static.nmconnection
```

![system-connections](captures/26-system-connections.png)

- **Un fichier `.nmconnection` par profil.**
- Permissions `-rw-------` root : ces fichiers peuvent contenir des secrets (Wi-Fi, VPN). Le `.` final indique un contexte SELinux.

**Contenu de `ens160-static.nmconnection` :**
```ini
[connection]
id=ens160-static
uuid=af18957c-a2f3-4092-81bc-69417f996822
type=ethernet
interface-name=ens160
timestamp=1795882168

[ethernet]

[ipv4]
address1=192.168.1.100/24
dns=9.9.9.9;1.1.1.1;
gateway=192.168.1.1
method=manual

[ipv6]
addr-gen-mode=default
method=auto

[proxy]
```

![nmconnection static](captures/27-nmconnection-static.png)
![nmconnection dhcp + ens160](captures/28-nmconnection-dhcp-ens160.png)

| Section | Contenu |
|---|---|
| `[connection]` | Nom (`id`), `uuid`, `type`, `interface-name`, `timestamp` (dernière activation, temps Unix) |
| `[ethernet]` | Paramètres de la carte (MAC, MTU...) |
| `[ipv4]` | `method`, `address1`, `gateway`, `dns` |
| `[ipv6]` | `method`, `addr-gen-mode` |

- Un profil DHCP ne contient que `method=auto`, car tout le reste est fourni par le serveur DHCP.
- Syntaxe des DNS : séparés par des **virgules** dans nmcli (`9.9.9.9,1.1.1.1`), par des **points-virgules** dans le fichier (`9.9.9.9;1.1.1.1;`).
- Si on modifie le fichier à la main, il faut redémarrer NetworkManager : `systemctl restart NetworkManager` (ou faire `nmcli connection reload`).

### 3.3 Nom d'hôte

```bash
hostname                       # localhost.localdomain
cat /etc/hostname              # vide : nom par défaut

hostname tp5-temp              # changement temporaire
hostname                       # tp5-temp
cat /etc/hostname              # toujours vide : non persistant

hostnamectl set-hostname tp5-aya   # changement permanent
systemctl restart systemd-hostnamed
cat /etc/hostname              # tp5-aya
hostnamectl
exec bash                      # nouveau shell : le prompt affiche [root@tp5-aya ~]#
```

![hostname temporaire](captures/29-hostname-temp.png)
![hostnamectl](captures/30-hostnamectl.png)

| Commande | Effet | Écrit dans `/etc/hostname` | Survit au reboot |
|---|---|---|---|
| `hostname nom` | immédiat | non | non |
| `hostnamectl set-hostname nom` | immédiat | oui | oui |

`hostnamectl` affiche aussi l'OS (RHEL 9.9), le noyau, la virtualisation (`vmware`) et le matériel. Le prompt n'est mis à jour que dans un nouveau shell (`exec bash`), car il est calculé au démarrage du shell.

### 3.4 `/etc/hosts`

```bash
nano /etc/hosts
# ajout de la ligne :
192.168.1.200   serveur-test.local

ping -c 3 serveur-test.local
getent hosts serveur-test.local
```

![/etc/hosts + ping](captures/31-etc-hosts-ping.png)

**Observations :**
- `PING serveur-test.local (192.168.1.200)` : le nom a été **traduit localement**, sans passer par un serveur DNS.
- `getent hosts` confirme la résolution sans envoyer de paquet.
- Le ping échoue, car aucune machine n'utilise 192.168.1.200. La réponse `Destination Host Unreachable` vient de `192.168.1.16`, une machine du réseau réel derrière le NAT VMware. Ce n'est pas un problème : **le but est de tester la résolution du nom, pas la disponibilité de la machine**.
- `/etc/hosts` est consulté **avant le DNS** (ordre défini dans `/etc/nsswitch.conf` : `hosts: files dns`).

---

## Remise en état

```bash
nmcli connection delete ens160-static
nmcli connection delete ens160-dhcp
nmcli connection up ens160
nmcli connection show
ls /etc/NetworkManager/system-connections/
```

Supprimer un profil avec nmcli supprime aussi son fichier `.nmconnection`.

---

## Conclusion

| Outil | Niveau | Persistant | Usage |
|---|---|---|---|
| `ip` | Noyau | ❌ | Diagnostic, tests rapides, configuration temporaire |
| `nmcli` | NetworkManager (profils) | ✅ | Administration, scripts |
| `nmtui` | NetworkManager (profils) | ✅ | Administration interactive, semi-graphique |
| Fichiers `.nmconnection` | NetworkManager (stockage) | ✅ | Édition directe, puis rechargement de NM |

Sous RHEL 9, la configuration réseau **durable** passe par NetworkManager. `ip` reste indispensable pour **observer** l'état réel du noyau (adresses, routes) et pour faire des essais temporaires.

---

## 📌 Fiche de révision (contrôles)

### Commandes essentielles

```bash
# --- ip (temporaire) ---
ip a                                   # adresses
ip a show ens160                       # une seule interface
ip link set ens160 down|up             # couper / activer le lien
ip addr add 192.168.1.200/24 dev ens160
ip addr del 192.168.1.200/24 dev ens160
ip route show                          # table de routage
ip route add default via <gw>
ip route del default via <gw>
ip route replace default via <gw>

# --- nmcli (persistant) ---
nmcli device status                    # devices
nmcli device disconnect|connect ens160
nmcli connection show                  # profils
nmcli connection show <profil>         # détails d'un profil
nmcli connection modify <profil> ipv4.addresses X/24 ipv4.gateway Y ipv4.dns Z ipv4.method manual
nmcli connection modify <profil> ipv4.method auto
nmcli connection modify <profil> -ipv4.addresses X/24     # retirer une valeur
nmcli connection add type ethernet con-name <nom> ifname ens160 ...
nmcli connection up|down <profil>
nmcli connection delete <profil>
nmcli connection reload                # relire les fichiers
nmcli networking off|on

# --- système ---
hostnamectl set-hostname <nom>
systemctl restart NetworkManager
getent hosts <nom>
```

### Questions de contrôle probables

1. **Différence entre `ip` et `nmcli` ?** `ip` agit sur le noyau et n'est pas persistant ; `nmcli` gère des profils enregistrés sur disque, donc persistants.
2. **Différence entre device et connexion ?** Le device est le matériel ; la connexion est une configuration logicielle. Un device peut avoir plusieurs connexions, mais une seule est active à la fois.
3. **Pourquoi `nmcli connection modify` ne change rien tout de suite ?** Il modifie seulement le profil enregistré. Il faut faire `nmcli connection up <profil>` pour l'appliquer.
4. **Pourquoi deux IP après un passage de manual à auto ?** Parce que `ipv4.addresses` n'est pas vidé. Il faut le retirer avec `-ipv4.addresses` et vider `ipv4.gateway` et `ipv4.dns`.
5. **Différence entre `ip link set down` et `nmcli device disconnect` ?** Le premier coupe le lien matériel (l'IP reste affichée) ; le second désactive le profil (le lien reste `UP` mais l'IP est retirée).
6. **Comment le noyau choisit-il entre deux routes par défaut ?** Il prend celle qui a la **métrique la plus faible**.
7. **Où sont stockés les profils ?** Dans `/etc/NetworkManager/system-connections/*.nmconnection`, accessibles à root uniquement.
8. **Pourquoi ne pas éditer `/etc/resolv.conf` à la main ?** Parce que NetworkManager le régénère. Il faut modifier `ipv4.dns` du profil.
9. **Différence entre `hostname` et `hostnamectl set-hostname` ?** Le premier est temporaire ; le second est permanent et écrit dans `/etc/hostname`.
10. **Rôle de `/etc/hosts` ?** Résolution locale nom → IP, consultée avant le DNS (`/etc/nsswitch.conf`).
11. **Que signifie `dynamic` dans `ip a` ?** L'adresse vient du DHCP et a un bail limité (`valid_lft`).
12. **Que se passe-t-il après `nmcli connection down` sur un profil ?** NM peut réactiver automatiquement un autre profil si celui-ci a `autoconnect: yes`.
