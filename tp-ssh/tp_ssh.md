# Compte rendu du TP : Mise en place du protocole SSH

| | |
|---|---|
| **Étudiante** | Nogaye |
| **Formation** | L3 GLSI, DGI-ESP / UCAD |
| **Module** | Services Réseaux Avancés |
| **Enseignant** | Dr. GUEYE |
| **Année universitaire** | 2026-2027 |
| **Date** | 19 novembre 2026 |

## Table des matières

1. [Introduction](#introduction)
2. [Environnement de travail](#environnement-de-travail)
3. [Installation du serveur SSH](#1-installation-du-serveur-ssh)
4. [Connexion SSH depuis le client](#2-connexion-ssh-depuis-le-client)
5. [Configuration des clés SSH](#3-configuration-des-clés-ssh)
6. [Tunnel SSH en ligne de commande](#4-tunnel-ssh-en-ligne-de-commande)
7. [Difficultés rencontrées](#difficultés-rencontrées)
8. [Conclusion](#conclusion)

## Introduction

SSH (Secure Shell) est un protocole qui permet d'accéder à une machine distante de façon sécurisée : les échanges sont chiffrés et l'identité des machines et des utilisateurs est vérifiée. Ce TP a pour objectif de comprendre comment utiliser SSH pour sécuriser l'accès à une machine distante. Il comprend quatre parties : l'installation du serveur SSH, la connexion depuis un client, la configuration de l'authentification par clés et la création de tunnels SSH.

## Environnement de travail

Le sujet demande deux machines reliées par un réseau. J'ai utilisé **Docker Desktop** sous Windows pour créer deux conteneurs basés sur l'image `ubuntu:24.04`, reliés par un réseau Docker dédié nommé `tp-ssh`. Je n'ai pas pu utiliser de machines virtuelles, car elles ne démarraient plus à cause d'un conflit entre VirtualBox et WSL2. Chaque conteneur dispose de sa propre adresse IP, de son propre serveur SSH et de ses propres utilisateurs, ce qui reproduit le scénario du TP.

| Machine | Nom du conteneur | Adresse IP | Utilisateur |
|---|---|---|---|
| Serveur SSH | `serveur` | 172.18.0.2 | `nogaye` |
| Client SSH (Linux) | `client` | 172.18.0.3 | `maman` |
| Client SSH (Windows) | PowerShell | `localhost`, port 2222 | - |

Le port 22 du conteneur serveur est redirigé vers le port 2222 de Windows, ce qui permet de jouer aussi le rôle du client Windows demandé dans le sujet.

Commandes de préparation :

```powershell
docker network create tp-ssh
docker run -dit --name serveur --hostname serveur --network tp-ssh -p 2222:22 ubuntu:24.04
docker run -dit --name client --hostname client --network tp-ssh ubuntu:24.04
docker ps
```

Les adresses IP et les noms d'utilisateurs diffèrent de ceux du sujet (192.168.1.169, `mame`, `bousso`) à cause de cet environnement, mais le principe est identique.

![docker ps montrant les conteneurs serveur et client](images/01-docker-ps.png)

## 1. Installation du serveur SSH

Dans le conteneur serveur, j'ai installé le paquet `openssh-server` et démarré le service. Un conteneur n'utilisant pas systemd, j'ai employé la commande `service` à la place de `systemctl`.

```bash
apt update
apt install -y openssh-server net-tools iproute2 nano
service ssh start
service ssh status
```

![service ssh status](images/02-ssh-status.png)

Je vérifie ensuite que le port 22 est ouvert :

```bash
netstat -anp | grep -w 22
```

Le résultat montre deux lignes à l'état `LISTEN` : une sur `0.0.0.0:22` (IPv4) et une sur `:::22` (IPv6). Le service `sshd` écoute donc bien sur toutes les interfaces.

![netstat port 22](images/03-netstat-22.png)

J'ai également créé l'utilisateur `nogaye` sur le serveur, puis relevé l'adresse IP du serveur :

```bash
adduser nogaye
ip a
```

L'adresse du serveur est **172.18.0.2** sur l'interface `eth0`.

![ip a sur le serveur](images/04-ip-serveur.png)

## 2. Connexion SSH depuis le client

Depuis le conteneur client, après avoir installé `openssh-client`, je me connecte au serveur :

```bash
apt update
apt install -y openssh-client iproute2 openssh-server
ssh nogaye@172.18.0.2
```

À la première connexion, SSH affiche l'empreinte (fingerprint) de la clé du serveur et demande confirmation. Cette étape permet de vérifier l'identité du serveur : après acceptation, l'empreinte est enregistrée dans le fichier `known_hosts` du client. Après saisie du mot de passe, le message d'accueil d'Ubuntu 24.04 s'affiche et l'invite devient `nogaye@serveur:~$`, ce qui prouve que la connexion est établie.

![Connexion SSH du client vers le serveur](images/05-connexion-client.png)

La connexion depuis Windows se fait de la même manière dans PowerShell :

```powershell
ssh nogaye@localhost -p 2222
```

![Connexion SSH depuis Windows](images/06-connexion-windows.png)

## 3. Configuration des clés SSH

L'authentification par clés remplace le mot de passe par une paire de clés : une clé privée, qui reste secrète, et une clé publique, qui peut être distribuée. La machine qui possède la clé publique autorise celle qui détient la clé privée correspondante.

### 3.1 Génération de la paire de clés sur le serveur

```bash
ssh-keygen -t ed25519
```

J'ai accepté l'emplacement par défaut et laissé la passphrase vide. Les fichiers sont créés dans `~/.ssh` :

```bash
ls -a
cd ~/.ssh
ls
cat id_ed25519.pub
```

On y trouve `id_ed25519` (clé privée) et `id_ed25519.pub` (clé publique).

![Génération de la clé et contenu de .ssh](images/07-keygen-serveur.png)

### 3.2 Envoi de la clé publique vers le client

Sur le client, j'ai créé l'utilisateur `maman` et démarré le serveur SSH pour qu'il puisse recevoir des fichiers :

```bash
adduser maman
service ssh start
```

Depuis le serveur, j'envoie ensuite la clé publique avec `scp` :

```bash
scp id_ed25519.pub maman@172.18.0.3:/home/maman
```

La sortie indique `100%` : le transfert est complet. Je vérifie la présence du fichier sur le client :

```bash
ls /home/maman
```

![scp et vérification sur le client](images/08-scp.png)

### 3.3 Test de connectivité sans mot de passe

Pour que le client accepte la clé, elle doit figurer dans le fichier `~/.ssh/authorized_keys` de l'utilisateur sur le client. Je l'ai ajoutée avec les bonnes permissions (SSH ignore la clé si les droits sont trop ouverts) :

```bash
mkdir -p /home/maman/.ssh
cat /home/maman/id_ed25519.pub >> /home/maman/.ssh/authorized_keys
chown -R maman:maman /home/maman/.ssh
chmod 700 /home/maman/.ssh
chmod 600 /home/maman/.ssh/authorized_keys
```

Depuis le serveur :

```bash
ssh maman@172.18.0.3
```

La connexion s'établit **sans demande de mot de passe**, ce qui valide l'authentification par clé.

![Connexion sans mot de passe du serveur vers le client](images/09-connexion-sans-mdp.png)

### 3.4 Méthode standard avec `ssh-copy-id`

Dans la pratique, on génère la paire de clés sur le client, puis on installe la clé publique sur le serveur avec `ssh-copy-id`, qui la place automatiquement dans `authorized_keys` avec les bonnes permissions :

```bash
ssh-keygen -t ed25519
ssh-copy-id nogaye@172.18.0.2
ssh nogaye@172.18.0.2
```

La commande `ssh-copy-id` indique `Number of key(s) added: 1`, et la connexion suivante se fait sans mot de passe.

![ssh-copy-id puis connexion sans mot de passe](images/10-ssh-copy-id.png)

## 4. Tunnel SSH en ligne de commande

Un tunnel SSH fait transiter un autre protocole (HTTP, MySQL, FTP...) à l'intérieur d'une connexion SSH. Les données sont chiffrées et passent par le seul port SSH, ce qui permet d'accéder à un service sans l'exposer directement. L'option `-L` crée une redirection de port local :

```text
ssh -L port_local:adresse_destination:port_destination utilisateur@serveur
```

### 4.1 Tunnel vers le serveur web

J'ai installé Apache sur le serveur :

```bash
apt install -y apache2
service apache2 start
```

Puis, depuis PowerShell sur Windows, j'ai créé le tunnel :

```powershell
ssh -L 1024:127.0.0.1:80 nogaye@localhost -p 2222
```

Cette commande redirige le port 1024 de Windows vers le port 80 du serveur, à travers SSH. La fenêtre doit rester ouverte tant que le tunnel est utilisé.

![Commande du tunnel dans PowerShell](images/11-tunnel-apache-commande.png)

En ouvrant `http://localhost:1024` dans le navigateur, la page par défaut d'Apache s'affiche : le trafic HTTP transite bien par le tunnel.

![Page Apache sur localhost:1024](images/12-navigateur-apache.png)

### 4.2 Tunnel vers la base de données MariaDB

Sur le serveur, j'ai installé MariaDB et créé une base de test :

```bash
apt install -y mariadb-server
service mariadb start
mariadb
```

```sql
CREATE DATABASE tpssh;
CREATE USER 'tp'@'localhost' IDENTIFIED BY 'tp123';
GRANT ALL PRIVILEGES ON tpssh.* TO 'tp'@'localhost';
FLUSH PRIVILEGES;
USE tpssh;
CREATE TABLE test (id INT, message VARCHAR(50));
INSERT INTO test VALUES (1, 'Tunnel SSH OK');
EXIT;
```

Depuis le client, j'ai créé le tunnel vers le port 3306 du serveur :

```bash
apt install -y mariadb-client
ssh -L 3307:127.0.0.1:3306 nogaye@172.18.0.2
```

Puis, dans un second terminal du client, je me connecte à la base à travers le tunnel (l'adresse `127.0.0.1` est nécessaire pour forcer l'usage du réseau) :

```bash
mariadb -h 127.0.0.1 -P 3307 -u tp -p
```

```sql
SHOW DATABASES;
USE tpssh;
SELECT * FROM test;
```

La requête renvoie la ligne `Tunnel SSH OK`, ce qui prouve que la connexion à la base passe bien par le tunnel SSH.

![Tunnel MariaDB et résultat de la requête](images/13-tunnel-mariadb.png)

## Difficultés rencontrées

- **Emplacement de la clé** : lors du premier `ssh-keygen`, j'avais saisi un chemin personnalisé à la question sur l'emplacement du fichier, ce qui a placé la clé hors de `~/.ssh`. J'ai supprimé ces fichiers et régénéré la clé en acceptant l'emplacement par défaut.
- **Tunnel inactif** : le navigateur affichait d'abord `ERR_CONNECTION_REFUSED` sur `localhost:1024`. Cela venait du fait que la session SSH portant le tunnel n'était pas ouverte. Une fois la commande relancée et la fenêtre laissée ouverte, la page Apache s'est affichée.
- **Avertissement sur l'empreinte de l'hôte** : après avoir recréé le conteneur serveur, la connexion depuis Windows affichait `REMOTE HOST IDENTIFICATION HAS CHANGED`. Le nouveau conteneur avait généré de nouvelles clés d'hôte, qui ne correspondaient plus à l'empreinte enregistrée dans `known_hosts`. J'ai supprimé l'ancienne empreinte avec `ssh-keygen -R "[localhost]:2222"`, puis accepté la nouvelle. Ce mécanisme sert à détecter une usurpation de serveur.
- **Connexion refusée** : après la recréation des conteneurs, la connexion au serveur affichait `Connection refused`, car le service SSH n'était pas démarré. Il faut le relancer avec `service ssh start`.
- **Environnement Docker** : l'absence de systemd dans les conteneurs a nécessité l'emploi de `service` à la place de `systemctl`.

## Conclusion

Ce TP m'a permis de mettre en place un serveur SSH, de m'y connecter depuis des clients Linux et Windows, de configurer l'authentification par clés pour supprimer le mot de passe, et de créer des tunnels pour faire transiter des protocoles comme HTTP et MySQL. J'en retiens que SSH ne sert pas seulement à ouvrir un terminal distant : il sécurise aussi les transferts de fichiers (`scp`) et permet de protéger des services qui ne sont pas chiffrés par défaut. Dans un contexte réel, on renforcerait encore la sécurité en désactivant l'authentification par mot de passe, en interdisant la connexion directe de `root` et en changeant le port par défaut.
