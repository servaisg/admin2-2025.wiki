# TP2 : Suite de la découverte de Docker

Noms des auteurs :  Aurélien Lannoye, Fabian Mone Canadell et Gaspard Servais
Date de réalisation : 04/04/2025

## 1. Les volumes Docker

Documentez les commandes importantes de cette section. 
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
Quelles sont les différences entre les deux types de volumes utilisés ici ?  Dans quel cas utiliser l'un plutôt que l'autre? 
Bind Mount = idéal pour dev & debug rapide
Docker Volume = recommandé en production ou multi-containers
## 2. Les réseaux Docker

Documentez les commandes importantes de cette section. 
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

1.  Quelles sont les interfaces réseau et adresses IP de chaque container? Vous pouvez trouvez cette information soit depuis l'hôte avec un ```docker inspect```(cfr TP1), soit depuis le container lui-même.  Note dans ce dernier cas : Si la commande ```ip addr```n'est pas disponible, installez le package ```iproute2```. 
Depuis l’hôte :
```
docker inspect <nom_du_container>
```
Ou depuis le container :

```
docker exec -it <nom_du_container> bash
ip addr
```
2. Les containers peuvent-ils se joindre via ```ping``` ? 
 Oui, les containers peuvent se ping s’ils sont sur le même réseau ```bridge```.
```
ping <ip_du_container>
```
Mais pas via leur nom, car ```bridge``` ne fournit pas de DNS interne.
3. Les containers ont-ils accès à Internet ? 
Oui, par défaut, tous les containers ont accès à Internet via NAT (réseau bridge avec masquerading).
4. Est-ce une bonne idée d'utiliser ce réseau par défaut?  Quels en sont les avantages et les inconvénients ?  
Le réseau ```bridge``` est pratique pour les ***tests simples***, mais pour des projets structurés, il vaut mieux créer des réseaux personnalisés.

### 2.2. Réseaux définis par l'utilisateur 

1. Le nouveau container ajouté sur le réseau ```my-net``` peut-il contacter les deux précédents (liés au réseau bridge par défaut)?  A-t-il accès à Internet?
2. Quels sont les différences entre ce nouveau réseau et le bridge par défaut?  Quels en sont les avantages et inconvénients ? 

## 3. Docker-compose

1. Qu'avez-vous observé lors de cette première expérience avec Docker Compose ?  Faites un court bilan sur base de screenshots. 
2. Documentez les commandes importantes. 

## 4. Exercices récapitulatifs

### 4.1. Mise en application simple

 Votre infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 

### 4.2. Exemple du cours théorique

1. Dans cette infrastructure, comment les données sont-elles partagées?  Via des Bind Mounts ou des Volumes?  Pourquoi ? 
2. Quels sont les spécificités de chaque container? 
3. Une fois démarrée, l'infrastructure est-elle conforme à ce qui était attendu?  Comment avez-vous pu la valider?  Donnez les commandes utilisées et illustrez le résultat par des screenshots. 


### 4.3. Exemple du tutoriel Docker

1. Quelles sont vos observations suite à la réalisation de ce tutoriel ? 
2. Sur quelle base les containers sont-ils lancés ? 
3. Qu'avez-vous appris de nouveau ? 
