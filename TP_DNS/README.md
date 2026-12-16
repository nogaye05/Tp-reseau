# TP DNS : Déploiement d'une infrastructure DNS BIND9 (primaire, secondaire, sécurisation)

**École Supérieure Polytechnique – Université Cheikh Anta Diop de Dakar**
Licence 3 GLSI – Services Réseaux Avancés
Enseignant : Dr GUEYE

**Réalisé par :** Fatoumata Mandioula Diallo et Ndeye Nogaye Sy
**Année universitaire 2026-2027 – Décembre 2026**

---

## Sommaire

1. [Objectif du TP](#1-objectif-du-tp)
2. [Environnement et architecture](#2-environnement-et-architecture)
3. [Préparation des machines](#3-préparation-des-machines)
4. [Étape 1 : cache récursif sur ns1](#4-étape-1--cache-récursif-sur-ns1)
5. [Étape 2 : zone directe](#5-étape-2--zone-directe)
6. [Étape 3 : zone inverse](#6-étape-3--zone-inverse)
7. [Étape 4 : intégration avec Kea](#7-étape-4--intégration-avec-kea)
8. [Étape 5 : serveur secondaire ns2](#8-étape-5--serveur-secondaire-ns2)
9. [Étape 6 : sécurisation](#9-étape-6--sécurisation)
10. [Fichiers de configuration versionnés](#10-fichiers-de-configuration-versionnés)
11. [Difficultés rencontrées et solutions](#11-difficultés-rencontrées-et-solutions)
12. [Conclusion](#12-conclusion)

---

## 1. Objectif du TP

Ce TP consiste à mettre en place une infrastructure DNS complète pour le domaine `groupe5.lab` avec BIND9. Le serveur primaire `ns1` joue d'abord le rôle de cache récursif avec un redirecteur et une ACL limitée au réseau local. Il fait ensuite autorité sur une zone directe (SOA, NS, A, CNAME, MX, TXT) et sur une zone inverse (PTR). Les serveurs DNS sont distribués aux clients par le serveur DHCP Kea, puis un serveur secondaire `ns2` reprend la zone par transfert, ce qui garantit la résolution même quand `ns1` est arrêté. Le TP se termine par la sécurisation du service : transfert de zone protégé par une clé TSIG, version de BIND masquée, port 53 filtré par un pare-feu et analyse des journaux.

## 2. Environnement et architecture

Le TP est réalisé sur un seul ordinateur, avec VirtualBox et cinq machines virtuelles Ubuntu 25.10 reliées par un réseau interne dédié, `labnet`. Le numéro de groupe n'étant pas imposé, nous avons choisi `X = 5`, ce qui donne le domaine `groupe5.lab` et le réseau `192.168.5.0/24`.

| Machine | Adresse | Rôle |
|---|---|---|
| `ns1` | `192.168.5.10` (fixe) | Serveur DNS primaire, cache récursif |
| `ns2` | `192.168.5.11` (fixe) | Serveur DNS secondaire |
| `dhcp` | `192.168.5.5` (fixe) | Serveur DHCP Kea |
| `srv-web` | `192.168.5.20` (fixe) | Serveur SSH et noVNC |
| `client1` | `192.168.5.100` à `192.168.5.200` (DHCP) | Poste client de test |

Chaque serveur dispose de deux cartes réseau : une carte en accès par pont (`enp0s3`), utilisée pour installer les paquets, joindre Internet (redirecteur DNS) et se connecter en SSH depuis Windows, et une carte `enp0s8` reliée au réseau interne `labnet`, qui porte l'adresse du TP. La machine `client1` n'a que la carte du réseau interne, pour que son adresse vienne uniquement du serveur Kea. Les machines `ns1`, `ns2` et `dhcp` sont des clones d'une machine de base propre, `srv-web` est la machine Ubuntu qui héberge déjà SSH et noVNC, et `client1` est la machine cliente utilisée au TP DHCP.

Le réseau interne est ajouté à chaque machine avec `VBoxManage` :

```powershell
cd "C:\Program Files\Oracle\VirtualBox"
.\VBoxManage.exe modifyvm "ns1" --nic2 intnet --intnet2 labnet
.\VBoxManage.exe modifyvm "ns2" --nic2 intnet --intnet2 labnet
.\VBoxManage.exe modifyvm "dhcp" --nic2 intnet --intnet2 labnet
.\VBoxManage.exe modifyvm "Ubuntu" --nic2 intnet --intnet2 labnet
.\VBoxManage.exe modifyvm "Client" --nic1 intnet --intnet1 labnet
```

![Ajout du réseau interne labnet avec VBoxManage](images/1.png)
*Ajout de la carte du réseau interne `labnet` à chaque machine virtuelle.*

## 3. Préparation des machines

Les machines sont limitées en mémoire, car le PC doit en faire tourner plusieurs en même temps. Les clones `ns1`, `ns2` et `dhcp` sont donc passés en mode texte, sans bureau graphique :

```bash
sudo systemctl set-default multi-user.target
sudo reboot
```

![Passage en mode texte](images/0.png)
*Passage en mode texte avec `multi-user.target`.*

Chaque clone reçoit ensuite sa propre identité : un nom de machine, un nouvel identifiant `machine-id` (deux clones ne doivent pas partager le même) et la ligne `127.0.1.1` du fichier `/etc/hosts` corrigée. Les commandes sont les mêmes pour chaque machine, seul le nom change (`ns1`, `ns2`, `dhcp`, `srv-web`).

```bash
sudo hostnamectl set-hostname ns1
sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
sudo systemd-machine-id-setup
sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 ns1/' /etc/hosts
```

![Identité du premier clone](images/0_1.png)
*Nom de machine et `machine-id` du premier clone (la première tentative de `sed` échoue à cause d'un espace manquant, corrigé ensuite).*

![Connexion en mode texte de ns1](images/0_1_1.png)
*Après redémarrage, `ns1` s'ouvre sur un terminal sans bureau.*

![Identité de ns2](images/0_2.png)
*Même préparation pour `ns2`.*

![Connexion en mode texte de ns2](images/0_3.png)
*`ns2` après redémarrage.*

La machine `srv-web` est la machine d'origine, donc son `machine-id` n'est pas régénéré. Le service Kea qui s'y trouvait depuis le TP DHCP est désactivé, pour qu'il ne distribue pas d'adresses sur le réseau du TP à la place de la machine `dhcp`.

```bash
sudo hostnamectl set-hostname srv-web
sudo systemctl disable --now kea-dhcp4-server
```

![Préparation de srv-web](images/0_4.png)
*Nom de machine de `srv-web` et désactivation de l'ancien service Kea.*

## 4. Étape 1 : cache récursif sur ns1

### 4.1 Adresse fixe sur le réseau interne

La carte `enp0s8` de `ns1` reçoit l'adresse `192.168.5.10/24` avec NetworkManager. L'accès à Internet par la carte en pont est testé avec un `ping`.

```bash
ip -br a
sudo nmcli connection add type ethernet ifname enp0s8 con-name labnet ipv4.method manual ipv4.addresses 192.168.5.10/24
sudo nmcli connection up labnet
ip -br a
ping -c 2 8.8.8.8
```

![État initial des interfaces de ns1](images/1_1.png)
*Interfaces de `ns1` avant la configuration : `enp0s8` n'a pas encore d'adresse.*

![ns1 avec l'adresse 192.168.5.10](images/1_1_1.png)
*Après configuration, `enp0s8` porte l'adresse `192.168.5.10/24`.*

![Test de connectivité Internet](images/1_1_2.png)
*Le `ping` vers `8.8.8.8` répond : `ns1` a bien accès à Internet pour son redirecteur.*

### 4.2 Installation et configuration de BIND9

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils bind9-dnsutils
```

![Installation de BIND9](images/1_2.png)
*Mise à jour des paquets et installation de BIND9.*

Le fichier `/etc/bind/named.conf.options` définit une ACL `lan` limitée au réseau local, active la récursion pour cette ACL seulement et envoie les requêtes inconnues à deux redirecteurs. BIND n'écoute que sur ses propres adresses, ce qui évite tout conflit avec `systemd-resolved` qui occupe `127.0.0.53`.

```
acl "lan" {
    192.168.5.0/24;
    127.0.0.1;
};

options {
    directory "/var/cache/bind";

    listen-on { 192.168.5.10; 127.0.0.1; };
    listen-on-v6 { none; };

    allow-query { lan; };
    allow-recursion { lan; };
    recursion yes;

    forwarders {
        8.8.8.8;
        1.1.1.1;
    };
    forward only;

    dnssec-validation auto;
};
```

![Fichier named.conf.options](images/1_3.png)
*Configuration du cache récursif dans `named.conf.options`.*

```bash
sudo named-checkconf
sudo systemctl restart named
sudo systemctl status named --no-pager
```

![Statut du service named](images/1_4.png)
*Le service `named` est actif (`active (running)`).*

### 4.3 Test du cache

On lance deux fois exactement la même requête et on compare la ligne `Query time`.

```bash
dig @192.168.5.10 www.wikipedia.org
dig @192.168.5.10 www.wikipedia.org
```

![Première requête dig](images/1_4_1.png)
*Première requête : `Query time: 284 msec`, la réponse vient d'Internet via le redirecteur.*

![Deuxième requête dig](images/1_4_2.png)
*Deuxième requête : `Query time: 1 msec`, la réponse vient du cache de `ns1`. Les TTL ont aussi baissé (2747 puis 2666), ce qui confirme la mise en cache.*

## 5. Étape 2 : zone directe

### 5.1 Fichier de zone

La zone `groupe5.lab` est déclarée comme zone maître dans `/etc/bind/named.conf.local`.

```
zone "groupe5.lab" {
    type master;
    file "/etc/bind/zones/db.groupe5.lab";
};
```

![Déclaration de la zone](images/1_5_1.png)
*Déclaration de la zone `groupe5.lab` dans `named.conf.local`.*

Le fichier `/etc/bind/zones/db.groupe5.lab` contient les enregistrements SOA, NS, A pour toutes les machines, deux CNAME (`ssh` et `novnc` vers `srv-web`), un MX et un TXT :

```
$TTL 604800

@   IN   SOA ns1.groupe5.lab.  admin.groupe5.lab. (
             2026121604  ; serial
             604800      ; refresh
             86400       ; retry
             2419200     ; expire
             604800)     ; negative cache TTL

@        IN  NS     ns1.groupe5.lab.
@        IN  NS     ns2.groupe5.lab.

ns1      IN  A      192.168.5.10
ns2      IN  A      192.168.5.11
dhcp     IN  A      192.168.5.5
srv-web  IN  A      192.168.5.20
client1  IN  A      192.168.5.100

ssh      IN  CNAME  srv-web
novnc    IN  CNAME  srv-web

@        IN  MX     10 srv-web.groupe5.lab.
@        IN  TXT    "v=spf1 mx -all"
test     IN  A      192.168.5.50
```

L'enregistrement `test` a été ajouté plus tard pour vérifier la propagation vers `ns2` (voir l'étape 5). Le fichier a d'abord été collé dans la console, mais des caractères ont été mal saisis : il a été réécrit avec l'éditeur `nano`.

![Première version du fichier de zone](images/1_5_0.png)
*Première version du fichier de zone.*

![Version réécrite dans nano](images/1_5.png)
*Version réécrite et corrigée.*

### 5.2 Validation

```bash
sudo named-checkconf
sudo named-checkzone groupe5.lab /etc/bind/zones/db.groupe5.lab
sudo systemctl reload named
```

![Validation de la zone](images/1_5_2.png)
*`named-checkzone` répond `OK` et la configuration est rechargée.*

### 5.3 Tests avec dig

```bash
dig @192.168.5.10 ns1.groupe5.lab +short
dig @192.168.5.10 srv-web.groupe5.lab +short
dig @192.168.5.10 ssh.groupe5.lab
dig @192.168.5.10 novnc.groupe5.lab
```

![Premiers tests dig](images/1_5_3.png)
*Les noms `ns1` et `srv-web` se résolvent bien.*

![dig sur les noms de la zone](images/1_7_1.png)
*Résolution de `ns1`, `srv-web` et de l'alias `ssh`, qui renvoie le CNAME vers `srv-web` puis l'adresse `192.168.5.20`.*

![dig sur novnc](images/1_7_2.png)
*L'alias `novnc` pointe lui aussi vers `srv-web`.*

### 5.4 Connexion par nom en SSH et noVNC

Pour que `ns1` utilise son propre DNS sur le réseau interne, le serveur et le domaine sont déclarés sur la carte `enp0s8`.

```bash
sudo resolvectl dns enp0s8 192.168.5.10
sudo resolvectl domain enp0s8 groupe5.lab
ssh fatoumata-mandioula@ssh.groupe5.lab
```

`srv-web` reçoit d'abord son adresse fixe `192.168.5.20/24` sur sa carte interne :

```bash
sudo nmcli connection add type ethernet ifname enp0s8 con-name labnet ipv4.method manual ipv4.addresses 192.168.5.20/24
sudo nmcli connection up labnet
```

![Adresse fixe de srv-web](images/1_6_1.png)
*`srv-web` porte l'adresse `192.168.5.20/24` sur `enp0s8`.*

![Connexion SSH par nom](images/1_6.png)
*Connexion SSH à `srv-web` depuis `ns1` en utilisant le nom `ssh.groupe5.lab`.*

![SSH par nom, session ouverte](images/1_7_3.png)
*La session s'ouvre bien sur `srv-web`.*

Pour noVNC, le port d'écoute de `websockify` est d'abord repéré avec `ss`, puis l'interface est interrogée par son nom :

```bash
sudo ss -tlnp | grep -E 'websockify|novnc|vnc|python'
curl -I http://novnc.groupe5.lab:6080/vnc.html
```

![noVNC par nom](images/1_6_2.png)
*`websockify` écoute sur le port 6080 et `curl` obtient une réponse `200 OK` en passant par le nom `novnc.groupe5.lab`.*

Pour travailler plus confortablement, les machines sont aussi pilotées en SSH depuis PowerShell, ce qui permet le copier-coller des commandes.

![SSH depuis Windows](images/1_7.png)
*Connexion SSH à `ns1` depuis PowerShell.*

## 6. Étape 3 : zone inverse

La zone inverse `5.168.192.in-addr.arpa` est ajoutée à `named.conf.local`, puis son fichier contient les enregistrements PTR des machines à adresse fixe (`client1` n'en a pas, car son adresse vient du DHCP).

```
zone "5.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.5";
};
```

```
$TTL 604800
@   IN  SOA ns1.groupe5.lab. admin.groupe5.lab. (
            2026121601  ; serial
            604800      ; refresh
            86400       ; retry
            2419200     ; expire
            604800 )    ; negative cache TTL

@   IN  NS  ns1.groupe5.lab.
@   IN  NS  ns2.groupe5.lab.

5   IN  PTR dhcp.groupe5.lab.
10  IN  PTR ns1.groupe5.lab.
11  IN  PTR ns2.groupe5.lab.
20  IN  PTR srv-web.groupe5.lab.
```

```bash
sudo named-checkconf
sudo named-checkzone 5.168.192.in-addr.arpa /etc/bind/zones/db.192.168.5
sudo systemctl reload named
dig @192.168.5.10 -x 192.168.5.10 +short
dig @192.168.5.10 -x 192.168.5.20 +short
dig @192.168.5.10 -x 192.168.5.5 +short
dig @192.168.5.10 -x 192.168.5.11 +short
```

![Zone inverse et tests dig -x](images/1_7_4.png)
*Création de la zone inverse, validation (`OK`) et résolution inverse des quatre machines fixes.*

## 7. Étape 4 : intégration avec Kea

### 7.1 Installation et configuration

Sur la machine `dhcp`, la carte `enp0s8` reçoit l'adresse `192.168.5.5/24`, puis Kea est installé.

```bash
sudo nmcli connection add type ethernet ifname enp0s8 con-name labnet ipv4.method manual ipv4.addresses 192.168.5.5/24
sudo nmcli connection up labnet
sudo apt update
sudo apt install -y kea-dhcp4-server
```

![Connexion SSH à la machine dhcp](images/1_8.png)
*Connexion à la machine `dhcp` depuis PowerShell.*

![Installation de Kea](images/1_8_1.png)
*Mise à jour des paquets et installation de `kea-dhcp4-server`.*

Le fichier `/etc/kea/kea-dhcp4.conf` distribue les adresses de `192.168.5.100` à `192.168.5.200`, ainsi que les deux serveurs DNS et le nom de domaine :

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s8" ]
    },
    "lease-database": {
      "type": "memfile",
      "lfc-interval": 3600
    },
    "valid-lifetime": 3600,
    "option-data": [
      { "name": "domain-name-servers", "data": "192.168.5.10, 192.168.5.11" },
      { "name": "domain-name", "data": "groupe5.lab" },
      { "name": "domain-search", "data": "groupe5.lab" }
    ],
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.5.0/24",
        "pools": [ { "pool": "192.168.5.100 - 192.168.5.200" } ]
      }
    ]
  }
}
```

![Fichier de configuration de Kea](images/1_8_2.png)
*Création du fichier `kea-dhcp4.conf`.*

```bash
sudo systemctl enable --now kea-dhcp4-server
sudo systemctl restart kea-dhcp4-server
```

![Démarrage de Kea](images/1_8_3.png)
*Statut du service au premier démarrage. L'avertissement `DHCPSRV_NO_SOCKETS_OPEN` indique que Kea n'écoute encore sur aucune interface (voir la section 11).*

![Journal de Kea après redémarrage](images/1_8_4_1.png)
*Après redémarrage, le journal montre que le sous-réseau `192.168.5.0/24` est chargé et que Kea écoute sur `enp0s8`.*

### 7.2 Vérification sur client1

La connexion DHCP est activée sur `client1`, puis on vérifie l'adresse, les serveurs DNS reçus, et la résolution du nom court `srv-web`.

```bash
sudo nmcli connection add type ethernet ifname enp0s3 con-name lan ipv4.method auto
sudo nmcli connection up lan
ip -br a
resolvectl status
ping -c 2 srv-web
nslookup srv-web
```

![Configuration DHCP de client1](images/1_8_4.png)
*`client1` reçoit l'adresse `192.168.5.100/24`, les serveurs DNS `192.168.5.10` et `192.168.5.11` et le domaine `groupe5.lab`. Le `ping srv-web` en nom court aboutit à `192.168.5.20`. La première ligne montre l'échec de l'activation avant la correction de Kea.*

![Connectivité de client1](images/2.png)
*`client1` joint `ns1`, et `dig @192.168.5.10 srv-web.groupe5.lab` répond `192.168.5.20`.*

## 8. Étape 5 : serveur secondaire ns2

### 8.1 Configuration de ns1 (autorisation et notification)

Sur `ns1`, chaque zone autorise le transfert vers `ns2` et le prévient à chaque modification :

```
zone "groupe5.lab" {
    type master;
    file "/etc/bind/zones/db.groupe5.lab";
    allow-transfer { 192.168.5.11; };
    also-notify { 192.168.5.11; };
    notify yes;
};

zone "5.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.5";
    allow-transfer { 192.168.5.11; };
    also-notify { 192.168.5.11; };
    notify yes;
};
```

![named.conf.local de ns1](images/1_9.png)
*Zones de `ns1` avec `allow-transfer` et `also-notify`.*

### 8.2 Configuration de ns2

`ns2` reçoit l'adresse `192.168.5.11/24` sur `enp0s8`, BIND9 y est installé, puis ses fichiers sont configurés. Il a les mêmes options que `ns1` (en écoutant sur sa propre adresse), et ses zones sont de type `slave`, avec `ns1` pour maître.

```
zone "groupe5.lab" {
    type slave;
    file "/var/cache/bind/db.groupe5.lab";
    masters { 192.168.5.10; };
};

zone "5.168.192.in-addr.arpa" {
    type slave;
    file "/var/cache/bind/db.192.168.5";
    masters { 192.168.5.10; };
};
```

![Options de ns2](images/1_9_1.png)
*`named.conf.options` de `ns2`.*

![Zones esclaves de ns2](images/1_9_2.png)
*`named.conf.local` de `ns2` avec les zones de type `slave`.*

![Fichiers transférés sur ns2](images/1_9_3.png)
*Les fichiers de zone apparaissent dans `/var/cache/bind/` et `ns2` répond aux requêtes.*

### 8.3 Propagation d'une modification

Sur `ns1`, un enregistrement est ajouté et le serial est incrémenté ; `ns2` doit recevoir la nouvelle version.

```bash
echo 'test.groupe5.lab. 604800 IN A 192.168.5.50' | sudo tee -a /etc/bind/zones/db.groupe5.lab
sudo sed -i 's/2026121602/2026121603/' /etc/bind/zones/db.groupe5.lab
sudo named-checkzone groupe5.lab /etc/bind/zones/db.groupe5.lab
sudo systemctl reload named
```

![Ajout d'un enregistrement et incrément du serial](images/1_9_4.png)
*Ajout de `test.groupe5.lab` et passage du serial à `2026121603` sur `ns1`.*

```bash
dig @192.168.5.11 test.groupe5.lab +short
dig @192.168.5.11 groupe5.lab SOA +short
```

![Propagation vers ns2](images/1_9_5.png)
*`ns2` répond `192.168.5.50` pour `test.groupe5.lab`, et son SOA affiche le serial `2026121603` : la modification s'est propagée.*

### 8.4 Tentative de transfert de zone (AXFR)

Depuis `client1`, un transfert de zone est refusé par les deux serveurs. Depuis `ns2`, seule adresse autorisée à ce stade, le transfert aboutit.

```bash
dig @192.168.5.10 groupe5.lab AXFR
dig @192.168.5.11 groupe5.lab AXFR
```

![AXFR refusé au client](images/1_10.png)
*Depuis `client1`, `Transfer failed` : le client n'est pas autorisé à copier la zone.*

![AXFR depuis ns2](images/1_10_1.png)
*Depuis `ns2`, le transfert aboutit et affiche toute la zone.*

### 8.5 Arrêt de ns1

`ns1` est arrêté, et la résolution doit continuer grâce à `ns2`.

```bash
sudo systemctl stop named
dig @192.168.5.11 srv-web.groupe5.lab +short
dig @192.168.5.11 -x 192.168.5.20 +short
nslookup srv-web
ping -c 2 srv-web
```

![Résolution avec ns1 arrêté](images/1_10_2.png)
*Avec `ns1` arrêté, `ns2` répond à la résolution directe et inverse, et `nslookup srv-web` aboutit.*

![ping avec ns1 arrêté](images/1_10_3.png)
*Le `ping srv-web` en nom court fonctionne toujours : le client bascule sur `ns2`.*

## 9. Étape 6 : sécurisation

### 9.1 Transfert de zone protégé par une clé TSIG

Une clé `hmac-sha256` est générée sur `ns1`, puis copiée à l'identique sur `ns2`. Le fichier de clé n'est lisible que par `root` et le groupe `bind`.

```bash
sudo tsig-keygen -a hmac-sha256 transfer-key | sudo tee /etc/bind/transfer-key.conf
sudo chown root:bind /etc/bind/transfer-key.conf
sudo chmod 640 /etc/bind/transfer-key.conf
```

![Génération de la clé TSIG](images/1_11.png)
*Génération de la clé sur `ns1` et copie vers `ns2` avec `scp`. Le secret est masqué sur la capture : il n'est pas conservé dans le dépôt.*

![Installation de la clé sur ns2](images/1_11_1.png)
*Installation du fichier de clé sur `ns2` avec les mêmes droits. La première tentative de copie a été faite sur la mauvaise machine (message d'erreur), puis refaite depuis `ns1`.*

On vérifie que les deux fichiers sont identiques en comparant leur empreinte :

```bash
sudo sha256sum /etc/bind/transfer-key.conf
```

![Empreinte de la clé sur ns1](images/1_11_2.png)
*Empreinte de la clé sur `ns1`, et ajout de l'`include` et de `allow-transfer { key transfer-key; }`.*

![Empreinte de la clé sur ns2](images/1_11_3.png)
*L'empreinte sur `ns2` est identique à celle de `ns1`.*

Sur `ns1`, le transfert exige maintenant la clé (`include "/etc/bind/transfer-key.conf";` en début de fichier et `allow-transfer { key transfer-key; };` dans les deux zones). Sur `ns2`, l'`include` est ajouté, ainsi que la déclaration de la clé à utiliser avec `ns1` :

```
server 192.168.5.10 { keys { transfer-key; }; };
```

Tests depuis `ns2` : sans clé, le transfert est refusé ; avec la clé (passée avec l'option `-y`), il aboutit.

```bash
dig @192.168.5.10 groupe5.lab AXFR
SECRET=$(sudo awk -F'"' '/secret/ {print $2}' /etc/bind/transfer-key.conf)
dig @192.168.5.10 groupe5.lab AXFR -y "hmac-sha256:transfer-key:$SECRET"
unset SECRET
```

![AXFR sans clé](images/1_11_4.png)
*Sans clé, `Transfer failed`.*

![Commande dig avec clé](images/1_11_5_1.png)
*Avec la clé, le secret est lu dans une variable pour ne pas être recopié à la main. La capture est coupée avant l'affichage du secret.*

![AXFR avec clé](images/1_11_5.png)
*Avec la clé, toute la zone est transférée (14 enregistrements), et la ligne `TSIG ... NOERROR` en fin de réponse confirme que `ns1` a accepté la signature.*

### 9.2 Correction du SOA et propagation signée

Le transfert a révélé une erreur dans la zone : le nom du serveur primaire du SOA apparaissait sous la forme `ns1.groupe5.lab.groupe5.lab.`, car il manquait le point final après `ns1.groupe5.lab` dans le fichier.

![SOA avec le nom répété](images/1_12.png)
*`ns2` affiche encore le SOA erroné `ns1.groupe5.lab.groupe5.lab.`.*

Le fichier de zone est corrigé dans `nano`, puis le serial est incrémenté à `2026121604`.

```bash
sudo sed -i 's/2026121603/2026121604/' /etc/bind/zones/db.groupe5.lab
sed -n '1,10p' /etc/bind/zones/db.groupe5.lab
sudo named-checkzone groupe5.lab /etc/bind/zones/db.groupe5.lab
sudo systemctl reload named
```

![Fichier de zone dans nano](images/bn_version.png)
*Fichier de zone ouvert dans `nano` pour la correction.*

![SOA corrigé sur ns1](images/bn_version_2.png)
*SOA corrigé (`ns1.groupe5.lab.` avec le point final) et serial `2026121604`.*

```bash
sudo rndc retransfer groupe5.lab
dig @192.168.5.11 groupe5.lab SOA +short
sudo journalctl -u named -n 5 --no-pager
```

![SOA sur ns2 après correction](images/ss-2.png)
*`ns2` affiche le serial `2026121604` et le SOA corrigé.*

![Journal du transfert signé](images/2_4.png)
*Le journal de `ns2` montre `transferred serial ... TSIG 'transfer-key'` puis `Transfer status: success` : la zone se propage avec la clé après chaque modification.*

### 9.3 Masquage de la version de BIND

Avant le masquage, la version est visible par n'importe quel client :

```bash
dig @192.168.5.10 version.bind txt chaos +short
dig @192.168.5.11 version.bind txt chaos +short
```

![Version visible avant masquage](images/2.png)
*Avant : les deux serveurs répondent `"9.20.11-1ubuntu2.4-Ubuntu"`.*

La directive `version "not disclosed";` est ajoutée dans le bloc `options` de `named.conf.options` sur `ns1` et `ns2`.

```bash
sudo sed -i '0,/^options {/s//options {\n    version "not disclosed";/' /etc/bind/named.conf.options
sudo named-checkconf
sudo systemctl restart named
grep -n "version" /etc/bind/named.conf.options
```

![Masquage de la version sur ns1](images/2_1_1.png)
*Masquage sur `ns1`.*

![Masquage de la version sur ns2](images/2_1.png)
*Masquage sur `ns2`.*

![Version masquée](images/2_1_2.png)
*Après : les deux serveurs répondent `"not disclosed"`.*

### 9.4 Filtrage du port 53 avec ufw

Le pare-feu `ufw` est activé sur `ns1` et `ns2`. Le SSH reste ouvert, et le port 53 (UDP pour les requêtes, TCP pour les transferts) n'est accessible que depuis le réseau `192.168.5.0/24`.

```bash
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.5.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.5.0/24 to any port 53 proto tcp
sudo ufw default deny incoming
sudo ufw --force enable
sudo ufw status verbose
```

![ufw sur ns1](images/2_2.png)
*Activation de `ufw` sur `ns1`.*

![ufw sur ns2](images/2_3.png)
*Activation de `ufw` sur `ns2`.*

Le `status verbose` de `ns1` montre que des règles `53/udp` et `53/tcp` ouvertes à tous (`Anywhere`) existaient déjà, héritées de la machine de base. Elles annulaient le filtrage : elles sont supprimées, et seules restent les règles limitées au réseau du TP.

```bash
sudo ufw delete allow 53/udp
sudo ufw delete allow 53/tcp
sudo ufw status verbose
```

![Suppression des règles ouvertes à tous](images/2_7.png)
*Il ne reste que `53/udp` et `53/tcp` autorisés depuis `192.168.5.0/24`.*

Test depuis l'ordinateur Windows (hors du réseau `192.168.5.0/24`), en visant l'adresse de `ns1` sur le réseau local :

```powershell
nslookup srv-web.groupe5.lab 192.168.1.11
```

![Requête bloquée depuis Windows](images/2_5.png)
*La requête expire (`DNS request timed out`) : le port 53 n'est pas joignable depuis l'extérieur.*

Les paquets bloqués apparaissent dans le journal du noyau :

```bash
sudo journalctl -k --no-pager | grep "UFW BLOCK" | tail -n 5
```

![Paquets bloqués par ufw](images/2_8.png)
*Lignes `[UFW BLOCK]` : paquets UDP à destination du port 53 de `ns1`, venant de l'ordinateur Windows.*

Le DNS reste utilisable depuis le réseau interne :

```bash
dig @192.168.5.10 srv-web.groupe5.lab +short
dig @192.168.5.11 srv-web.groupe5.lab +short
dig @192.168.5.10 -x 192.168.5.20 +short
```

![Résolution depuis client1 après filtrage](images/2_6.png)
*Après filtrage, `client1` obtient toujours `192.168.5.20` de `ns1` comme de `ns2`.*

![Tests complets depuis client1](images/2_9.png)
*Résolutions directe et inverse depuis `client1`.*

### 9.5 Analyse des journaux

Les journaux de BIND et du pare-feu permettent de retrouver chaque événement de ce TP :

```bash
sudo journalctl -u named --no-pager | grep -Ei "denied|refused|transfer|tsig|notify"
sudo journalctl -k --no-pager | grep "UFW BLOCK"
```

- les transferts de zone réussis, signés par la clé `transfer-key`, et les notifications envoyées à `ns2` (voir la capture de la section 9.2) ;
- les transferts refusés quand aucune clé n'est présentée ;
- les paquets bloqués par `ufw` sur le port 53 (voir la capture de la section 9.4).

## 10. Fichiers de configuration versionnés

Les fichiers de configuration du TP sont conservés dans le dossier `config/` de ce dépôt :

| Fichier | Machine |
|---|---|
| `config/ns1/named.conf.options` | `ns1` |
| `config/ns1/named.conf.local` | `ns1` |
| `config/ns1/db.groupe5.lab` | `ns1` (zone directe) |
| `config/ns1/db.192.168.5` | `ns1` (zone inverse) |
| `config/ns2/named.conf.options` | `ns2` |
| `config/ns2/named.conf.local` | `ns2` |
| `config/dhcp/kea-dhcp4.conf` | `dhcp` |

La clé TSIG (`transfer-key.conf`) n'est volontairement pas versionnée : elle contient un secret. Elle est ignorée par Git, et le secret est masqué sur les captures.

## 11. Difficultés rencontrées et solutions

**Clavier de la console de la machine virtuelle.** La console de VirtualBox utilisait une disposition de clavier américaine, ce qui rendait impossible la saisie de caractères comme `<` et `>` (donc des blocs `<<'EOF'`). Nous nous sommes connectées en SSH depuis PowerShell sur Windows, où le clavier est normal et où le copier-coller fonctionne.

**Perte de l'accès Internet de `ns1`.** Une adresse `192.168.1.11` sur la carte en pont paraissait être un reste d'un ancien TP : nous l'avons supprimée, ce qui a fait disparaître la route par défaut. Il s'agissait en réalité de l'adresse donnée par le DHCP du routeur. La connexion a été relancée avec `nmcli connection down` puis `up` pour récupérer l'adresse et la passerelle.

**Zone refusée par `named-checkzone`.** La première version du fichier de zone, saisie directement dans la console, contenait des caractères mal saisis : BIND signalait `0 SOA records` et refusait de charger la zone. Le fichier a été réécrit dans l'éditeur `nano`, puis validé.

**Nom du SOA répété.** Le point final manquait après `ns1.groupe5.lab` dans le SOA, et BIND y ajoutait le nom de la zone (`ns1.groupe5.lab.groupe5.lab.`). L'erreur n'empêchait pas le fonctionnement et n'a été vue qu'au transfert de zone. Elle a été corrigée, avec un nouveau serial pour que `ns2` récupère la version correcte.

**Kea sans interface d'écoute.** Au premier démarrage, Kea affichait `DHCPSRV_NO_SOCKETS_OPEN` : il utilisait encore sa configuration par défaut (sous-réseau `192.0.2.0/24`) et n'écoutait sur aucune interface, si bien que `client1` n'obtenait pas d'adresse. Après redémarrage du service avec notre configuration, le journal a confirmé l'écoute sur `enp0s8`. Un ancien profil DHCP du TP précédent sur `client1` a aussi été désactivé pour ne pas interférer. La commande `kea-dhcp4 -t` renvoie `Unable to open file` lorsqu'elle est lancée à la main (droits du dossier `/etc/kea`), le journal du service est donc le test fiable.

**Clé TSIG chargée deux fois.** Sur `ns2`, la commande qui ajoute la ligne `include` a été lancée deux fois : `named-checkconf` signalait `key 'transfer-key': already exists`. Il a suffi de supprimer la ligne en double. Par ailleurs, l'option `dig -k` ne parvenait pas à lire le fichier de clé (`permission denied`, même avec `sudo`), nous avons utilisé `dig -y` avec le secret lu dans une variable.

**Règles de pare-feu héritées.** `ufw` contenait déjà des règles `53/udp` et `53/tcp` ouvertes à tous, qui annulaient le filtrage demandé. Nous l'avons constaté à l'absence de lignes `UFW BLOCK` après le test depuis Windows, puis supprimé ces règles pour ne garder que celles limitées à `192.168.5.0/24`.

## 12. Conclusion

Ce TP nous a permis de construire une infrastructure DNS complète : un cache récursif limité au réseau local, une zone directe et une zone inverse faisant autorité sur `groupe5.lab`, une distribution automatique des serveurs DNS par Kea, et un serveur secondaire qui assure la continuité du service lorsque le primaire est arrêté. La sécurisation a ajouté trois protections complémentaires : un transfert de zone authentifié par une clé TSIG, une version de BIND masquée aux clients, et un port 53 filtré par `ufw`, dont les effets se vérifient dans les journaux. Les difficultés rencontrées (clavier, route par défaut, SOA sans point final, démarrage de Kea, règles de pare-feu héritées) nous ont appris à vérifier chaque étape avec les outils de diagnostic (`named-checkconf`, `named-checkzone`, `dig`, `journalctl`) avant de passer à la suivante.
