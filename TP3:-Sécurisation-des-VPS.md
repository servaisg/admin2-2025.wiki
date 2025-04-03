# TP3 : Sécurisation des VPS

Noms des auteurs :  Aurélien Lannoye, Fabian Mone Canadell et Gaspard Servais
Date de réalisation : 03/04/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH
*** Commande utilisée : ***
```
sudo apt update && sudo apt upgrade -y
```
*** Validation : ***
```
apt list --upgradable
```
Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation
- [ ] Modifier le port d'écoute SSH par défaut.  
- [ ] Créer un utilisateur avec des droits restreints
- [ ] Désactiver l'accès SSH de l'utilisateur ```root```
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes. 
Fichier modifié :

```
sudo nano /etc/ssh/sshd_config
```
J’ai remplacé :

```
#Port 22
```
par un autre port, par exemple :

```
Port 2222
```
Commande pour redémarrer le service :

```
sudo systemctl restart ssh
```
Validation :
J’ai testé la connexion SSH en ajoutant -p 2222, et ça fonctionne bien :

bash
Copier
Modifier
ssh user@vps_ip -p 2222 
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 