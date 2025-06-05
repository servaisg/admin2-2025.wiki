# TP9 :  High Throughput on Woodytoys

Noms des auteurs :  Gaspard Servais

Date de réalisation : 05/06/2025


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- Expliquez sur votre Wiki pourquoi l'utilisation de la directive `build` ne convient pas dans le contexte Docker Swarm. 

Comme build est un fichier local sur un seul VPS et Docker swarm est un ensemble de plusieur Serveur qui ont pas tous le fichier build en local, c'est pas possible de créer le même image sur chaque node du swarm.

- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

![schema-1](https://github.com/user-attachments/assets/e344baa4-d619-4060-af69-e0caea079c08)

Sur ce schéma on peut voir que le client va acceder le site via nginx. Nginx va interagir avec les fichier statique(html, ..) et aussi avec le API dans ce cas flask. L'API va interagir avec la DB pour recevoir les données que le client demande.

## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 

Nous utilisons le fichier build_push.sh pour faire un push des images dans notre dockerhub. Ensuite nous allons modifier le docker-compose pour qu'on utilise des images du dockerhub et connecter sur un réseau.

```
services:
  db:
    image: gaspardservais/woody_database
    cap_add:
      - SYS_NICE
    restart: always
    environment:
      - MYSQL_DATABASE=woody
      - MYSQL_ROOT_PASSWORD=pass
    ports:
      - '3306:3306'
    networks:
      - woody_network

  api:
    image: gaspardservais/woody_api
    restart: always
    links:
      - "db"
    networks:
      - woody_network

  front:
    image: gaspardservais/woody_front
    networks:
      - woody_network

  reverse:
    image: gaspardservais/woody_rp
    ports:
      - "80:8080"
    depends_on:
      - front
      - api
    networks:
      - woody_network

networks:
  woody_network:
    driver: overlay
```

Pour lancer le docker-compose nous allons utiliser ```docker stack deploy -c docker-compose.yml woodytoys```

On peut voir les services avec `docker service ls`

```
dnsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys/services$ docker service ls
ID             NAME                MODE         REPLICAS   IMAGE                                  PORTS
wp1lamjrvy3b   woodytoys_api       replicated   1/1        gaspardservais/woody_api:latest
hzbqxwrdqfq1   woodytoys_db        replicated   1/1        gaspardservais/woody_database:latest   *:3306->3306/tcp
sajm0crvs7ce   woodytoys_front     replicated   1/1        gaspardservais/woody_front:latest
lo8pfw08q7wd   woodytoys_reverse   replicated   1/1        gaspardservais/woody_rp:latest         *:80->8080/tcp
```

- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées, ça prends longtemps comme on doit télécharger une image.

La commande `time wget -r swarm.l1-8.ephec-ti.be` nous permets de voir la durée du chargement.

```
Downloaded: 2 files, 4.8M in 16s (308 KB/s)

real    0m16.091s
user    0m0.017s
sys     0m0.095s
```

- Documentez votre campagne de mesure

Quand on change les replicas de 1 à 3 ça ne change pas grande chose avec la durée du charge.

```
Total wall clock time: 16s
Downloaded: 2 files, 4.8M in 16s (305 KB/s)

real    0m16.294s
user    0m0.020s
sys     0m0.076s
```

#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 

Dans ce cas l'augmentation n'a pas aidé d'augmenter la performance. Dans notre cas simplement augmenter les replicas va aider pour la charge si il y a plusieur client qui veulent acceder à une ressource en même temps comme le API est limité par une seule requête en même temps. L'augmentation des replicas aussi donne la robusté du service.

>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))

- Les healtchecks permettent à Docker Swarm de détecter automatiquement les conteneurs mauvais et de les recréer afin de garantir que le trafic ne soit jamais dirigé vers des API défectueuses.

- Les placement constraint aide a ajouter une condition ou le node doit se placer. Cette options nous permets de choisir la node que est par example plus rapide.

# 2. Mise en place d'une cache

- Documentez la mise en place du service Redis

Nous allons d'abord ajouter le service redis dans le docker-compose :

```
redis:
    image: redis:latest
    networks:
      - woody_net
```

et puis modifier les fonctions `get_heavy` et `get_last_product` dans `woodytoys/services/api/main.py`

```
@app.route('/api/misc/heavy', methods=['GET'])
def get_heavy():
    # TODO TP9: cache ?
    name = request.args.get('name')

    cache_key = f'heavy_computation:{name}'
    cache_result = redis_db.get(cache_key)
    if cache_result:
        return f'{datetime.now()}: {cache_result}'

    r = woody.make_some_heavy_computation(name)
    # on rajoute la date pour pas que le resultat ne soit mis en cache par le browser
    redis_db.setex(cache_key, 300, str(r))
    return f'{datetime.now()}: {r}'
```

```
@app.route('/api/products/last', methods=['GET'])
def get_last_product():

    cache_key = 'last_product_cache'
    cache_duration_seconds = 300

    # TODO TP9: put in cache ? cache duration ?

    cached_product = redis_db.get(cache_key)

    if cached_product:
        return f'cache: {datetime.now()} - {cached_product}'

    last_product = woody.get_last_product()  # note: it's a very slow db query

    redis_db.setex(cache_key, cache_duration_seconds, str(last_product))

    return f'db: {datetime.now()} - {last_product}'
```

- Documentez les mesures de performances obtenues après cette modification. 

Après cette modification on a une acceleration de performance du requête APi.

Première requête `get_heavy`:

```
time curl "http://localhost/api/misc/heavy?name=test1"
2025-06-05 22:13:55.854926: Woody -test1- Woody
real    0m5.085s
user    0m0.020s
sys     0m0.012s
```

Deuxième requête `get_heavy`:

```
time curl "http://localhost/api/misc/heavy?name=test1"
2025-06-05 22:17:13.233484: b'Woody -test1- Woody'
real    0m0.056s
user    0m0.010s
sys     0m0.006s
```

Et pour `get_last_product` :

```
dnsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys/services$ time curl "http://localhost/api/products/last"
db: 2025-06-05 22:23:17.377956 - 3 products (last=test_product)
real    0m16.188s
user    0m0.014s
sys     0m0.005s
dnsadmin@vps-1b3ffdfe:~/tp9-ht/woodytoys/services$ time curl "http://localhost/api/products/last"
cache: 2025-06-05 22:23:23.340407 - b'3 products (last=test_product)'
real    0m0.093s
user    0m0.008s
sys     0m0.024s
```
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

Oui, il y une améloiration de ~100 fois pour `get_heavy` et ~200 fois pour `get_last_product`.

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web

Nous l'avons pas comme ma carte bancaire n'est pas accepté et je dois payer pour le faire avec paypal.

![Don'twanttopay](https://github.com/user-attachments/assets/a92c86b1-d30b-442e-8248-3a59b819d16b)

- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  



Malheuresement on ne peut pas faire ceci, comme je dois payer pour ce service.

Ici un extrait du cours théorique :

• Content Delivery Network : Ensemble de proxy caches appartenant à un fournisseur, disséminés géographiquement, dont les données peuvent être synchronisées depuis un serveur principal

• Permettent aux clients de récupérer les données auprès de serveurs caches qui leur sont proches => meilleures performances

# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)

Une solution pour améliorer la performance du DB est de aussi ajouter un redis pour la DB. L'advantage que c'est beaucoup plus rapide de lire les données, mais l'inconvenient est qu'on a besoin de RAM et ça coûte.