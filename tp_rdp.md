# Compte rendu de TP : Configuration et utilisation de Remote Desktop Protocol (RDP)

**DGI-ESP 2026-2027 • L3 GLSI • Services Réseaux Avancés**
**Enseignant :** Dr. GUEYE
**Étudiante :** Ndeye Nogaye SY


---

## Objectif

Configurer et utiliser RDP pour accéder à un ordinateur Windows à distance de manière sécurisée, depuis un client Windows et depuis un client Linux.

## Matériel utilisé

- **Serveur RDP :** PC Windows 10 Pro (nom : `DESKTOP-EUVOCP5`, IP : `192.168.1.183`)
- **Client Windows :** second PC Windows (IP : `192.168.1.166`)
- **Client Linux :** Ubuntu sous WSL, avec le client FreeRDP
- Les deux PC sont sur le même réseau Wi-Fi

---

## Partie 1 : Activer le Bureau à distance sur le serveur

### Ce que j'ai fait
J'ai vérifié l'édition de Windows, activé le Bureau à distance, autorisé l'utilisateur et vérifié les règles du pare-feu.

### Comment
1. **Paramètres > Système > À propos de** : l'édition est Windows 10 Pro, qui supporte RDP en serveur.
2. **Paramètres > Système > Bureau à distance** : j'ai activé l'option et noté le nom du PC et l'adresse IP (commande `ipconfig`).
3. Dans « Sélectionner les utilisateurs pouvant utiliser le Bureau à distance », j'ai vérifié que le compte `HP` avait accès.
4. Pare-feu : j'ai activé les règles « Bureau à distance » (PowerShell en administrateur) :

```powershell
Enable-NetFirewallRule -DisplayGroup "Bureau à distance"
```

![Capture 1 : édition de Windows (À propos de)](images/capture01-edition-windows.png)

![Capture 2 : Bureau à distance activé + nom du PC](images/capture02-bureau-distance-active.png)

![Capture 3 : utilisateurs autorisés](images/capture03-utilisateurs-autorises.png)

![Capture 4 : règles Bureau à distance dans le pare-feu](images/capture04-pare-feu.png)

### Résultat
Le serveur est configuré. Le port 3389 répond en local (`Test-NetConnection localhost -Port 3389` : `TcpTestSucceeded = True`).

---

## Problème rencontré et solution

### Ce que j'ai fait
Depuis le client, le test du port 3389 échouait (`TcpTestSucceeded = False`) alors que le ping fonctionnait.

### Comment
1. J'ai testé le port sur le serveur lui-même : il échouait aussi, donc le problème venait du serveur et non du réseau.
2. J'ai ouvert PowerShell en **administrateur** et autorisé les connexions dans le registre (`fDenyTSConnections = 0`).
3. Avec la commande `qwinsta`, j'ai constaté que l'écouteur `rdp-tcp` était absent.
4. J'ai **redémarré** le PC : l'écouteur `rdp-tcp` est apparu à l'état « Écouter ».

![Capture 5 : résultat de qwinsta avec la ligne rdp-tcp](images/capture05-qwinsta.png)

![Capture 6 : Test-NetConnection localhost -Port 3389 = True](images/capture06-test-port-local.png)

### Résultat
Le port 3389 est ouvert et le serveur accepte les connexions RDP.

---

## Partie 2 : Connexion depuis un client Windows

### Ce que j'ai fait
Je me suis connectée au serveur depuis le second PC Windows avec l'outil Connexion Bureau à distance.

### Comment
1. Test du port depuis le client : `Test-NetConnection 192.168.1.183 -Port 3389`.
2. `Win + R`, puis `mstsc` ; saisie de l'adresse IP du serveur dans le champ *Ordinateur*.
3. Identifiants du compte du serveur (`DESKTOP-EUVOCP5\HP`) et acceptation de l'avertissement de certificat.
4. Exploration des options : *Affichage*, *Ressources locales*, *Expérience*.

![Capture 7 : test du port depuis le client = True](images/capture07-test-port-client.png)

![Capture 8 : fenêtre mstsc remplie](images/capture08-mstsc.png)

![Capture 9 : bureau distant affiché](images/capture09-bureau-distant.png)

![Capture 10 : onglet Ressources locales](images/capture10-ressources-locales.png)

### Résultat
La connexion est établie et je contrôle le bureau du serveur comme si j'y étais physiquement présente.

---

## Partie 3 : Connexion depuis un client Linux (WSL)

### Ce que j'ai fait
Je me suis connectée au serveur depuis Ubuntu sous WSL avec le client FreeRDP.

### Comment
1. Installation du client :

```bash
sudo apt update
sudo apt install freerdp2-x11
```

2. Connexion au serveur (l'option `/cert:ignore` accepte le certificat auto-signé) :

```bash
xfreerdp /v:192.168.1.183 /u:HP /p:'********' /cert:ignore
```

![Capture 11 : installation du client RDP](images/capture11-installation-freerdp.png)

![Capture 12 : commande xfreerdp lancée](images/capture12-commande-xfreerdp.png)

![Capture 13 : bureau distant affiché depuis WSL](images/capture13-bureau-wsl.png)

### Résultat
La connexion depuis le client Linux (WSL) s'établit correctement, sans message d'erreur. La fenêtre du bureau distant du serveur s'ouvre et je peux le contrôler depuis Ubuntu, comme depuis le client Windows.

---


## Conclusion

Ce TP m'a permis d'activer et de configurer RDP sur Windows, de comprendre le rôle du port TCP 3389 et du pare-feu, puis de me connecter à distance depuis un client Windows et un client Linux. J'ai aussi appris à diagnostiquer un problème de connexion étape par étape (ping, test de port, écouteur RDP). Pour la sécurité, il faut protéger les comptes par un mot de passe, limiter les utilisateurs autorisés et ne pas désactiver le pare-feu.
