# TP DNS — BIND9, Kea DHCP, zone secondaire et sécurisation

| | |
|---|---|
| **Binôme** | Ndeye Nogaye SY · Fatoumata Mandioula DIALLO |
| **Formation** | L3 GLSI-A — École Supérieure Polytechnique (ESP/UCAD), Dakar |
| **Groupe** | 5 |
| **Domaine** | `groupe5.lab` |
| **Réseau** | `192.168.5.0/24` |
| **Date de réalisation** | 15 – 16 décembre 2026 |

> **Convention des captures** : toutes les captures sont dans le dossier `images/` et gardent leur nom d'origine (`0.png`, `1_5.png`, `2_4.png`, …). Le chemin complet `images/<nom>.png` est utilisé dans ce rapport pour qu'il n'y ait aucun conflit avec les fichiers des autres binômes sur le dépôt.

---

## Sommaire

0. [Architecture et préparation des machines](#0-architecture-et-préparation-des-machines)
1. [Cache récursif BIND9](#1-cache-récursif-bind9)
2. [Zone directe](#2-zone-directe)
3. [Zone inverse](#3-zone-inverse)
4. [Intégration de Kea (DHCP)](#4-intégration-de-kea-dhcp)
5. [Serveur secondaire ns2](#5-serveur-secondaire-ns2)
6. [Sécurisation](#6-sécurisation)
7. [Difficultés rencontrées](#7-difficultés-rencontrées)
8. [Conclusion](#8-conclusion)

---

## 0. Architecture et préparation des machines

### Plan d'adressage

| Machine | Rôle | Adresse IP (réseau `labnet`) |
|---|---|---|
| `ns1` | DNS primaire (BIND9) | `192.168.5.10` |
| `ns2` | DNS secondaire (BIND9) | `192.168.5.11` |
| `dhcp` | Serveur DHCP (Kea) | `192.168.5.5` |
| `srv-web` | Serveur SSH + noVNC | `192.168.5.20` |
| `client1` | Client (adresse obtenue en DHCP) | `192.168.5.100` (pool `.100 – .200`) |

### Ce que nous avons fait

Nous avons préparé les cinq machines virtuelles (VirtualBox, Ubuntu 25.10) : mode console, noms d'hôte distincts, et connexion de toutes les VM à un même réseau interne VirtualBox nommé `labnet`.

### Comment

- Passage en mode console (sans interface graphique) :

  ```bash
  sudo systemctl set-default multi-user.target
  sudo reboot
  ```

  ![Mode console](images/0.png)

- Nom d'hôte de chaque VM (les VM sont des clones, on régénère aussi le `machine-id`) :

  ```bash
  sudo hostnamectl set-hostname ns1
  sudo rm -f /etc/machine-id /var/lib/dbus/machine-id
  sudo systemd-machine-id-setup
  sudo sed -i 's/^127\.0\.1\.1.*/127.0.1.1 ns1/' /etc/hosts
  ```

  | Machine | Capture |
  |---|---|
  | ns1 | ![ns1](images/0_1.png) ![Connexion ns1](images/0_1_1.png) |
  | ns2 | ![ns2](images/0_2.png) |
  | dhcp | ![dhcp](images/0_3.png) |
  | srv-web | ![srv-web et service SSH actif](images/0_4.png) |

- Ajout d'une deuxième carte réseau sur le réseau interne `labnet` pour chaque VM (client1 sur sa carte 1) :

  ```powershell
  .\VBoxManage.exe modifyvm "ns1" --nic2 intnet --intnet2 labnet
  ```

  ![VBoxManage labnet](images/1.png)

- Adresse IP fixe sur `ns1` (profil NetworkManager `labnet`, `192.168.5.10/24`), puis vérification :

  ```bash
  sudo nmcli connection add type ethernet ifname enp0s8 con-name labnet \
       ipv4.method manual ipv4.addresses 192.168.5.10/24
  sudo nmcli connection up labnet
  ip -br a
  ping -c 2 8.8.8.8
  ```

  ![Configuration réseau de ns1](images/1_1.png)
  ![ip -br a sur ns1](images/1_1_1.png)
  ![Ping 8.8.8.8](images/1_1_2.png)

### Résultat

Les VM sont nommées, reliées au réseau `labnet`, et `ns1` a l'adresse `192.168.5.10` avec accès à Internet (utile pour les redirecteurs).

---

## 1. Cache récursif BIND9

### Ce que nous avons fait

Nous avons installé BIND9 sur `ns1` et l'avons configuré en **cache récursif** avec des redirecteurs (`8.8.8.8`, `1.1.1.1`) et une ACL qui limite les requêtes au LAN.

### Comment

```bash
sudo apt update
sudo apt install -y bind9 bind9-utils bind9-dnsutils
```

![Installation de BIND9](images/1_2.png)

Fichier `/etc/bind/named.conf.options` :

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
    forwarders { 8.8.8.8; 1.1.1.1; };
    forward only;
    dnssec-validation auto;
};
```

![named.conf.options](images/1_3.png)

```bash
sudo systemctl restart named
sudo systemctl status named --no-pager
```

![Service named actif](images/1_4.png)

Test du cache : la même requête `dig` lancée deux fois.

```bash
dig @192.168.5.10 www.wikipedia.org
```

| Essai | Capture | Query time |
|---|---|---|
| 1ʳᵉ requête (résolution complète) | ![Premier dig](images/1_4_1.png) | **284 msec** |
| 2ᵉ requête (réponse du cache) | ![Second dig](images/1_4_2.png) | **1 msec** |

### Résultat

Le temps de réponse passe de 284 ms à 1 ms : la réponse est servie par le cache de `ns1`.

---

## 2. Zone directe

### Ce que nous avons fait

Nous avons créé la zone `groupe5.lab` sur `ns1` avec les enregistrements SOA, NS, A (toutes les machines), CNAME (`ssh` et `novnc` vers `srv-web`), MX et TXT (SPF). Nous l'avons validée avec `named-checkzone`, testée avec `dig`, puis utilisée pour nous connecter par nom en SSH et noVNC.

### Comment

Déclaration de la zone dans `/etc/bind/named.conf.local` :

```
zone "groupe5.lab" {
    type master;
    file "/etc/bind/zones/db.groupe5.lab";
};
```

![Déclaration de la zone](images/1_5_1.png)

Fichier de zone `/etc/bind/zones/db.groupe5.lab` :

```
$TTL 604800
@   IN  SOA ns1.groupe5.lab. admin.groupe5.lab. (
            2026121601  ; serial
            604800      ; refresh
            86400       ; retry
            2419200     ; expire
            604800 )    ; negative cache TTL

@       IN  NS      ns1.groupe5.lab.
@       IN  NS      ns2.groupe5.lab.

ns1     IN  A       192.168.5.10
ns2     IN  A       192.168.5.11
dhcp    IN  A       192.168.5.5
srv-web IN  A       192.168.5.20
client1 IN  A       192.168.5.100

ssh     IN  CNAME   srv-web
novnc   IN  CNAME   srv-web

@       IN  MX 10   srv-web.groupe5.lab.
@       IN  TXT     "v=spf1 mx -all"
```

![Fichier de zone commenté](images/1_5.png)
![Fichier de zone (autre vue)](images/1_5_0.png)

Validation et rechargement :

```bash
sudo named-checkzone groupe5.lab /etc/bind/zones/db.groupe5.lab
sudo named-checkconf
sudo systemctl reload named
```

![named-checkzone OK](images/1_5_2.png)

Tests avec `dig` (A, CNAME, MX, TXT, SOA) :

```bash
dig @192.168.5.10 ns1.groupe5.lab +short
dig @192.168.5.10 srv-web.groupe5.lab +short
dig @192.168.5.10 ssh.groupe5.lab
dig @192.168.5.10 groupe5.lab MX +short
dig @192.168.5.10 groupe5.lab TXT +short
dig @192.168.5.10 groupe5.lab SOA +short
```

![Premiers tests dig](images/1_5_3.png)

**Configuration de `srv-web`** (IP fixe `192.168.5.20`) et connexion par nom :

```bash
sudo nmcli connection add type ethernet ifname enp0s8 con-name labnet \
     ipv4.method manual ipv4.addresses 192.168.5.20/24
sudo nmcli connection up labnet
```

![IP de srv-web](images/1_6_1.png)

```bash
sudo resolvectl dns enp0s8 192.168.5.10
sudo resolvectl domain enp0s8 groupe5.lab
ssh fatoumata-mandioula@ssh.groupe5.lab
```

![Connexion SSH par nom](images/1_6.png)

Test du service noVNC par son nom (`novnc.groupe5.lab`, port 6080) :

```bash
curl -I http://novnc.groupe5.lab:6080/vnc.html
```

![noVNC par nom : HTTP 200](images/1_6_2.png)

**Modification de la zone avec incrément du serial** (ajout de l'enregistrement TXT SPF, serial `…01` → `…02`) :

```bash
echo 'groupe5.lab. 604800 IN TXT "v=spf1 mx -all"' | sudo tee -a /etc/bind/zones/db.groupe5.lab
sudo sed -i 's/2026121601/2026121602/' /etc/bind/zones/db.groupe5.lab
sudo named-checkzone groupe5.lab /etc/bind/zones/db.groupe5.lab
sudo systemctl reload named
```

![Ajout TXT et serial 02](images/1_7.png)

Tests complets après modification :

![dig ns1, srv-web, ssh](images/1_7_1.png)
![dig novnc, MX, TXT, SOA, NS](images/1_7_2.png)
![SSH par nom depuis ns1](images/1_7_3.png)

### Résultat

La zone est chargée sans erreur (`OK`). Les A, CNAME (`ssh`, `novnc` → `srv-web` → `192.168.5.20`), MX (`10 srv-web.groupe5.lab.`), TXT (`v=spf1 mx -all`), SOA et NS répondent correctement, avec le drapeau `aa` (réponse faisant autorité). La connexion SSH par nom (`ssh.groupe5.lab`) et l'accès à noVNC par nom (`novnc.groupe5.lab`) fonctionnent.

---

## 3. Zone inverse

### Ce que nous avons fait

Nous avons créé la zone inverse `5.168.192.in-addr.arpa` avec les enregistrements PTR des machines à adresse fixe (`dhcp`, `ns1`, `ns2`, `srv-web`) et testé avec `dig -x`.

### Comment

Déclaration de la zone dans `named.conf.local` et création de `/etc/bind/zones/db.192.168.5` :

```
zone "5.168.192.in-addr.arpa" {
    type master;
    file "/etc/bind/zones/db.192.168.5";
};
```

```
$TTL 604800
@   IN  SOA ns1.groupe5.lab. admin.groupe5.lab. (
            2026121601 ; serial
            604800 ; refresh
            86400 ; retry
            2419200 ; expire
            604800 ) ; negative cache TTL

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
dig @192.168.5.10 -x 192.168.5.5  +short
dig @192.168.5.10 -x 192.168.5.11 +short
```

![Zone inverse et tests dig -x](images/1_7_4.png)

### Résultat

Les quatre résolutions inverses renvoient les bons noms : `ns1`, `srv-web`, `dhcp` et `ns2` (`.groupe5.lab.`).

---

## 4. Intégration de Kea (DHCP)

### Ce que nous avons fait

Nous avons installé Kea DHCPv4 sur la VM `dhcp` (`192.168.5.5`) pour distribuer aux clients les serveurs DNS et le `domain-name`. Nous avons ensuite vérifié sur `client1`, puis testé `ping srv-web` avec le nom court.

> Le service Kea a été désactivé sur `srv-web` pour qu'un seul serveur DHCP reste actif : voir la capture [`images/0_4.png`](images/0_4.png).

### Comment

- IP fixe de la VM `dhcp` et installation de Kea :

  ```bash
  sudo nmcli connection add type ethernet ifname enp0s8 con-name labnet \
       ipv4.method manual ipv4.addresses 192.168.5.5/24
  sudo nmcli connection up labnet
  ping -c 2 192.168.5.10
  sudo apt install -y kea-dhcp4-server
  ```

  ![IP de la VM dhcp et ping ns1](images/1_8.png)
  ![Installation de kea-dhcp4-server](images/1_8_1.png)

- Configuration `/etc/kea/kea-dhcp4.conf` :

  ```json
  {
    "Dhcp4": {
      "interfaces-config": { "interfaces": [ "enp0s8" ] },
      "lease-database": { "type": "memfile", "lfc-interval": 3600 },
      "valid-lifetime": 3600,
      "option-data": [
        { "name": "domain-name-servers", "data": "192.168.5.10, 192.168.5.11" },
        { "name": "domain-name",         "data": "groupe5.lab" },
        { "name": "domain-search",       "data": "groupe5.lab" }
      ],
      "subnet4": [
        {
          "id": 1,
          "subnet": "192.168.5.0/24",
          "pools": [ { "pool": "192.168.5.100 - 192.168.5.200" } ]
        }
      ],
      "loggers": [
        {
          "name": "kea-dhcp4",
          "output_options": [ { "output": "/var/log/kea/kea-dhcp4.log" } ],
          "severity": "INFO"
        }
      ]
    }
  }
  ```

  ![Configuration de Kea](images/1_8_2.png)

- Démarrage du service :

  ```bash
  sudo systemctl enable --now kea-dhcp4-server
  sudo systemctl status kea-dhcp4-server --no-pager
  ```

  ![Service Kea actif](images/1_8_3.png)

- Vérification sur `client1` (adresse, DNS reçus, nom court) :

  ```bash
  ip -br a
  resolvectl status
  ping -c 2 srv-web
  nslookup srv-web
  ```

  ![client1 : IP, DNS et ping srv-web](images/1_8_4.png)

- Journal de Kea (échange DHCP complet) :

  ```bash
  sudo tail -n 20 /var/log/kea/kea-dhcp4.log
  ```

  ![Journal Kea : DISCOVER, OFFER, REQUEST, ACK](images/1_8_4_1.png)

### Résultat

`client1` reçoit `192.168.5.100/24` par DHCP, avec comme serveurs DNS `192.168.5.10` et `192.168.5.11` et comme domaine `groupe5.lab`. Le journal Kea montre l'échange complet DISCOVER → OFFER → REQUEST → ACK (bail de 3600 s). Grâce au `domain-search`, `ping srv-web` (nom court) fonctionne et répond depuis `srv-web.groupe5.lab (192.168.5.20)`.

---

## 5. Serveur secondaire ns2

### Ce que nous avons fait

Nous avons configuré `ns2` (`192.168.5.11`) en serveur secondaire des deux zones (directe et inverse), avec `allow-transfer` et `notify` côté primaire. Nous avons ensuite modifié la zone en incrémentant le serial pour vérifier la propagation, tenté un AXFR depuis le client et arrêté `ns1` pour vérifier que la résolution continue.

### Comment

- **Côté `ns1`** — autoriser le transfert vers `ns2` et notifier ce dernier (dans `named.conf.local`, pour les deux zones) :

  ```
  allow-transfer { 192.168.5.11; };
  also-notify    { 192.168.5.11; };
  notify yes;
  ```

  ```bash
  sudo named-checkconf
  sudo systemctl reload named
  ```

  ![ns1 : allow-transfer et notify](images/1_9.png)

- **Côté `ns2`** — options (cache récursif limité au LAN) :

  ![named.conf.options de ns2](images/1_9_1.png)

  et zones de type `slave` (`secondary`) pointant vers le primaire :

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

  ```bash
  sudo named-checkconf
  sudo systemctl restart named
  ```

  ![Zones slave sur ns2](images/1_9_2.png)

- **Vérification du transfert initial** : les fichiers de zone apparaissent dans `/var/cache/bind/` de `ns2`, et `ns2` répond (zone directe, inverse et résolution externe).

  ```bash
  ls -l /var/cache/bind/
  dig @192.168.5.11 srv-web.groupe5.lab +short
  dig @192.168.5.11 -x 192.168.5.20 +short
  dig @192.168.5.11 www.wikipedia.org
  ```

  ![Fichiers de zone et tests sur ns2](images/1_9_3.png)

- **Propagation d'une modification** : ajout de `test.groupe5.lab` sur `ns1`, serial `…02` → `…03`.

  ```bash
  echo 'test.groupe5.lab. 604800 IN A 192.168.5.50' | sudo tee -a /etc/bind/zones/db.groupe5.lab
  sudo sed -i 's/2026121602/2026121603/' /etc/bind/zones/db.groupe5.lab
  sudo named-checkzone groupe5.lab /etc/bind/zones/db.groupe5.lab
  sudo systemctl reload named
  ```

  ![Modification de la zone sur ns1](images/1_9_4.png)

  Contrôle sur `ns2` :

  ```bash
  dig @192.168.5.11 test.groupe5.lab +short
  dig @192.168.5.11 groupe5.lab SOA +short
  ```

  ![Propagation constatée sur ns2](images/1_9_5.png)

- **AXFR depuis le client** (avec transfert limité à l'IP de `ns2`) :

  ```bash
  dig @192.168.5.10 groupe5.lab AXFR     # depuis client1
  dig @192.168.5.11 groupe5.lab AXFR     # depuis client1
  ```

  ![AXFR refusé depuis client1](images/1_10.png)

  Le même AXFR lancé depuis `ns2` (le seul autorisé) réussit :

  ![AXFR réussi depuis ns2 : 14 enregistrements](images/1_10_1.png)

- **Arrêt de `ns1`** : avec `ns1` arrêté, `client1` continue de résoudre les noms grâce à `ns2`.

  ```bash
  dig @192.168.5.11 srv-web.groupe5.lab +short
  dig @192.168.5.11 -x 192.168.5.20 +short
  nslookup srv-web
  ping -c 2 srv-web
  ```

  ![Résolution via ns2](images/1_10_2.png)
  ![ping srv-web avec ns1 arrêté](images/1_10_3.png)

### Résultat

- `ns2` charge automatiquement les deux zones depuis `ns1`.
- La modification (serial `…03`) est propagée à `ns2` grâce au `notify` : `test.groupe5.lab` y est résolu et le SOA affiche bien `2026121603`.
- Le client reçoit `Transfer failed` lors d'un AXFR, alors que `ns2` peut transférer la zone complète (14 enregistrements).
- `ns1` arrêté, la résolution directe, inverse et le `ping srv-web` continuent de fonctionner via `ns2` : la haute disponibilité DNS est assurée.

---

## 6. Sécurisation

### 6.1 Protection du transfert de zone par clé TSIG

**Ce que nous avons fait** : le transfert de zone n'était limité que par l'adresse IP de `ns2`. Nous l'avons protégé par une clé TSIG (`hmac-sha256`) partagée entre `ns1` et `ns2`.

**Comment**

1. Génération de la clé sur `ns1`, droits restreints (`root:bind`, `640`) et copie vers `ns2` :

   ```bash
   sudo tsig-keygen -a hmac-sha256 transfer-key | sudo tee /etc/bind/transfer-key.conf
   sudo chown root:bind /etc/bind/transfer-key.conf
   sudo chmod 640 /etc/bind/transfer-key.conf
   scp /tmp/transfer-key.conf fatoumata-mandioula@192.168.5.11:/tmp/
   sudo rm /tmp/transfer-key.conf
   ```

   > Le secret de la clé est volontairement absent de ce rapport.

   ![Génération de la clé TSIG et copie vers ns2](images/1_11.png)
   ![Installation de la clé sur ns2](images/1_11_1.png)

2. Configuration de `ns1` : inclusion de la clé et remplacement de l'autorisation par IP par une autorisation par clé :

   ```bash
   sudo sha256sum /etc/bind/transfer-key.conf     # comparé avec la valeur sur ns2
   sudo sed -i '1i include "/etc/bind/transfer-key.conf";' /etc/bind/named.conf.local
   sudo sed -i 's/allow-transfer { 192.168.5.11; };/allow-transfer { key transfer-key; };/' /etc/bind/named.conf.local
   sudo named-checkconf
   sudo systemctl reload named
   ```

   ![Configuration TSIG sur ns1](images/1_11_2.png)

3. Configuration de `ns2` : inclusion de la clé et déclaration du serveur maître avec sa clé :

   ```
   include "/etc/bind/transfer-key.conf";
   ...
   server 192.168.5.10 { keys { transfer-key; }; };
   ```

   ![Configuration TSIG sur ns2](images/1_11_3.png)

**Tests et résultat**

| Test | Capture | Résultat |
|---|---|---|
| AXFR **sans** clé | ![AXFR sans clé](images/1_11_4.png) | `Transfer failed` |
| AXFR **avec** clé (`dig -y hmac-sha256:transfer-key:…`) | ![Commande avec la clé](images/1_11_5_1.png) ![AXFR avec clé](images/1_11_5.png) | Transfert réussi, ligne `TSIG … NOERROR`, 14 enregistrements |
| Variable `SECRET` supprimée, `rndc retransfer`, vérification du SOA | ![Retransfert](images/1_12.png) | `ns2` à jour (serial `2026121603`) |
| Journal de `ns2` après retransfert | ![Journal TSIG](images/2_4.png) ![Journal TSIG (vue 2)](images/ss.png) | `transferred serial 2026121603: TSIG 'transfer-key'` → `Transfer status: success` |

Seule une requête signée avec la clé peut maintenant obtenir un transfert de zone, et le journal de `ns2` confirme que les transferts utilisent la clé TSIG.

### 6.2 Masquer la version de BIND

**Ce que nous avons fait** : par défaut, BIND révèle sa version via une requête `version.bind` en classe CHAOS, ce qui aide un attaquant à chercher des failles connues.

**Comment**

Avant, depuis `client1` :

```bash
dig @192.168.5.10 version.bind txt chaos +short
dig @192.168.5.11 version.bind txt chaos +short
```

![Version visible avant modification](images/2.png)

Ajout de `version "not disclosed";` dans le bloc `options` de `named.conf.options` sur `ns1` puis sur `ns2` :

```bash
sudo sed -i '0,/^options {/s//options {\n    version "not disclosed";/' /etc/bind/named.conf.options
sudo named-checkconf
sudo systemctl restart named
grep -n "version" /etc/bind/named.conf.options
```

![ns1 : version masquée](images/2_1_1.png)
![ns2 : version masquée](images/2_1.png)

**Résultat**

![Version masquée après modification](images/2_1_2.png)

La réponse est passée de `"9.20.11-1ubuntu2.4-Ubuntu"` à `"not disclosed"` sur les deux serveurs.

### 6.3 Filtrage du port 53 (TCP/UDP) avec UFW

**Ce que nous avons fait** : nous avons activé le pare-feu UFW sur `ns1` et `ns2` avec une politique par défaut `deny incoming`, en n'autorisant que le SSH et le port 53 depuis le LAN `192.168.5.0/24`.

**Comment**

```bash
sudo ufw allow 22/tcp
sudo ufw allow from 192.168.5.0/24 to any port 53 proto udp
sudo ufw allow from 192.168.5.0/24 to any port 53 proto tcp
sudo ufw default deny incoming
sudo ufw --force enable
sudo ufw status verbose
```

| Machine | Capture |
|---|---|
| ns1 | ![UFW sur ns1](images/2_2.png) |
| ns2 | ![UFW sur ns2](images/2_3.png) |

Le premier `ufw status` montrait encore d'anciennes règles ouvrant `53/udp` et `53/tcp` à **n'importe quelle source** (`Anywhere`) : elles rendaient le filtrage inutile. Nous les avons supprimées sur `ns1` pour ne garder que les règles limitées au LAN :

```bash
sudo ufw delete allow 53/udp
sudo ufw delete allow 53/tcp
sudo ufw status verbose
```

![Suppression des règles 53 ouvertes à tous](images/2_7.png)

**Tests**

- Depuis le PC hôte Windows (hors du LAN `192.168.5.0/24`), interrogation de `ns1` via son adresse de gestion :

  ```powershell
  nslookup srv-web.groupe5.lab 192.168.1.11
  ```

  ![Requête bloquée depuis l'hôte : timeout](images/2_5.png)

- Depuis `client1` (dans le LAN), les deux serveurs répondent toujours :

  ![Résolution depuis client1 : OK](images/2_6.png)

- **Analyse des journaux** : le pare-feu journalise les paquets refusés.

  ```bash
  sudo journalctl -k --no-pager | grep "UFW BLOCK" | tail -n 5
  ```

  ![Journal UFW BLOCK](images/2_8.png)

**Résultat** : les requêtes DNS venant de l'extérieur du LAN (ici `SRC=192.168.1.5`, `DPT=53`, protocole UDP) sont bloquées et visibles dans les journaux sous la mention `[UFW BLOCK]`, alors que les clients du LAN continuent de résoudre normalement.

### 6.4 Mise à jour du serial et validation finale

Nous avons corrigé le champ SOA (le nom du serveur primaire sortait avec le domaine en double dans les réponses `dig`), incrémenté le serial à `2026121604`, rechargé `ns1`, puis forcé un transfert sur `ns2`.

![Fichier de zone corrigé](images/bn_version.png)
![Serial 04 sur ns1](images/bn_version._2png.png)
![ns2 synchronisé au serial 04](images/ss-2.png)

Validation finale depuis `client1` : les deux serveurs répondent en direct et en inverse.

```bash
dig @192.168.5.10 srv-web.groupe5.lab +short
dig @192.168.5.11 srv-web.groupe5.lab +short
dig @192.168.5.10 -x 192.168.5.20 +short
```

![Validation finale](images/2_9.png)

---

## 7. Difficultés rencontrées

| Problème | Cause | Solution |
|---|---|---|
| `sed` sur `/etc/hosts` : erreur de syntaxe (captures `0_1.png`, `0_3.png`) | Erreur de saisie dans la commande | Commande retapée correctement |
| `named.service is not active, cannot reload` (`1_11_2.png`) | `named` était resté arrêté sur `ns1` après le test d'arrêt | `sudo systemctl start named` puis `reload` |
| `key 'transfer-key': already exists` sur `ns2` (`1_11_3.png`) | Ligne `include` ajoutée deux fois | Suppression de la ligne en double avec `sed -i '1d'` |
| `kea-dhcp4 -t` : « Unable to open file » (`1_8_3.png`) | Erreur de saisie dans le nom du fichier de la commande de test | Le service a ensuite démarré normalement avec `/etc/kea/kea-dhcp4.conf` |
| Activation de la connexion `lan` sur `client1` en échec : aucune adresse disponible (`1_8_4.png`) | Anciens profils réseau encore présents sur le client | Autoconnect désactivé sur les anciens profils ; `client1` obtient `192.168.5.100` par DHCP |
| Règles UFW sur le port 53 ouvertes à tous (`2_2.png`) | Règles `Anywhere` déjà présentes | Suppression de ces règles (`2_7.png`) |
| Nom du primaire dupliqué dans le SOA (`1_7_2.png`, `1_11_5.png`) | Nom du primaire sans point final, donc complété avec le domaine | Correction du fichier de zone et incrément du serial (`bn_version.png`) |

---

## 8. Conclusion

Ce TP nous a permis de mettre en place une infrastructure DNS complète sur le domaine `groupe5.lab` : un cache récursif avec redirecteurs (réponse en 1 ms au lieu de 284 ms), une zone directe et une zone inverse, la distribution des paramètres DNS par Kea, un serveur secondaire avec propagation automatique des modifications, et une continuité de service quand `ns1` est arrêté.

Côté sécurité, le transfert de zone n'est possible qu'avec la clé TSIG, la version de BIND n'est plus visible, et le port 53 n'est accessible que depuis le LAN, avec les tentatives extérieures visibles dans les journaux UFW.

Le point le plus important à retenir est de toujours **incrémenter le serial** après chaque modification d'une zone : sans cela, `ns2` ne récupère pas les changements.
