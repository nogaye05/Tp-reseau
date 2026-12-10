# TP DHCP Kea : Déploiement d'un serveur DHCP Kea

**École Supérieure Polytechnique – Université Cheikh Anta Diop de Dakar**
Licence 3 GLSI – Services Réseaux Avancés
Enseignant : Dr GUEYE

**Réalisé par :** Fatoumata Mandioula Diallo et Ndeye Nogaye Sy
**Année universitaire 2026-2027 – Décembre 2026**

---

## Sommaire

1. [Objectif du TP](#1-objectif-du-tp)
2. [Environnement et architecture](#2-environnement-et-architecture)
3. [Étape 1 : installation et configuration de Kea](#3-étape-1--installation-et-configuration-de-kea)
4. [Étape 2 : validation de la syntaxe et démarrage du service](#4-étape-2--validation-de-la-syntaxe-et-démarrage-du-service)
5. [Étape 3 : observation du cycle DORA avec Wireshark](#5-étape-3--observation-du-cycle-dora-avec-wireshark)
6. [Étape 4 : vérification de la réservation](#6-étape-4--vérification-de-la-réservation)
7. [Étape 5 : base de données MySQL et API REST](#7-étape-5--base-de-données-mysql-et-api-rest)
8. [Difficultés rencontrées et solutions](#8-difficultés-rencontrées-et-solutions)
9. [Conclusion](#9-conclusion)

---

## 1. Objectif du TP

Ce TP consiste à déployer un serveur DHCP Kea (`kea-dhcp4`) sur un réseau local isolé, à lui faire distribuer des adresses IPv4 dynamiques depuis un pool, puis à réserver une adresse fixe à un poste identifié par son adresse MAC. Il s'agit ensuite d'observer l'échange DORA (Discover, Offer, Request, Ack) avec Wireshark, de basculer le stockage des baux vers une base MySQL et d'interroger les baux actifs par l'API REST de `kea-ctrl-agent`.

## 2. Environnement et architecture

Le TP est réalisé sur un seul ordinateur, avec VirtualBox et deux machines virtuelles Ubuntu reliées par un réseau interne dédié. Ce réseau est isolé du reste de l'installation, ce qui évite tout conflit avec le serveur DHCP d'une box ou d'un autre équipement.

| Élément | Valeur |
|---|---|
| Serveur | Machine virtuelle Ubuntu 25.10 avec Kea 2.6.3 et MySQL |
| Client | Clone de la machine précédente, nommé `client`, avec une seule carte réseau `enp0s3` |
| Réseau | Réseau interne VirtualBox `reseau-dhcp`, sous-réseau `192.168.10.0/24` |
| Adresse du serveur | `192.168.10.1/24` fixe, sur l'interface `enp0s9` |
| Pool d'adresses dynamiques | `192.168.10.100` à `192.168.10.200` |
| Adresse MAC du client | `08:00:27:6e:fa:bd`, à laquelle l'adresse `192.168.10.50` est réservée |

![Machine virtuelle serveur dans VirtualBox](images/01-vm-serveur.png)
*Machine virtuelle du serveur dans VirtualBox.*

![Machine virtuelle client dans VirtualBox](images/02-vm-client.png)
*Machine virtuelle du client dans VirtualBox.*

![Carte 1 du serveur](images/02b-reseau-serveur-carte1.png)
*Serveur, carte 1 : accès par pont, utilisée pour l'accès au réseau local, à internet et en SSH.*

![Carte 2 du serveur](images/02c-reseau-serveur-carte2.png)
*Serveur, carte 2 : NAT.*

![Carte 3 du serveur](images/02d-reseau-serveur-carte3.png)
*Serveur, carte 3 : réseau interne `reseau-dhcp`, sur laquelle Kea distribue les adresses (`enp0s9`).*

![Carte 1 du client](images/02e-reseau-client-carte1.png)
*Client, carte 1 : réseau interne `reseau-dhcp`, la seule carte de la machine.*

## 3. Étape 1 : installation et configuration de Kea

### 3.1 Adresse fixe du serveur sur le réseau interne

La nouvelle carte du serveur (`enp0s9`) reçoit l'adresse `192.168.10.1/24` avec NetworkManager.

```bash
sudo nmcli connection add type ethernet ifname enp0s9 con-name reseau-dhcp \
  ipv4.method manual ipv4.addresses 192.168.10.1/24 ipv6.method disabled
sudo nmcli connection up reseau-dhcp
ip -br address
```

![ip -br address du serveur](images/03-ip-serveur-enp0s9.png)
*Le serveur porte l'adresse 192.168.10.1/24 sur `enp0s9`.*

### 3.2 Installation du paquet

```bash
sudo apt update
sudo apt install kea-dhcp4-server -y
kea-dhcp4 -V
sudo cp /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp4.conf.bak
```

![Installation du paquet kea-dhcp4-server](images/04-installation-kea.png)
*Installation du paquet `kea-dhcp4-server`.*

![Version de Kea](images/05-version-kea.png)
*Version de Kea installée : 2.6.3, et sauvegarde du fichier de configuration d'origine.*

### 3.3 Fichier de configuration

Le fichier `/etc/kea/kea-dhcp4.conf` est remplacé par la configuration suivante, au format JSON. Elle déclare le sous-réseau, le pool, les options distribuées aux clients et la réservation par adresse MAC.

```json
{
  "Dhcp4": {
    "interfaces-config": {
      "interfaces": [ "enp0s9" ]
    },
    "control-socket": {
      "socket-type": "unix",
      "socket-name": "/run/kea/kea4-ctrl-socket"
    },
    "lease-database": {
      "type": "memfile",
      "persist": true,
      "name": "/var/lib/kea/kea-leases4.csv"
    },
    "valid-lifetime": 3600,
    "renew-timer": 900,
    "rebind-timer": 1800,
    "authoritative": true,
    "subnet4": [
      {
        "id": 1,
        "subnet": "192.168.10.0/24",
        "pools": [
          { "pool": "192.168.10.100 - 192.168.10.200" }
        ],
        "option-data": [
          { "name": "routers", "data": "192.168.10.1" },
          { "name": "domain-name-servers",
            "data": "1.1.1.1, 8.8.8.8" },
          { "name": "domain-name", "data": "lab.local" }
        ],
        "reservations": [
          {
            "hw-address": "08:00:27:6e:fa:bd",
            "ip-address": "192.168.10.50",
            "hostname": "poste-reserve"
          }
        ]
      }
    ]
  }
}
```

### 3.4 Écarts avec la configuration donnée dans le cours

La configuration vient de celle du cours, avec trois adaptations nécessaires dans notre environnement :

- **Interface d'écoute :** `enp0s9` et non `enp0s3`. Le sous-réseau `192.168.10.0/24` doit se trouver sur l'interface où Kea écoute, et `enp0s3` appartenait au réseau de la box, où un autre serveur DHCP est déjà actif.
- **Réservation :** un bloc `reservations` a été ajouté, car le TP demande de réserver une adresse à une adresse MAC.
- **Socket de contrôle :** un bloc `control-socket` a été ajouté. Sans lui, `kea-ctrl-agent` ne peut pas communiquer avec `kea-dhcp4`, et les commandes de l'API REST de l'étape 5 ne fonctionneraient pas.

## 4. Étape 2 : validation de la syntaxe et démarrage du service

La syntaxe est vérifiée avant tout redémarrage, afin d'éviter un échec du service. Le service est ensuite redémarré et son état contrôlé.

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl status kea-dhcp4-server
sudo journalctl -u kea-dhcp4-server -f
```

Dans cet environnement, la commande de test affiche `Syntax check failed with: Unable to open file /etc/kea/kea-dhcp4.conf` (voir la capture). Le service démarre pourtant correctement et apparaît dans l'état `active (running)`. Le journal confirme que la configuration est bien chargée (`DHCP4_CONFIG_COMPLETE`) et que le serveur Kea DHCPv4 2.6.3 est démarré.

![Test de configuration et état du service](images/06-test-config-service.png)
*Résultat de `kea-dhcp4 -t`, redémarrage et état `active (running)` du service.*

![Journal du service kea-dhcp4-server](images/07-journal-kea.png)
*Journal du service : configuration chargée, démarrage de Kea DHCPv4, puis réception des premiers paquets DHCP.*

## 5. Étape 3 : observation du cycle DORA avec Wireshark

Les messages DHCP échangés sur le réseau interne sont capturés sur le serveur avec `tcpdump`, puis analysés dans Wireshark avec le filtre `bootp` (`dhcp` dans les versions récentes).

### 5.1 Capture

Sur le serveur, la capture est lancée sur l'interface du réseau interne :

```bash
sudo tcpdump -i enp0s9 -n -Z root -w /tmp/dora.pcap port 67 or port 68
```

Sur le client, une nouvelle demande d'adresse est déclenchée à l'aide d'une connexion réseau neuve, qui ne dispose d'aucun bail mémorisé :

```bash
sudo nmcli connection add type ethernet ifname enp0s3 con-name test-dhcp \
  ipv4.method auto ipv6.method disabled
sudo nmcli connection up test-dhcp
sleep 5
ip -br address
```

Le fichier est ensuite copié sur le PC hôte avec `scp`, puis ouvert dans Wireshark :

```bash
scp fatoumata-mandioula@192.168.1.11:/tmp/dora.pcap .
```

![Connexion neuve sur le client](images/09-client-connexion-neuve.png)
*Sur le client : création de la connexion `test-dhcp` et adresse obtenue.*

![Captures tcpdump sur le serveur](images/10-tcpdump-4-paquets.png)
*Sur le serveur : une première capture de 2 paquets, puis une capture de 4 paquets (cycle DORA complet) avec l'option `-Z root`.*

![Copie de la capture avec scp](images/09b-scp-powershell.png)
*Sur le PC hôte (PowerShell) : copie du fichier `dora-4paquets.pcap` avec `scp`, avant ouverture dans Wireshark.*

### 5.2 Analyse des messages

Le filtre `bootp` affiche les quatre messages de l'échange, qui portent tous le même identifiant de transaction (Transaction ID) :

- **DHCP Discover :** le client, qui n'a pas encore d'adresse (source `0.0.0.0`), diffuse en broadcast (`255.255.255.255`) une demande pour trouver un serveur, de UDP 68 vers UDP 67.
- **DHCP Offer :** le serveur `192.168.10.1` propose l'adresse `192.168.10.50`, avec le masque, la passerelle, les serveurs DNS, le nom de domaine et la durée du bail.
- **DHCP Request :** le client accepte l'offre et demande formellement l'adresse proposée, en indiquant le serveur choisi.
- **DHCP ACK :** le serveur confirme l'attribution et valide les paramètres de configuration.

L'adresse proposée est bien `192.168.10.50`, et non une adresse du pool, ce qui montre que la réservation par adresse MAC est prioritaire.

![Les quatre paquets DORA dans Wireshark](images/11-wireshark-dora.png)
*Les quatre paquets Discover, Offer, Request et ACK, filtrés avec `bootp`.*

![Détail du paquet Offer](images/12-wireshark-offer.png)
*Détail du paquet Offer : `Your (client) IP address : 192.168.10.50`.*

### 5.3 Cas d'un renouvellement de bail

Lors d'un premier essai, la capture ne contenait que deux paquets, un Request suivi d'un ACK, avec le même identifiant de transaction. Le client disposait déjà d'un bail pour `192.168.10.50` et le redemandait directement, sans repasser par les messages Discover et Offer. Cette capture illustre le renouvellement d'un bail : le serveur confirme la même adresse.

![Premiers essais de capture](images/08-tcpdump-premiers-essais.png)
*Premiers essais de capture avec `tcpdump` : la dernière capture ne contient que 2 paquets, et le fichier appartient à l'utilisateur `tcpdump`.*

![Request suivi de ACK dans Wireshark](images/08b-wireshark-renouvellement.png)
*Capture Wireshark d'un renouvellement : un Request suivi d'un ACK, avec le même Transaction ID.*

## 6. Étape 4 : vérification de la réservation

Le client est déconnecté puis reconnecté plusieurs fois, et son adresse est relevée à chaque fois :

```bash
sudo nmcli device disconnect enp0s3
sudo nmcli device connect enp0s3
sleep 5
ip -br address
```

À chaque renouvellement, le poste dont l'adresse MAC est `08:00:27:6e:fa:bd` reçoit systématiquement l'adresse `192.168.10.50/24`, qui est hors du pool dynamique. Le bail correspondant porte le nom d'hôte `poste-reserve` défini dans la réservation.

![Client après déconnexion et reconnexion](images/13-client-renouvellements.png)
*Après `nmcli device disconnect` puis `connect`, le client reçoit `192.168.10.50/24`.*

![Client après un nouveau cycle de la connexion test-dhcp](images/14-client-test-dhcp.png)
*Même résultat après avoir coupé puis relevé la connexion `test-dhcp`.*

## 7. Étape 5 : base de données MySQL et API REST

### 7.1 Installation des paquets

```bash
sudo apt install kea-admin mysql-server kea-ctrl-agent -y
```

![Installation de kea-admin, mysql-server et kea-ctrl-agent](images/15-installation-mysql-api.png)
*Installation des paquets nécessaires.*

### 7.2 Création de la base et de l'utilisateur

```bash
sudo mysql
```

```sql
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'Passer123';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
SET GLOBAL log_bin_trust_function_creators = 1;
EXIT;
```

![Création de la base kea et de l'utilisateur](images/16-mysql-creation-base.png)
*Création de la base `kea` et de l'utilisateur dans MySQL.*

### 7.3 Initialisation du schéma avec kea-admin

```bash
sudo kea-admin db-init mysql -u kea -p 'Passer123' -n kea
```

La commande crée les tables nécessaires à Kea et affiche la version du schéma à la fin (22.2). Les avertissements sur l'usage d'un mot de passe en ligne de commande sont normaux.

![Sortie de kea-admin db-init](images/17-kea-admin-db-init.png)
*Initialisation du schéma : `Schema version reported after initialization: 22.2`.*

### 7.4 Bascule de la configuration vers MySQL

Le bloc `lease-database` de type `memfile` est remplacé par un bloc de type `mysql`. Un bloc `hooks-libraries` est ajouté pour charger la bibliothèque `lease_cmds`, indispensable à la commande `lease4-get-all`. Son chemin est obtenu avec la commande `find`.

```bash
find /usr/lib -name libdhcp_lease_cmds.so
```

Chemin trouvé : `/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so`

```json
"lease-database": {
  "type": "mysql",
  "name": "kea",
  "user": "kea",
  "password": "Passer123",
  "host": "localhost",
  "port": 3306
},

"hooks-libraries": [
  { "library": "/usr/lib/x86_64-linux-gnu/kea/hooks/libdhcp_lease_cmds.so" }
],
```

![Recherche de la bibliothèque lease_cmds](images/18-hook-lease-cmds.png)
*Recherche du chemin de la bibliothèque `libdhcp_lease_cmds.so`.*

![Nouvelle configuration avec MySQL](images/19-config-mysql.png)
*Écriture de la nouvelle configuration avec le stockage MySQL et le hook `lease_cmds`.*

### 7.5 Redémarrage des services

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
sudo systemctl enable --now kea-ctrl-agent
sudo systemctl status kea-dhcp4-server kea-ctrl-agent
sudo ss -ltnp | grep 8000
```

Les deux services sont actifs, et `kea-ctrl-agent` écoute sur `127.0.0.1`, port 8000 (première commande de la capture de la section 7.6).

Le client est ensuite déconnecté puis reconnecté pour qu'un bail soit enregistré dans la base.

![Les deux services actifs](images/20-services-actifs.png)
*`kea-dhcp4-server` et `kea-ctrl-agent` sont tous deux `active (running)`.*

### 7.6 Interrogation de l'API REST

Une première requête sans identifiants, comme dans le cours, a renvoyé la réponse suivante :

```json
{ "result": 401, "text": "Unauthorized" }
```

Dans l'environnement utilisé (Ubuntu 25.10), le paquet `kea-ctrl-agent` protège l'API par une authentification de base : l'utilisateur est `kea-api` et son mot de passe est stocké dans le fichier `/etc/kea/kea-api-password`. La requête est donc refaite avec ces identifiants :

```bash
KEA_PW=$(sudo cat /etc/kea/kea-api-password)
curl -s -u "kea-api:$KEA_PW" -X POST \
  -H "Content-Type: application/json" \
  -d '{ "command": "lease4-get-all", "service": ["dhcp4"] }' \
  http://127.0.0.1:8000 | python3 -m json.tool
```

La réponse indique « 1 IPv4 lease(s) found » avec un résultat 0, et le bail de l'adresse réservée :

```json
[
  {
    "arguments": {
      "leases": [
        {
          "client-id": "01:08:00:27:6e:fa:bd",
          "cltt": 1796859886,
          "fqdn-fwd": false,
          "fqdn-rev": false,
          "hostname": "poste-reserve",
          "hw-address": "08:00:27:6e:fa:bd",
          "ip-address": "192.168.10.50",
          "state": 0,
          "subnet-id": 1,
          "valid-lft": 3600
        }
      ]
    },
    "result": 0,
    "text": "1 IPv4 lease(s) found."
  }
]
```

![Port 8000 en écoute et erreur 401](images/21-api-401.png)
*Le port 8000 est en écoute, la requête sans identifiants renvoie 401, et la configuration de `kea-ctrl-agent` montre l'authentification de base.*

![Réponse de lease4-get-all](images/22-api-lease4-get-all.png)
*Commande `curl` avec identifiants et réponse JSON de `lease4-get-all`.*

### 7.7 Vérification dans la base MySQL

Pour prouver que le bail est bien stocké dans la base, et non plus dans le fichier CSV, la table `lease4` est interrogée directement :

```bash
sudo mysql -e "SELECT INET_NTOA(address) AS ip, HEX(hwaddr) AS mac,
  valid_lifetime FROM kea.lease4;"
```

![SELECT sur la table kea.lease4](images/23-select-lease4.png)
*La table `kea.lease4` contient le bail de `192.168.10.50`.*

La réponse de l'API et la ligne présente dans la table `lease4` valident le point de vérification du TP : le bail du poste réservé provient de la base MySQL, ce qui prouve que le backend a bien basculé.

## 8. Difficultés rencontrées et solutions

| Difficulté | Solution |
|---|---|
| **Sous-réseau du cours inadapté** : `192.168.10.0/24` ne correspondait pas au réseau réel des machines. | Un réseau interne VirtualBox dédié a été créé, avec une carte supplémentaire sur le serveur (`enp0s9`), et Kea n'écoute que sur cette interface. |
| **Capture incomplète** : un premier essai ne montrait que Request et ACK, car le client avait déjà un bail. | Une connexion réseau neuve, sans historique, a permis d'obtenir le cycle complet. |
| **Erreur d'écriture de tcpdump** : le fichier de capture existait déjà et appartenait à l'utilisateur `tcpdump`. | Un nouveau nom de fichier et l'option `-Z root` ont résolu le problème. |
| **Erreur 401 de l'API** : l'API de `kea-ctrl-agent` exige une authentification dans cet environnement. | Les identifiants stockés dans `/etc/kea/kea-api-password` ont été utilisés avec `curl`. |

## 9. Conclusion

Ce TP a permis de déployer un serveur DHCP Kea fonctionnel : le client obtient une adresse via le cycle DORA, la réservation par adresse MAC attribue toujours la même adresse au poste concerné, et les baux sont désormais stockés dans MySQL et consultables par l'API REST, sans manipulation des fichiers de configuration.

Kea conserve les principes du protocole DHCP (DORA, UDP 67 et 68), tout en apportant une configuration au format JSON, un stockage des baux dans une base de données et une API REST qui permet de piloter le service à chaud, ce qui ouvre la voie à une administration automatisée.
