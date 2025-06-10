# TP10 : High Scalability on Woodytoys

Noms des auteurs :  Gaspard Servais et Moné Canadell Fabian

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

Nous avons aussi fait des changement dans notre docker-compose.yml. Nous avons remplacez le service api avec les 3 micro-services et changé la dépendance du service reverse_proxy :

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

  reverse:
    image: gaspardservais/woody_rp
    ports:
      - "80:8080"
    depends_on:
      - front
      - api-misc
      - api-orders
      - api-products
    networks:
      - woody_network
```


- Qu'avez-vous changé dans votre configuration nginx? 

Les changement qu'on a fait dans le fichier nginx :

```
server {
  listen 8080;

  location  /api/misc/ {
    proxy_pass http://api-misc:5000/api/misc/;
  }
  location  /api/orders/ {
    proxy_pass http://api-orders:5000/api/orders/;
  }
  location  /api/products/ {
    proxy_pass http://api-products:5000/api/products/;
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

## RabbitMQ
Mise en place de RabbitMQ
Dans ce projet, nous avons mis en œuvre une architecture orientée messages en utilisant RabbitMQ comme système de messagerie asynchrone. Cela permet de découpler le traitement des commandes (orders) de leur émission.

## Qui émet les messages ?
Le microservice api-orders, via un endpoint HTTP /api/orders/do, émet les messages dans RabbitMQ. Lorsqu’un client fait une requête HTTP pour passer une commande, un message JSON est généré et publié dans la file order_tasks.

Contenu du message :
```
{
  "order_id": "uuid généré",
  "product": "nom du produit",
  "timestamp": "date en UTC"
}

```

Un second microservice, le consumer-orders, consomme les messages depuis RabbitMQ. Il effectue le traitement métier associé (vérifications lourdes, validation), puis sauvegarde la commande dans la base de données MySQL avec son statut (Success ou Failure).

Schéma de communication
```
  [ Client HTTP ]
        |
        v
/api/orders/do
        |
        v
[ api-orders ] ---> [ RabbitMQ 🐰 queue: order_tasks ]
                              |
                              v
                      [ consumer-orders ]
                              |
                              v
                      [ Base de données MySQL ]

```

Documentez votre configuration RabbitMQ et indiquez ce que vous avez du changer au niveau du code ou de la configuration des éléments pré-existants de votre infrastructure. 

## Configuration RabbitMQ
La configuration du docker-compose.yml :
```
rabbitmq:
  image: rabbitmq:3-management
  ports:
    - "15672:15672"  # interface admin
    - "5672:5672"    # port de communication AMQP
  environment:
    RABBITMQ_DEFAULT_USER: admin
    RABBITMQ_DEFAULT_PASS: admin

```

### Modifications importantes du code
1. Émission (main.py)
* Création de la connexion AMQP via pika
* Déclaration explicite de la queue order_tasks (persistante)
* Publication du message JSON

2. Consommation (consumer.py)
* Reconnexion automatique à RabbitMQ si le service n’est pas prêt
* Décodage du message JSON
* Traitement via process_order()

3. Infrastructure
* Le nom de la table order a été changé en orders car order est un mot réservé en SQL
* Code refactorisé pour pointer correctement vers orders

### Représentation fonctionnelle
``` 
dnsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys$ curl "http://localhost:5000/api/orders/do?order=pomme"
🕒 Order cd7b8961-cf64-4e9c-afd3-67a84014cd64 has been queued with product: pommednsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys$

dnsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys$ curl "http://localhost:5000/api/orders/?order_id=cd7b8961-cf64-4e9c-afd3-67a84014cd64"
order "cd7b8961-cf64-4e9c-afd3-67a84014cd64": ('Success',) 
```

# 3. API Gateway

 - Documentez comment vous avez protégé votre API contre une utilisation abusive. 

 Ajouter des restrictions API dans le fichier nginx :

 ```
limit_req_zone $binary_remote_addr zone=gateway:1m rate=5r/s;

server {
  listen 8080;

  location  /api/misc/ {
    limit_req zone=gateway burst=2 nodelay;
    limit_req_status 429;
    proxy_pass http://api-misc:5000/api/misc/;
  }
  location  /api/orders/ {
    limit_req zone=gateway burst=2 nodelay;
    limit_req_status 429;
    proxy_pass http://api-orders:5000/api/orders/;
  }
  location  /api/products/ {
    limit_req zone=gateway burst=2 nodelay;
    limit_req_status 429;
    proxy_pass http://api-products:5000/api/products/;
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