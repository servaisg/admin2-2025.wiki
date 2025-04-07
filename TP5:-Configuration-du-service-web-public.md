# TP5 : Configuration du service web public
Noms des auteurs :  Aurélien Lannoye et Fabian Mone Canadell   
Date de réalisation : 03/04/2025

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 
- Nous avons utilisé notre VPS principal (même que celui utilisé pour le DNS dans les TP précédents) pour héberger notre service web.

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 
- On a créé un dossier /tp5-web dans notre dépôt pour stocker tous les fichiers de config liés au service web.
```
tp5-web/
├── docker-compose.yml  
├── php.Dockerfile  
├── html/  
│   ├── blog/  
│   │   └── index.html  
│   ├── dyn/  
│   │   ├── ajout.php  
│   │   ├── article.php  
│   │   ├── articles.php  
│   │   ├── index.php  
│   │   └── products.php  
│   └── www/  
│       └── index.html  
├── nginx/  
│   ├── Dockerfile  
│   └── nginx.conf  
```
- html/www/ contient la page statique de notre premier site.
- html/blog/ contient une page statique séparée pour le VirtualHost blog.
- html/dyn/ contient les pages PHP dynamiques de notre projet (ajout.php, article.php, etc.).
- nginx/ contient notre Dockerfile nginx et le fichier de configuration nginx.conf.
- php.Dockerfile permet de créer notre image PHP-FPM.
- docker-compose.yml orchestre tout le projet.
# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
On a utilisé nginx comme serveur web, avec un VirtualHost qui pointe vers notre site statique situé dans ```html/www/```.
```
events {}

http {
    server {
        listen 80;
        server_name www.l1-8.ephec-ti.be;

        root /var/www/html/dyn;
        index index.php index.html;

        location / {
            try_files $uri $uri/ =404;
        }

        location ~ \.php$ {
            fastcgi_pass php-fpm:9000;
            fastcgi_index index.php;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }

    server {
        listen 80;
        server_name blog.l1-8.ephec-ti.be;

        root /var/www/html/blog;
        index index.html;
    }
}
```

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   
On a mis en place un ***second VirtualHost*** pour le blog, accessible à l’adresse : [blog.l1-8.ephec-ti.be](http://blog.l1-8.ephec-ti.be/)

Le répertoire ```html/blog/``` contient un index.html avec un message d'accueil pour tester que le virtual host fonctionne bien
![image](https://github.com/user-attachments/assets/2f4be86f-5c92-45f7-9ca7-e03de9e3e9e0)
![image](https://github.com/user-attachments/assets/05c8df89-1d9b-487b-8e10-0fda2be993f3)

# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.
Pour transformer notre site statique en un ***site dynamique***, on a utilisé les technologies suivantes :

- PHP-FPM pour exécuter les scripts PHP

- MariaDB comme base de données

- nginx comme serveur web  
***Scripts PHP***
- index.php : page d’accueil

- articles.php : affiche tous les articles du blog (données de la DB)

- article.php : affiche un article précis selon un id

- ajout.php : formulaire pour insérer un nouvel article

L’idée, c’est que nginx relaie les requêtes ```.php``` à PHP-FPM, qui va ensuite interroger MariaDB pour récupérer et afficher dynamiquement les articles.  
- Rédigez une procédure de validation et les scenario qu'elle comporte. 
Voici la procédure qu'on a suivie pour valider le bon fonctionnement de notre site web dynamique :

1. Accès au site principal

- Vérifier que le site s'affiche correctement via l'URL http://www.l1-8.ephec-ti.be/

- Résultat attendu : la page d’accueil index.php s’affiche sans erreur.
![image](https://github.com/user-attachments/assets/3ff83a2a-5871-4765-bc93-5d7f3d706fe6)

2. Ajout d’un article

- Aller sur la page http://www.l1-8.ephec-ti.be/ajout.php

- Remplir le formulaire avec un titre et un contenu
![image](https://github.com/user-attachments/assets/168bb638-87c6-4df2-b23e-47c718d9659b)

3. Accès à un article spécifique

- Aller sur http://www.l1-8.ephec-ti.be/article.php?id=1

- Résultat attendu : l’article avec l’ID 1 est affiché (titre + contenu).

- Cliquer sur le bouton "Ajouter"
![image](https://github.com/user-attachments/assets/f200697d-b450-4316-8bd7-b348e7d93bf4)

- Revenir sur articles.php pour vérifier que l’article a bien été inséré dans la DB. 
4. Vérifier que tous les services sont bien lancés avec :

```
docker ps
```
![image](https://github.com/user-attachments/assets/e4301a29-7f3c-4b52-94fa-8bfedcb58b99)

- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu.

- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente. 
On a tout regroupé dans un seul fichier ```docker-compose.yml``` pour lancer nos 3 services ensemble :
```
version: "3.8"

services:
  mariadb:
    image: mariadb:10.6
    container_name: mariadb
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: tp5db
      MYSQL_USER: tp5user
      MYSQL_PASSWORD: tp5password
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - db_net

  php-fpm:
    build:
      context: .
      dockerfile: php.Dockerfile
    container_name: php-fpm
    volumes:
      - ./html:/var/www/html
    networks:
      - dmz
      - db_net

  nginx-dyn:
    image: nginx:latest
    container_name: nginx-dyn
    ports:
      - "80:80"
    volumes:
      - ./html:/var/www/html
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - php-fpm
      - mariadb
    networks:
      - dmz

volumes:
  db_data:

networks:
  dmz:
  db_net:
```
On utilise depends_on pour s'assurer que php démarre avant nginx.  
Une fois lancée avec docker-compose up -d, toute l'infra fonctionne directement sans devoir connaître les IPs.  
Grâce à la résolution de nom interne Docker, on utilise simplement php:9000 dans nginx pour accéder au conteneur PHP.




