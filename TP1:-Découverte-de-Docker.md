
Noms des auteurs :  Aurélien Lannoye, Fabian Mone Canadell et Servais Gaspard  
Date de réalisation : 03/04/2025


## 1. Premier container

### 1.1. Hello World 

Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 
```
docker run hello-world
```
Quand j’ai lancé cette commande, Docker a d’abord vérifié si l’image hello-world existait localement. Comme elle n'était pas encore sur ma machine, Docker est allé la télécharger depuis Docker Hub. Docker a lancé un container qui exécute simplement un message “Hello from Docker!”.

### 1.2.  Observer un container
```
docker container ls -a
```

Retrouvez les informations suivantes sur le container lancé précédemment : 
1. Quel est son identifiant ? 
1eb7bd485fc5
2. Quel est son nom ? 
zealous_kirch
3. Quel est son état ? 
Exited (0) 5 weeks ago
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?
hello-world, Oui elle vient de Docker Hub
5. Quelle commande le container a-t-il exécuté?
"/hello" 
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 
Oui, dans l’onglet “Containers” je vois le nom, l’état, l’image, etc

### 1.3. Les images 
```
docker image ls
```
1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant?
- Nom de l’image (REPOSITORY) : ```hello-world```
- TAG : ```latest```
- IMAGE ID : ```74cc54e27dc4```
- CREATED : ```2 months ago```
- SIZE : ```10.1kB```
C’est l’image que Docker a utilisée pour lancer le container avec ```docker run``` 
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.
Dans le terminal, la commande docker images montre une liste des images avec des colonnes comme ```REPOSITORY```, ```TAG```, ```IMAGE ID```, ```CREATED```, ```SIZE```  
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 
la commande c'est  
```
docker image rm hello-world
```


## 2. Utiliser un container

### 2.1. Interagir avec un container
```
docker run -it ubuntu bash
```
1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? 
- ```-i``` : permet de garder la session ouverte
- ```-t``` : donne une interface type terminal.
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci?
Dans ce cas, la commande principale est ```bash```. 
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
J'ai tapé
```
ps aux
```
Je vois bash avec le PID 1.
4. Avec quel utilisateur êtes-vous loggé? 
Je vois que je suis connecté en ```root```.
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? 
Oui, en testant :
```
ping google.com
```
je recois des réponses tels que
```
Envoi d’une requête 'ping' sur google.com [64.233.166.100] avec 32 octets de données :
Réponse de 64.233.166.100 : octets=32 temps=10 ms TTL=55
Réponse de 64.233.166.100 : octets=32 temps=10 ms TTL=55
Réponse de 64.233.166.100 : octets=32 temps=11 ms TTL=55
```

### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
```
docker inspect zealous_kirch | Select-String "IPAddress"
```

```
"IPAddress": "172.17.0.2",
                    "IPAddress": "172.17.0.2",
```
2.  Votre container a-t'il des **ports** ouverts? 
```
"PortBindings": {},
```
### 2.3. Faire tourner un service dans un container
- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
Je fais donc
```
docker run --name mon-serveur-web nginx
```
Le serveur tourne, mais je ne peux pas y accéder depuis l’extérieur.  
Relancement avec redirection de port :
```
docker run -p 80:80 --name mon-serveur-web nginx
```
![image](https://github.com/user-attachments/assets/c0a4a22b-ed2d-4b03-8b59-02b0f9db5c48)
Différence :

Cette fois, Docker redirige le port 80 du container vers le port 80 de mon PC. Je peux donc ouvrir mon navigateur et aller sur http://localhost

## 3. Construire des images

### 3.1. Figer un container 
Pour cette partie, on voulait personnaliser notre serveur web (nginx) en modifiant par exemple la page d’accueil.
1. J’ai lancé un container nginx et je suis entré dedans avec la commande :
```
docker exec -it mon-serveur-web /bin/bash
```
2. Ensuite, j’ai mis à jour le container et installé quelques outils :
```
apt update
apt install nano net-tools
```
3. J’ai ensuite modifié la page HTML dans ce dossier : /usr/share/nginx/html/index.html  
J’ai utilisé nano pour l’éditer. J’ai mis un message personnalisé pour voir la différence.

4. Une fois que la page était comme je voulais, j’ai quitté le container et j’ai créé une image à partir de celui-ci :
```
docker container commit mon-serveur-web mon-nginx-perso
```
5. J’ai vérifié que l’image avait bien été créée avec :
```
docker image ls
```
6. Ensuite, j’ai arrêté le container d’origine (docker stop mon-serveur-web) et j’ai lancé un nouveau container à partir de mon image personnalisée :
```
docker run -d -p 80:80 --name mon-nginx-final mon-nginx-perso
```
Et ça a marché, j’ai bien vu ma page modifiée dans le navigateur !
### 3.2. Créer une image sur base d'un Dockerfile
Cette fois, j’ai voulu faire la même chose, mais en mode plus propre, avec un Dockerfile. Voici comment j’ai fait :

1. J’ai créé un dossier et mis dedans deux fichiers :

- Dockerfile

- index.html

2. Mon Dockerfile ressemblait à ça :

```
FROM nginx:latest
RUN apt update
RUN apt install -y nano net-tools
COPY index.html /usr/share/nginx/html/
```
3. Ensuite, dans le dossier, j’ai construit l’image avec :

```
docker build -t mon-nginx-dockerfile .
```
4. Une fois l’image créée, je l’ai lancée avec :

```
docker run -d -p 80:80 --name test-nginx-df mon-nginx-dockerfile
```
Et ça a fonctionné : en allant sur mon navigateur, j’ai vu ma page personnalisée.



## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache
Pour cet exercice, nous avons utilisé l'image officielle Apache (httpd) disponible sur Docker Hub.
L’objectif était de créer deux virtual hosts sur un même container, accessibles via :
- http://localhost

![image](https://github.com/user-attachments/assets/ec1f479b-04c1-4191-b860-81c8fd3e2eed)


- http://localhost:8080
![image](https://github.com/user-attachments/assets/3ead4cf6-1fa3-48c5-ba71-f5e6fcfabcdd)


1. Création d’un dossier avec deux sous-dossiers site1 et site2, contenant chacun un fichier index.html personnalisé.  

2. Création d’un Dockerfile avec les instructions suivantes :  
```
FROM httpd

COPY ./my-httpd.conf /usr/local/apache2/conf/httpd.conf
COPY ./site1/index.html /usr/local/apache2/htdocs/site1/
COPY ./site2/index.html /usr/local/apache2/htdocs/site2/

CMD ["httpd-foreground"]
```
3. Modification du fichier de configuration Apache pour ajouter les deux virtual hosts.

4. Lancement de deux containers l’un après l’autre (un pour chaque site) afin de capturer les écrans.
### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
Nous avons redirigé les ports 53 en UDP et TCP vers le container :
- p 53:53/udp

- p 53:53/tcp
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture.
Nous avons utilisé l’outil nslookup :
```
nslookup google.com 127.0.0.1
```
![powershell_Ehu3DlFZZC](https://github.com/user-attachments/assets/d16b07d7-9b9f-483d-8357-926aa1e4e99d)

Puis lancé Wireshark avec un filtre DNS :
```
dns
```
![Wireshark_nAnCRRhbA5](https://github.com/user-attachments/assets/1e5c49e8-9773-4994-8371-cae296da4eb9)

Nous avons observé une requête DNS envoyée à 8.8.8.8, prouvant que le container agit bien en tant que forwarder. 

### 4.3. Container avec script Python
Nous avons créé une image Docker à partir de python:3.10-slim qui exécute un petit script affichant l’heure actuelle.

- script.py
```
from datetime import datetime
now = datetime.now()
print(f"Nous sommes le {now.date()} à {now.time()}")
```
- Dockerfile
```
FROM python:3.10-slim

COPY script.py /script.py

CMD ["python", "/script.py"]
```
![image](https://github.com/user-attachments/assets/4b6bc59b-aa05-4c85-90cb-404400199cd8)
