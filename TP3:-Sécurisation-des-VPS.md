# TP3 : Sécurisation des VPS

Noms des auteurs :  Aurélien Lannoye, Fabian Mone Canadell et Gaspard Servais
Date de réalisation : 03/04/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH
***Commande utilisée :***
```
sudo apt update && sudo apt upgrade -y
```
***Validation :***
```
apt list --upgradable
```
Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [x] Mettre à jour le système d'exploitation
- [x] Modifier le port d'écoute SSH par défaut.  
- [x] Créer un utilisateur avec des droits restreints
- [x] Désactiver l'accès SSH de l'utilisateur ```root```
- [x] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
- [x] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé
### Modifier le port d’écoute SSH par défaut
Indiquez si cette étape est mise en place, et documentez vos commandes. 
***Fichier modifié :***

```
sudo nano /etc/ssh/sshd_config
```
***J’ai remplacé :***

```
#Port 22
```
***par un autre port***, par exemple :

```
Port 2222
```
***Commande pour redémarrer le service :***

```
sudo systemctl restart ssh
```
***Validation :***
J’ai testé la connexion SSH en ajoutant -p 2222, et ça fonctionne bien :
```
ssh aurelien@54.36.183.245 -p 2222 
```
### Créer un utilisateur avec des droits restreints
***Commandes utilisées :***
```
sudo adduser aurelien
sudo usermod -aG sudo aurelien
sudo usermod -aG docker aurelien
```
Je me suis connecté avec ce nouvel utilisateur
### Désactiver l’accès SSH de l’utilisateur root
***Dans*** ```/etc/ssh/sshd_config``` :

```
PermitRootLogin no
```
***Redémarrage :***

```
sudo systemctl restart ssh
```
***Validation :***
J’ai tenté une connexion SSH avec root et c’est bien refusé.
### Configurer le pare-feu
J’ai utilisé UFW

***Commandes :***

```
sudo apt install ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 2222/tcp  # port SSH
sudo ufw allow 53        # DNS (TCP et UDP)
sudo ufw enable
```
***Validation :***

```
sudo ufw status verbose
```
Je vois bien les règles appliquées.
### Installer Fail2ban
***Commandes :***

```sudo apt install fail2ban```
J’ai modifié le fichier /etc/fail2ban/jail.local pour protéger le port SSH :

```
[sshd]
enabled = true
port = 2222
```
***Validation :***
```
sudo systemctl restart fail2ban
sudo fail2ban-client status sshd
```

→ Je vois que la surveillance fonctionne et aucune attaque pour le moment.
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé.
J’ai déployé un petit site web statique dans un container Docker avec NGINX :
```
docker run -d -p 80:80 --name siteweb -v /home/monuser/site:/usr/share/nginx/html nginx
``` 