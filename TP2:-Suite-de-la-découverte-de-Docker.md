# TP2 : Suite de la découverte de Docker

Noms des auteurs :  Aurélien Lannoye, Fabian Mone Canadell et Gaspard Servais
Date de réalisation : 04/04/2025

## 1. Les volumes Docker

***Documentez les commandes importantes de cette section.***   
***Bind Mount***
```
docker run -p 80:80 --name web-bind --mount type=bind,source="${PWD}\html",target=/usr/share/nginx/html/ custom-nginx
```
***Docker Volume***  
```
docker run -p 80:80 --name web-volume --mount source=mon-volume,target=/usr/share/nginx/html/ custom-nginx
```
Création manuelle d’un volume (optionnel) :  
```
docker volume create mon-volume
```
Inspecter un volume :  
```
docker volume inspect mon-volume
```
***Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre?***   
Bind Mount = idéal pour dev & debug rapide  
Docker Volume = recommandé en production ou multi-containers 
 
![chrome_lKplhskDHw](https://github.com/user-attachments/assets/349af5a7-96bc-40d4-b3e9-02cefb785e36)

## 2. Les réseaux Docker  

***Documentez les commandes importantes de cette section.***   
Lister les réseaux :  
```
docker network ls
```
Créer un réseau personnalisé :  
```
docker network create my-net
```
Inspecter un réseau :  
```
docker network inspect my-net
```
Associer un container à un réseau :  
```
docker run --name web-my-net --net my-net custom-nginx
```

### 2.1. Réseau par défaut

***1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```.***   
Depuis l’hôte :  
```
docker inspect <nom_du_container>
```
Ou depuis le container :  

```
docker exec -it <nom_du_container> bash
ip addr
```
***2. Les containers peuvent-ils se joindre via ```ping``` ?***   
 Oui, les containers peuvent se ping s’ils sont sur le même réseau ```bridge```.  
```
ping <ip_du_container>
```
Mais pas via leur nom, car ```bridge``` ne fournit pas de DNS interne.  
***3. Les containers ont-ils accès à Internet ?***   
Oui, par défaut, tous les containers ont accès à Internet via NAT (réseau bridge avec masquerading).  
***4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?***    
Le réseau ```bridge``` est pratique pour les ***tests simples***, mais pour des projets structurés, il vaut mieux créer des réseaux personnalisés.  

### 2.2. Réseaux définis par l'utilisateur 

***1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?***  
- Non, il ne peut pas contacter les containers sur bridge.  
- Oui, il a accès à Internet.  
***2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ?***   
Les réseaux définis par l’utilisateur permettent une architecture claire, sécurisée et scalable, idéale pour des projets multi-services.  
## 3. Docker-compose

***1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots.***   
Nous avons observé que Docker Compose facilite énormément la gestion d'une infrastructure multi-containers. En une seule commande (`docker-compose up`), tous les services (containers, volumes, réseaux) sont lancés.  

Chaque élément est préfixé automatiquement par le nom du projet (ex : `tp2-web1-1`, `tp2-web2-1`).  

Le partage de volume entre les deux containers fonctionne parfaitement : une modification sur le volume est visible sur les deux sites.  
- Le lancement de l’infra dans le terminal (`docker-compose up`)
- Le résultat sur le navigateur (`localhost:80` et `localhost:81`)
![chrome_ghHqMQqRxP](https://github.com/user-attachments/assets/0b4ba43e-2600-49ac-9068-66d48562ecea)

![chrome_qWmTS7NRPD](https://github.com/user-attachments/assets/5ff0d3d1-2c25-42f7-8d30-0df5d74ed381)

***2. Documentez les commandes importantes.***   
- Lancer l’infrastructure :  
```
docker-compose up
```
Arrêter et supprimer l’infrastructure :  
```
docker-compose down
```
Liste des objets créés :  

```
docker ps         
docker volume ls  
docker network ls
``` 
Inspecter les IPs :  
```
docker inspect <nom_du_container>
```
## 4. Exercices récapitulatifs

### 4.1. Mise en application simple
***Créer une infrastructure composée de 3 containers, 2 volumes, 2 réseaux, et avec différents montages.***  
 ***Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots.***     
Nous avons utilisé `docker-compose up` pour lancer l'infrastructure définie dans un fichier `docker-compose.yml`.  
- Aperçu du fichier `docker-compose.yml`
- `docker volume ls`, `docker network ls`, `docker ps` montrant que tout est bien créé
- Accès aux containers ou au volume partagé si applicable
```
docker-compose up
docker-compose down
docker exec -it containerA bash
```
![image](https://github.com/user-attachments/assets/b933d21f-891a-412b-907e-948141dc792d)

### 4.2. Exemple du cours théorique

***1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ?***     
Les données sont partagées :  
- via un **Bind Mount** pour le container `web` (chemin `./src:/app`)
- via un **Volume Docker** pour le container `db` (`db-data:/var/lib/mysql`)
Le Bind Mount permet de modifier les fichiers source facilement (développement), tandis que le volume permet la persistance des données MySQL.  
***2. Quels sont les spécificités de chaque container?***   
- `web` : expose le port 3000, lié au dossier `src` du projet.
- `db` : utilise l'image `mysql`, stocke les données dans un volume, et utilise une variable d’environnement pour le mot de passe root.   
***3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots.***   
L’infrastructure a été lancée avec :  
```
docker-compose up
```
- Lancement de l’infra

- docker ps avec les deux containers en marche

- docker volume ls avec le volume db-data
![image](https://github.com/user-attachments/assets/79876fbc-51c5-4a9a-b1a5-1f2191493b48)


### 4.3. Exemple du tutoriel Docker

***1. Quelles sont vos observations suite à la réalisation de ce tutoriel ?***   
Ce tutoriel montre comment construire une application Python qui utilise un container Redis comme cache.  

C’est un excellent exemple de séparation des responsabilités : la logique applicative est isolée de la base de données/cache.  
***2. Sur quelle base les containers sont-ils lancés ?***   
Les containers sont lancés à partir d’un fichier `docker-compose.yml`, qui définit :  
- le service `web`
- le service `redis`
***3. Qu'avez-vous appris de nouveau ?***   
- Utiliser `depends_on` dans Docker Compose
- Structurer une app en microservices
- Interconnecter des services simplement via le nom du container
- Isoler les rôles entre services

