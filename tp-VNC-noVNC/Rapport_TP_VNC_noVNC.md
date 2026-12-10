# Compte rendu de TP : Configuration et utilisation de VNC et noVNC

**DGI-ESP 2026-2027 • L3 GLSI • Services Réseaux Avancés**
**Enseignant :** Dr. GUEYE
**Étudiante :** Ndeye Nogaye SY
**Date de réalisation :** 03/12/2026

---

## Objectif

Configurer un serveur VNC sur une machine Linux pour permettre une prise de contrôle distante sécurisée et efficace, puis y accéder depuis un client Windows (RealVNC Viewer) et depuis un navigateur web grâce à noVNC.

## Matériel utilisé

- **Serveur :** machine virtuelle Ubuntu 25.10 sous VirtualBox, adresse IP `192.168.1.11`
- **Client :** PC Windows, adresse IP `192.168.1.10`
- **Logiciels :** TigerVNC (serveur), XFCE (environnement de bureau), RealVNC Viewer (client), OpenSSH (tunnel), noVNC et websockify (accès par navigateur)
- Accès administrateur (`sudo`) sur le serveur

---

## Partie 1 : Installation et configuration du serveur VNC

### Ce que j'ai fait
J'ai mis à jour la machine, installé TigerVNC et XFCE, puis configuré et démarré le serveur VNC. Le serveur tourne sur l'affichage `:2`, donc sur le port **5902** (affichage `:N` → port `5900 + N`).

### Comment

**1. Mise à jour du système et installation des paquets**

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install tigervnc-standalone-server -y
sudo apt install xfce4 xfce4-goodies -y
```

![Mise à jour du système](images/1_1.png)

![Installation de TigerVNC et XFCE](images/1_2.png)

**2. Premier démarrage : l'affichage `:1` est déjà utilisé**

La commande `vncserver :1` a échoué avec le message « A X11 server is already running for display :1 ». J'ai cherché ce qui occupait l'affichage : la session Ubuntu tourne en **Wayland** avec un serveur Xwayland, qui occupe les affichages `:0` et `:1`. J'ai donc choisi l'affichage **`:2`** (port 5902).

```bash
vncserver :1
vncserver -list
ls /tmp/.X11-unix
echo $XDG_SESSION_TYPE
```

![Vérification des serveurs X en cours (session Wayland)](images/1_3.png)

**3. Erreur « Permission denied » sur le fichier `xstartup`**

`vncserver :2` a démarré puis la session s'est arrêtée : le fichier `~/.config/tigervnc/xstartup` n'était pas exécutable. Je l'ai recréé et j'ai ajouté le droit d'exécution.

```bash
vncserver :2
vncserver -kill :2
cat > ~/.config/tigervnc/xstartup << 'EOF'
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
EOF
chmod +x ~/.config/tigervnc/xstartup
```

![Erreur Permission denied sur xstartup](images/1_4.png)

![Création du fichier xstartup et chmod +x](images/1_5.png)

**4. La session XFCE se ferme trop tôt**

Avec `exec startxfce4`, la session s'arrêtait en moins de 3 secondes (message « Caller does not belong to any known session »). XFCE essayait de se rattacher à la session Wayland. Pour corriger, j'ai installé `dbus-x11` et forcé XFCE à utiliser X11 dans `xstartup`.

```bash
sudo apt install dbus-x11 -y
cat > ~/.config/tigervnc/xstartup << 'EOF'
#!/bin/bash
unset WAYLAND_DISPLAY
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
export XDG_SESSION_TYPE=x11
export XDG_CURRENT_DESKTOP=XFCE
export XDG_SESSION_DESKTOP=xfce
xrdb $HOME/.Xresources
exec dbus-launch --exit-with-session startxfce4
EOF
chmod +x ~/.config/tigervnc/xstartup
```

![Démarrage XFCE qui échoue](images/1_6.png)

![xstartup avec dbus-launch et variables X11](images/1_7.png)

**5. Nettoyage des anciens processus XFCE puis démarrage**

Des processus XFCE d'anciens essais restaient actifs. Je les ai arrêtés, puis j'ai ajouté `export GDK_BACKEND=x11` dans `xstartup` avant de relancer le serveur.

```bash
vncserver -kill :2
pkill -u "$USER" -f xfce4
pkill -u "$USER" -f 'xfwm4|xfdesktop|xfsettingsd|Thunar|xfconfd'
vncserver :2
ss -tlnp | grep 5902
ps -eo pid,cmd | grep xfce4-session | grep -v grep
```

![Arrêt des processus XFCE restants](images/1_8.png)

![xstartup final avec GDK_BACKEND=x11](images/1_9.png)

![Serveur VNC démarré : port 5902 en écoute et xfce4-session actif](images/1_10.png)

### Résultat
Le serveur VNC démarre correctement sur l'affichage `:2`. Le port **5902** est en écoute et la session `xfce4-session` tourne. À ce stade, le serveur n'accepte que les connexions locales (`127.0.0.1`).

---

## Partie 2 : Connexion depuis un client Windows (RealVNC Viewer)

### Ce que j'ai fait
J'ai ouvert le serveur aux connexions du réseau, vérifié l'accès au port 5902 depuis Windows, installé RealVNC Viewer et ouvert une session sur le bureau distant.

### Comment

**1. Autoriser les connexions du réseau sur le serveur**

Je relève l'adresse IP de la machine (`192.168.1.11`), puis je relance le serveur avec l'option `-localhost no`. Le port 5902 écoute alors sur `0.0.0.0`. Le pare-feu `ufw` est inactif, il ne bloque donc rien.

```bash
ip a show enp0s3
vncserver -kill :2
vncserver :2 -localhost no
ss -tlnp | grep 5902
sudo ufw status
```

![Adresse IP, redémarrage avec -localhost no, port en écoute, ufw inactif](images/2_1.png)

**2. Tester le port depuis Windows**

```powershell
Test-NetConnection -ComputerName 192.168.1.11 -Port 5902
```

![Test du port 5902 depuis Windows : TcpTestSucceeded = True](images/2_2.png)

**3. Installer RealVNC Viewer**

```powershell
winget search "vnc viewer"
winget install --id XP99DVCPGKTXNJ --source msstore
```

![Recherche de RealVNC Viewer avec winget](images/2_3.png)

![Installation de RealVNC Viewer](images/2_4.png)

![Interface de RealVNC Viewer](images/2_5.png)

**4. Se connecter**

Dans RealVNC Viewer, j'entre `192.168.1.11:2` (adresse du serveur et affichage `:2`). Le logiciel avertit que la connexion n'est pas chiffrée : je continue, puis je saisis le mot de passe VNC (celui défini sur le serveur, pas celui d'un compte RealVNC).

![Avertissement : connexion non chiffrée](images/2_6.png)

![Saisie du mot de passe VNC](images/2_7.png)

![Bureau XFCE du serveur affiché sur Windows](images/2_8.png)

**5. Tester le contrôle à distance**

J'ai ouvert un terminal dans la session distante et lancé `ip a`.

![Terminal ouvert dans la session distante](images/2_9.png)

### Résultat
La connexion fonctionne et je contrôle le bureau Ubuntu depuis Windows. Mais le flux VNC n'est **pas chiffré** : RealVNC le signale, et les saisies et le mot de passe pourraient être interceptés sur le réseau. La partie suivante règle ce problème.

---

## Partie 3 : Sécuriser la connexion avec un tunnel SSH

### Ce que j'ai fait
J'ai fermé l'accès direct au port 5902 et fait passer VNC dans un tunnel SSH chiffré.

### Comment

**1. Activer SSH et limiter VNC à la machine locale**

Je démarre le service SSH, puis je relance le serveur VNC **sans** l'option `-localhost no`. Le port 5902 n'écoute plus que sur `127.0.0.1` : il n'est plus accessible directement depuis le réseau.

```bash
sudo systemctl enable --now ssh
sudo systemctl status ssh --no-pager
vncserver -kill :2
vncserver :2
ss -tlnp | grep 5902
```

![SSH actif et VNC limité à 127.0.0.1](images/3_1.png)

**2. Créer le tunnel depuis Windows**

Le port local 5902 de Windows est relié au port 5902 du serveur, à travers SSH :

```powershell
ssh -L 5902:localhost:5902 utilisateur@192.168.1.11
```

![Ouverture du tunnel SSH](images/3_2.png)

**3. Se connecter à travers le tunnel**

Pendant que la fenêtre SSH reste ouverte, je me connecte dans RealVNC Viewer à `localhost:5902`. Le logiciel affiche encore l'avertissement « non chiffré » : il ne voit que la connexion locale. Le trafic est en réalité chiffré par SSH entre les deux machines.

![Connexion à localhost:5902](images/3_3.png)

![Bureau distant affiché à travers le tunnel](images/3_4.png)

**4. Vérifier côté serveur**

Les journaux SSH montrent la connexion acceptée depuis le client (`192.168.1.10`).

```bash
sudo journalctl -u ssh --no-pager | tail -20
```

![Journal SSH : connexion acceptée depuis 192.168.1.10](images/3_5.png)

### Résultat
Le bureau distant s'affiche à travers le tunnel SSH. Le port 5902 n'est plus exposé sur le réseau et le trafic VNC est chiffré.

---

## Partie 4 : Installation et utilisation de noVNC

### Ce que j'ai fait
J'ai installé noVNC et websockify pour accéder au bureau distant **depuis un navigateur web**, sans installer de client sur le poste.

### Comment

**1. Installer les outils et télécharger noVNC**

```bash
sudo apt install git python3-pip -y
cd /opt
sudo git clone https://github.com/novnc/noVNC.git
cd /opt/noVNC
sudo apt install websockify -y
```

![Installation de git et pip](images/4_1.png)

![Clonage de noVNC et installation de websockify](images/4_2.png)

**2. Lancer le proxy noVNC**

noVNC relie le port web **6080** au serveur VNC (`localhost:5902`) grâce à websockify, qui traduit WebSocket en VNC.

```bash
vncserver -list
ss -tlnp | grep 5902
./utils/novnc_proxy --vnc localhost:5902
```

![Démarrage de novnc_proxy sur le port 6080](images/4_3.png)

**3. Accéder au bureau depuis le navigateur**

J'ouvre `http://192.168.1.11:6080/vnc.html` dans Chrome, puis je clique sur **Connecter** et saisis le mot de passe VNC. Le navigateur signale que la page n'est pas en HTTPS.

![Page d'accueil de noVNC](images/4_4.png)

![Bureau distant dans le navigateur](images/4_5.png)

**4. Sécuriser l'accès noVNC avec un tunnel SSH**

Comme noVNC tourne sans certificat (pas de HTTPS), je passe aussi par un tunnel SSH, puis j'ouvre `http://localhost:6080/vnc.html`.

```powershell
ssh -L 6080:localhost:6080 utilisateur@192.168.1.11
```

![Tunnel SSH pour le port 6080](images/4_6.png)

![noVNC à travers le tunnel](images/4_7.png)

### Résultat
Le bureau Ubuntu est accessible depuis un simple navigateur, directement ou à travers un tunnel SSH.

---

## Partie 5 : Démarrage automatique avec systemd

### Ce que j'ai fait
J'ai créé deux services systemd pour que le serveur VNC et noVNC démarrent automatiquement avec la machine, sans lancer les commandes à la main.

### Comment

**1. Créer les fichiers de service**

Après avoir arrêté le serveur lancé à la main (`vncserver -kill :2`), j'ai créé :

- `/etc/systemd/system/vncserver@.service` : lance TigerVNC sur l'affichage `%i` (modèle de service, `%i` vaut ici `2`) ;
- `/etc/systemd/system/novnc.service` : lance noVNC après le serveur VNC, avec redémarrage automatique en cas d'échec.

```ini
# /etc/systemd/system/vncserver@.service
[Unit]
Description=TigerVNC server sur display %i
After=network.target

[Service]
Type=forking
User=utilisateur
WorkingDirectory=/home/utilisateur
ExecStartPre=-/usr/bin/vncserver -kill :%i
ExecStart=/usr/bin/vncserver :%i
ExecStop=/usr/bin/vncserver -kill :%i

[Install]
WantedBy=multi-user.target
```

```ini
# /etc/systemd/system/novnc.service
[Unit]
Description=noVNC
After=network.target vncserver@2.service

[Service]
Type=simple
ExecStart=/opt/noVNC/utils/novnc_proxy --vnc localhost:5902
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

![Création des deux services](images/4_8.png)

**2. Activer et démarrer les services**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@2.service
sudo systemctl enable --now novnc.service
systemctl status vncserver@2.service novnc.service --no-pager
```

![Activation des services et état de vncserver@2](images/5_1.png)

![État du service noVNC](images/5_2.png)

**3. Vérifier les ports et accéder au bureau**

```bash
ss -tlnp | grep -E '5902|6080'
ip a show enp0s3
```

![Ports 5902 et 6080 en écoute](images/5_3.png)

![Bureau XFCE (gestionnaire de fichiers Thunar) dans le navigateur via noVNC](images/5_4.png)

### Résultat
Les services `vncserver@2` et `novnc` sont **actifs** (`active (running)`) et activés au démarrage. Les ports 5902 et 6080 sont en écoute et le bureau est accessible dans le navigateur à `http://192.168.1.11:6080/vnc.html`.

---

## Conclusion

Ce TP m'a permis de monter un accès à distance complet : un serveur VNC (TigerVNC) avec le bureau XFCE, un client lourd (RealVNC Viewer) et un accès par navigateur (noVNC). J'ai aussi résolu plusieurs problèmes concrets : affichage `:1` occupé par la session Wayland, fichier `xstartup` non exécutable, session XFCE qui se fermait trop tôt.

Sur la sécurité, VNC seul n'est pas chiffré, comme l'avertit RealVNC. Le tunnel SSH règle ce point : le port VNC n'est plus exposé sur le réseau et le trafic est chiffré. Il en va de même pour noVNC, qui tourne ici sans HTTPS : en pratique, il vaut mieux l'utiliser à travers un tunnel SSH, ou ajouter un certificat TLS.
