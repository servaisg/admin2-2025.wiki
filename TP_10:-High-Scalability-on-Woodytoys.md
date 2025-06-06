# TP10 : High Scalability on Woodytoys

Noms des auteurs :  Gaspard Servais

Date de réalisation : 05/06/2025

# 1. Micro-services

Expliquez comment vous avez divisé votre infrastructure en différents micro-services, en illustrant par un schéma.  

Nous allons ajouter les micro-services MISC, ORDERS et PRODUCTS.

![schema1](https://github.com/user-attachments/assets/87ca901b-02cd-4b4a-991d-7a5436e70614)

- Qu'avez-vous dû adapter dans vos containers pour implémenter ces changements ?

Nous avons modifier le repetoire services.

Nouvelle Structure services :

```
services/
  ├── api-misc/                 # NEW
  ├── api-orders/               # NEW
  ├── api-products/             # NEW
  ├── database/            
  ├── reverse-proxy/ 
  ├── front/
  ├── build_push.sh      
  └── docker-compose.yml       
```

Nous avons pris le même Dockerfile, woody et requirements.txt qui nous avons été fourni dans le TP9 et nous l'avons mit dans chaque nouvelle service.

Chaque service a son propre main.py.

- Pour api_misc nous avons :
    - def get_time
    - def get_heavy

- Pour api_orders nous avons :
    - def create_order
    - def get_order
    - def process_order

- Pour api_products nous avons :
    - def add_product
    - def get_product
    - def get_last_product



Dans notre build_push.sh nous avons remplacez l'image api avec les 3 micro-services :

```
...
docker build -t gaspardservais/woody_api_misc:"$version" api-misc
docker tag gaspardservais/woody_api_misc:"$version" gaspardservais/woody_api_misc:latest

docker build -t gaspardservais/woody_api_orders:"$version" api-orders
docker tag gaspardservais/woody_api_orders:"$version" gaspardservais/woody_api_orders:latest

docker build -t gaspardservais/woody_api_products:"$version" api-products
docker tag gaspardservais/woody_api_products:"$version" gaspardservais/woody_api_products:latest

...

docker push gaspardservais/woody_api_misc:"$version"
docker push gaspardservais/woody_api_misc:latest

docker push gaspardservais/woody_api_orders:"$version"
docker push gaspardservais/woody_api_orders:latest

docker push gaspardservais/woody_api_products:"$version"
docker push gaspardservais/woody_api_products:latest
...

```

Nous avons aussi fait des changement dans notre docker-compose.yml. Nous avons remplacez le service api avec les 3 micro-services :

```
services:
  api-misc:
    image: gaspardservais/woody_api_misc
    restart: always
    links:
      - "db"
    networks:
      - woody_network

  api-orders:
    image: gaspardservais/woody_api_orders
    restart: always
    links:
      - "db"
    networks:
      - woody_network

  api-products:
    image: gaspardservais/woody_api_products
    restart: always
    links:
      - "db"
    networks:
      - woody_network
```


- Qu'avez-vous changé dans votre configuration nginx? 

Les changement qu'on a fait dans le fichier nginx :

```
server {
  listen 8080;

  location  /api/misc {
    proxy_pass http://api_misc:5000/;
  }
  location  /api/orders {
    proxy_pass http://api_orders:5000/;
  }
  location  /api/products {
    proxy_pass http://api_products:5000/;
  }

  location  /api/ {
    return 404 "API endpoint not found";
  }

  location / {
    proxy_pass http://front:80;

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }
}
```


# 2. Communication Asynchrone

Expliquez comment vous avez mis en place votre messagerie RabbitMQ.  Qui émets les messages?  Que contiennent-ils? Qui les reçoit?  N'hésitez pas à illustrer vos explications par un schéma. 

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 


# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 

 Ajouter des restrictions API dans le fichier nginx :

 ```
limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;

server {
  listen 8080;

  location  /api/misc {
    limit_req zone=gateway burst=2 nodelay;
    limit_req_status 429;
    proxy_pass http://api_misc:5000/;
  }
  location  /api/orders {
    limit_req zone=gateway burst=2 nodelay;
    limit_req_status 429;
    proxy_pass http://api_orders:5000/;
  }
  location  /api/products {
    limit_req zone=gateway burst=2 nodelay;
    limit_req_status 429;
    proxy_pass http://api_products:5000/;
  }

  location  /api/ {
    return 404 "API endpoint not found";
  }

  location / {
    proxy_pass http://front:80;

    # This limit has to stay because it's used to simulate a high traffic situation
    limit_rate 300k;
  }
}
 ```
`limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;` Définit une zone nommée gateway de 1 Mo pour le limiteur de requêtes. Chaque adresse IP est limitée à 5 requêtes par seconde.

`limit_req_status 429;` Définit le code de statut HTTP à 429 Too Many Requests pour les requêtes rejetées par le limiteur.

`limit_req zone=gateway burst=2 nodelay;` Applique la règle de limitation de la zone gateway à l'emplacement actuel. Les requêtes en excès seront retardées ou rejetées.

 - Expliquez votre procédure de validation de votre API Gateway.

 spam des API calls avec `for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost:80/api/ping; done` pour obtenir un code d'erreur.

```
dnsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys/services$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost/api/ping; done
200
200
200
200
200
200
200
200
200
200
dnsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys/services$ for i in {1..10}; do   curl -s -o /dev/null -w "%{http_code}\n" -L http://localhost/api/ping; done
200
429
```