# TP6 : Sécurisation du service web public

Noms des auteurs :  Gaspard Servais

Date de réalisation : 29.03.2025# TP6 : Sécurisation du service web public

Noms des auteurs :  Gaspard Servais

Date de réalisation : 29.03.2025

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur.  

### Mise à jour des logiciels et dépendances :
```sudo apt update && sudo apt upgrade -y```

### Suppression des services inutiles :
```sudo apt purge nom_du_paquet```

### Vérification des ports ouverts :
Ici nous pouvons voir les ports qui sont ouverts.

```sudo netstat -tuln```

**Output :**
```
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 0.0.0.0:53              0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:2222            0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN
tcp6       0      0 :::53                   :::*                    LISTEN
tcp6       0      0 :::80                   :::*                    LISTEN
tcp6       0      0 :::2222                 :::*                    LISTEN
tcp6       0      0 :::2377                 :::*                    LISTEN
tcp6       0      0 :::443                  :::*                    LISTEN
tcp6       0      0 :::7946                 :::*                    LISTEN
udp        0      0 0.0.0.0:4789            0.0.0.0:*
udp        0      0 0.0.0.0:53              0.0.0.0:*
udp        0      0 54.36.183.245:68        0.0.0.0:*
udp6       0      0 :::7946                 :::*
udp6       0      0 :::53                   :::*
```
### mettre en place des outils de protection tels que des firewalls ou Fail2Ban

#### Firewall (ufw) :
Avec cette commande nous pouvons voir quelle ports sont permis par le firewall.

```sudo ufw status```

**Output :**

```
dnsadmin@vps-1b3ffdfe:~/tp6-secu$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
2222/tcp                   ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
53                         ALLOW       Anywhere
53/udp                     ALLOW       Anywhere
53/tcp                     ALLOW       Anywhere
2377/tcp                   ALLOW       Anywhere                   # Docker Swarm Manager Join
7946/tcp                   ALLOW       Anywhere                   # Docker Swarm Node Communication (TCP)
7946/udp                   ALLOW       Anywhere                   # Docker Swarm Node Communication (UDP)
4789/udp                   ALLOW       Anywhere                   # Docker Swarm Overlay Network
2222/tcp (v6)              ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
443/tcp (v6)               ALLOW       Anywhere (v6)
53 (v6)                    ALLOW       Anywhere (v6)
53/udp (v6)                ALLOW       Anywhere (v6)
53/tcp (v6)                ALLOW       Anywhere (v6)
2377/tcp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Manager Join
7946/tcp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Node Communication (TCP)
7946/udp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Node Communication (UDP)
4789/udp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Overlay Network
```

#### Outils de protection fail2ban:
```sudo systemctl status fail2ban```

**Output :**

```
fail2ban.service - Fail2Ban Service
     Loaded: loaded (/lib/systemd/system/fail2ban.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-05-22 20:04:40 UTC; 2min 53s ago
       Docs: man:fail2ban(1)
   Main PID: 1500768 (fail2ban-server)
      Tasks: 5 (limit: 2291)
     Memory: 40.4M
        CPU: 457ms
     CGroup: /system.slice/fail2ban.service
             └─1500768 /usr/bin/python3 /usr/bin/fail2ban-server -xf start
```
### Connection SSH 

Nous utilisons un port non-standard pour réduire drastiquement les tentatives d'attaque automatisées qui ciblent uniquement le port par défaut.

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

### Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.

schéma d'isolation de la base de données et structure des conteneurs

![image](https://github.com/user-attachments/assets/8d83145a-9599-4e8b-a9ec-19986ea55dae)

Source : https://epheclln.github.io/admin-II/tps/TP6.html - 3.1. Isolation de la base de données

Pour l'isolation réseau, les modifications suivantes ont été apportées dans notre docker-compose :

```nano ~/tp6-secu/docker-compose.yml```

```
service mariadb: 
    networks: 
        - db_net
service php-fpm: 
    networks:
        - dmz
        - db_net
service nginx-dyn:
    networks:
        - dmz
```
 
Réseau tp6-secu_db_net :

```docker network inspect tp6-secu_db_net```

```
...
        "Containers": {
            "c90979332a282b913e9b1ee0242aab470c249691b4e84a2d71e595a61853814e": {
                "Name": "php-fpm",
                "EndpointID": "360f207a33d40f65b794d42f87f9b80eaec1d91698ab1336d45aa88a7c6e6374",
                "MacAddress": "fe:e1:83:5c:d9:36",
                "IPv4Address": "172.21.0.3/16",
                "IPv6Address": ""
            },
            "ff25d950d89c9f7b631c856abf90a8e3e5f99f30596f4d0aae45e9a72e17a403": {
                "Name": "mariadb",
                "EndpointID": "c5f82ad89d664d21cfded91e257a352049ed958838affaf080da783ec37851b4",
                "MacAddress": "2a:13:d9:6a:a4:c6",
                "IPv4Address": "172.21.0.2/16",
                "IPv6Address": ""
            }
        },
...
```

Réseau tp6-secu_dmz :

```docker network inspect tp6-secu_dmz```

```
...
        "Containers": {
            "478ae38659a5f9372d20cb30826864ab25a69953eb0d878fc731978d50df37c8": {
                "Name": "nginx-dyn",
                "EndpointID": "0e0cc1733608cf453757d47a7106e55840421d4064bb4c4a52a163c73dfabb7f",
                "MacAddress": "0e:2c:71:a2:ac:d9",
                "IPv4Address": "172.22.0.3/16",
                "IPv6Address": ""
            },
            "c90979332a282b913e9b1ee0242aab470c249691b4e84a2d71e595a61853814e": {
                "Name": "php-fpm",
                "EndpointID": "3746e4da37fe5a0445f0affcec5002328c7a467d961de652b3477919abd7e46e",
                "MacAddress": "46:01:6a:79:ab:fa",
                "IPv4Address": "172.22.0.2/16",
                "IPv6Address": ""
            }
        },
...
```

### Etablissez une procédure de validation de l'isolation de la base de données. 

Nous allons nous connecter sur le container php-fpm et envoyer un ping vers mariadb et nginx-dyn. Les deux pings devraient être réussis.

```
aurelien@vps-1b3ffdfe:~$ docker exec -it php-fpm sh
# ping mariadb
PING mariadb (172.21.0.2) 56(84) bytes of data.
64 bytes from mariadb.tp6-secu_db_net (172.21.0.2): icmp_seq=1 ttl=64 time=0.295 ms
64 bytes from mariadb.tp6-secu_db_net (172.21.0.2): icmp_seq=2 ttl=64 time=0.081 ms
64 bytes from mariadb.tp6-secu_db_net (172.21.0.2): icmp_seq=3 ttl=64 time=0.126 ms
^C
--- mariadb ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2011ms
rtt min/avg/max/mdev = 0.081/0.167/0.295/0.092 ms
# ping nginx-dyn
PING nginx-dyn (172.22.0.3) 56(84) bytes of data.
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=1 ttl=64 time=0.209 ms
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=2 ttl=64 time=0.137 ms
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=3 ttl=64 time=0.148 ms
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=4 ttl=64 time=0.071 ms
^C
--- nginx-dyn ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 0.071/0.141/0.209/0.048 ms
```

Nous allons nous connecter sur le container nginx-dyn et envoyer un ping vers mariadb. Le ping doit échouer.

```
aurelien@vps-1b3ffdfe:~$ docker exec -it nginx-dyn sh
# ping mariadb
ping: mariadb: Name or service not known
# ping 172.21.0.2
PING 172.21.0.2 (172.21.0.2) 56(84) bytes of data.
^C
--- 172.21.0.2 ping statistics ---
7 packets transmitted, 0 received, 100% packet loss, time 6144ms
```

## 3.2. Configuration d'un utilisateur non privilégié

### Documentez les modifications effectuées :

Création du fichier init.sql
```nano ~/tp5-web/init.sql```
Contenu donné dans le TP :
```
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```
Contenu que nous utilisons et generé par ChatGPT en donnant les erreurs que nous avons recontrées :
```
-- Suppression des utilisateurs existants (si relance du conteneur)
DROP USER IF EXISTS 'wt-user'@'%';
DROP USER IF EXISTS 'wt-user'@'php-fpm.tp6-secu_db_net';

-- Création de l'utilisateur pour toutes les IP (optionnel)
CREATE USER 'wt-user'@'%' IDENTIFIED BY 'wt-password';

-- Création de l'utilisateur spécifiquement pour php-fpm
CREATE USER 'wt-user'@'php-fpm.tp6-secu_db_net' IDENTIFIED BY 'wt-password';

-- Donner uniquement le droit SELECT (lecture)
GRANT SELECT ON woodytoys.* TO 'wt-user'@'%';
GRANT SELECT ON woodytoys.* TO 'wt-user'@'php-fpm.tp6-secu_db_net';

-- Appliquer les changements
FLUSH PRIVILEGES;
```

Création du fichier my-resolve.cnf :
```nano ~/tp5-web/my-resolve.cnf```
Contenu:
```
[mariadb]
disable-skip-name-resolve=1
```

Ajouter 2 lignes dans le docker-compose.yml dans services: mariadb: volumes :
```nano ~/tp5-web/docker-compose.yml```
Contenu :
```
        - ./init.sql:/docker-entrypoints-initdb.d/init.sql
        - ./my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
```
et ceci dans services: mariadb: 
```
    env_file:
        - ./db.env
```

Dans tous les fichiers .php remplacez ceci:
```
$mysqli = new mysqli("mariadb", "tp5user", "tp5password", "tp5db");
```
avec ceci (Source: ChatGPT avec le prompt du erreur qu'on avait avec les permission du DB):
```
// Charger les variables depuis db.env
$envPath = '/var/www/db.env';
if (file_exists($envPath)) {
    $lines = file($envPath, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
    foreach ($lines as $line) {
        if (str_starts_with(trim($line), '#')) continue;
        putenv(trim($line));
    }
}

// Récupérer les variables d'environnement
$db_host = getenv("DB_HOST");
$db_user = getenv("DB_USER");
$db_pass = getenv("DB_PASS");
$db_name = getenv("DB_NAME");

// Connexion
$mysqli = new mysqli($db_host, $db_user, $db_pass, $db_name);
```
### Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 

Tester sur la db les droits du wt-user qui peut faire des SELECT mais pas des INSERT.

```
aurelien@vps-1b3ffdfe:~$ docker exec -it mariadb sh
# mysql -h localhost -u wt-user -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 61
Server version: 10.6.21-MariaDB-ubu2004 mariadb.org binary distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> USE woodytoys
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MariaDB [woodytoys]> SELECT * FROM articles;
+----+-----------------+-------------------+
| id | titre           | contenu           |
+----+-----------------+-------------------+
|  1 | Premier article | Ceci est un test. |
+----+-----------------+-------------------+
1 row in set (0.001 sec)

MariaDB [woodytoys]> INSERT INTO articles(titre, contenu) VALUES ('deuxieme article', 'Ceci est un autre test');
ERROR 1142 (42000): INSERT command denied to user 'wt-user'@'localhost' for table `woodytoys`.`articles`
MariaDB [woodytoys]>
```

## 3.3.  Backup de la DB

### Documentez la procédure de backup de votre base de données. 

```
$ docker exec mariadb mariadb-dump --all-databases -uroot -p"rootpassword"'  > ~tp6-secu/all-databases.sql
```
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.    

## 3.4. Logs de la DB

### Documentez brièvement comment accéder aux logs de la DB. 
```
docker logs mariadb
```

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL

Commandes donné dans le TP :

```sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr```

```sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt```

#### Montrez par un screenshot la mise en place de votre certificat auto-signé. 
```
dnsadmin@vps-1b3ffdfe:~/tp6-secu/nginx$ openssl x509 -noout -text -in certificate/nginx-selfsigned.crt
Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number:
            4c:4f:29:d5:6b:9a:e3:39:f4:fe:3c:32:41:13:f0:55:47:41:de:f0
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C = BE, ST = Brussels, L = Brussels, O = L1-8 EPHEC, OU = Web services, CN = www.l1-8.ephec-ti.be
        Validity
            Not Before: Mar 31 14:07:26 2025 GMT
            Not After : Mar 31 14:07:26 2026 GMT
        Subject: C = BE, ST = Brussels, L = Brussels, O = L1-8 EPHEC, OU = Web services, CN = www.l1-8.ephec-ti.be
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (4096 bit)
                Modulus:
``` 

#### Question
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.

Le navigateur affiche une alerte de sécurité car notre certificat est auto-signé et n'est pas validé par une autorité de certification reconnue. La problématique est que le navigateur ne peut pas garantir l'authenticité du site.

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

- Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  

nginx.conf :
```
server {
        listen 80;
        server_name www.l1-8.ephec-ti.be;
        return 301 https://$host$request_uri;


}

      server {
        listen 443 ssl;
        server_name www.l1-8.ephec-ti.be;

        ssl_certificate /etc/letsencrypt/live/www.l1-8.ephec-ti.be/fullchain.pem; 
        ssl_certificate_key /etc/letsencrypt/live/www.l1-8.ephec-ti.be/privkey.pem;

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
```


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

J'ai eu des problémes avec l'image nginx que j'utilise, ChatGPT m'a proposé d'utiliser ce nginx.Dockerfile :

```
FROM debian:bullseye

# Installation de nginx, certbot, et plugin nginx
RUN apt-get update && \
    apt-get install -y nginx certbot python3-certbot-nginx && \
    apt-get clean

# Copie de la configuration nginx et du site
COPY ./nginx/nginx.conf /etc/nginx/nginx.conf
COPY ./html /var/www/html

# Exposer les ports
EXPOSE 80 443

# Lancer nginx au démarrage
CMD ["nginx", "-g", "daemon off;"]
```
Changement du docker-compose.yml :
```
  nginx-dyn:
    build:
      context: .
      dockerfile: nginx.Dockerfile
    container_name: nginx-dyn
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./html:/var/www/html
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/certificate:/etc/nginx/certificate
      - ./letsencrypt:/etc/letsencrypt          
    depends_on:
      - php-fpm
      - mariadb
    networks:
      - dmz

```

```
docker exec -it nginx-dyn certbot --nginx -d www.l1-8.ephec-ti.be
```

{: .question}
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?
>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 
>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur
>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 
>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ?

5. Pour le blog j'ai utiliser ce commande ci :
```
docker exec -it nginx-dyn certbot --nginx -d blog.l1-8.ephec-ti.be
``` 


## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 

# 2. Sécurisation serveur

Documentez et faites le point ici sur l'état de sécurisation de votre serveur.  

### Mise à jour des logiciels et dépendances :
```sudo apt update && sudo apt upgrade -y```

### Suppression des services inutiles :
```sudo apt purge nom_du_paquet```

### Vérification des ports ouverts :
Ici nous pouvons voir les ports qui sont ouverts.

```sudo netstat -tuln```

**Output :**
```
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State
tcp        0      0 0.0.0.0:53              0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:80              0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:2222            0.0.0.0:*               LISTEN
tcp        0      0 0.0.0.0:443             0.0.0.0:*               LISTEN
tcp6       0      0 :::53                   :::*                    LISTEN
tcp6       0      0 :::80                   :::*                    LISTEN
tcp6       0      0 :::2222                 :::*                    LISTEN
tcp6       0      0 :::2377                 :::*                    LISTEN
tcp6       0      0 :::443                  :::*                    LISTEN
tcp6       0      0 :::7946                 :::*                    LISTEN
udp        0      0 0.0.0.0:4789            0.0.0.0:*
udp        0      0 0.0.0.0:53              0.0.0.0:*
udp        0      0 54.36.183.245:68        0.0.0.0:*
udp6       0      0 :::7946                 :::*
udp6       0      0 :::53                   :::*
```
### mettre en place des outils de protection tels que des firewalls ou Fail2Ban

#### Firewall (ufw) :
Avec cette commande nous pouvons voir quelle ports sont permis par le firewall.

```sudo ufw status```

**Output :**

```
dnsadmin@vps-1b3ffdfe:~/tp6-secu$ sudo ufw status
Status: active

To                         Action      From
--                         ------      ----
2222/tcp                   ALLOW       Anywhere
80/tcp                     ALLOW       Anywhere
443/tcp                    ALLOW       Anywhere
53                         ALLOW       Anywhere
53/udp                     ALLOW       Anywhere
53/tcp                     ALLOW       Anywhere
2377/tcp                   ALLOW       Anywhere                   # Docker Swarm Manager Join
7946/tcp                   ALLOW       Anywhere                   # Docker Swarm Node Communication (TCP)
7946/udp                   ALLOW       Anywhere                   # Docker Swarm Node Communication (UDP)
4789/udp                   ALLOW       Anywhere                   # Docker Swarm Overlay Network
2222/tcp (v6)              ALLOW       Anywhere (v6)
80/tcp (v6)                ALLOW       Anywhere (v6)
443/tcp (v6)               ALLOW       Anywhere (v6)
53 (v6)                    ALLOW       Anywhere (v6)
53/udp (v6)                ALLOW       Anywhere (v6)
53/tcp (v6)                ALLOW       Anywhere (v6)
2377/tcp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Manager Join
7946/tcp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Node Communication (TCP)
7946/udp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Node Communication (UDP)
4789/udp (v6)              ALLOW       Anywhere (v6)              # Docker Swarm Overlay Network
```

#### Outils de protection fail2ban:
```sudo systemctl status fail2ban```

**Output :**

```
fail2ban.service - Fail2Ban Service
     Loaded: loaded (/lib/systemd/system/fail2ban.service; enabled; preset: enabled)
     Active: active (running) since Thu 2025-05-22 20:04:40 UTC; 2min 53s ago
       Docs: man:fail2ban(1)
   Main PID: 1500768 (fail2ban-server)
      Tasks: 5 (limit: 2291)
     Memory: 40.4M
        CPU: 457ms
     CGroup: /system.slice/fail2ban.service
             └─1500768 /usr/bin/python3 /usr/bin/fail2ban-server -xf start
```
### Connection SSH 

Nous utilisons un port non-standard pour réduire drastiquement les tentatives d'attaque automatisées qui ciblent uniquement le port par défaut.

# 3. Sécurisation des données

## 3.1. Isolation de la base de données

### Documentez ici les modifications effectuées sur votre infrastructure pour isoler la base de données.

schéma d'isolation de la base de données et structure des conteneurs

![image](https://github.com/user-attachments/assets/8d83145a-9599-4e8b-a9ec-19986ea55dae)

Source : https://epheclln.github.io/admin-II/tps/TP6.html - 3.1. Isolation de la base de données

Pour l'isolation réseau, les modifications suivantes ont été apportées dans notre docker-compose :

```nano ~/tp6-secu/docker-compose.yml```

```
service mariadb: 
    networks: 
        - db_net
service php-fpm: 
    networks:
        - dmz
        - db_net
service nginx-dyn:
    networks:
        - dmz
```
 
Réseau tp6-secu_db_net :

```docker network inspect tp6-secu_db_net```

```
...
        "Containers": {
            "c90979332a282b913e9b1ee0242aab470c249691b4e84a2d71e595a61853814e": {
                "Name": "php-fpm",
                "EndpointID": "360f207a33d40f65b794d42f87f9b80eaec1d91698ab1336d45aa88a7c6e6374",
                "MacAddress": "fe:e1:83:5c:d9:36",
                "IPv4Address": "172.21.0.3/16",
                "IPv6Address": ""
            },
            "ff25d950d89c9f7b631c856abf90a8e3e5f99f30596f4d0aae45e9a72e17a403": {
                "Name": "mariadb",
                "EndpointID": "c5f82ad89d664d21cfded91e257a352049ed958838affaf080da783ec37851b4",
                "MacAddress": "2a:13:d9:6a:a4:c6",
                "IPv4Address": "172.21.0.2/16",
                "IPv6Address": ""
            }
        },
...
```

Réseau tp6-secu_dmz :

```docker network inspect tp6-secu_dmz```

```
...
        "Containers": {
            "478ae38659a5f9372d20cb30826864ab25a69953eb0d878fc731978d50df37c8": {
                "Name": "nginx-dyn",
                "EndpointID": "0e0cc1733608cf453757d47a7106e55840421d4064bb4c4a52a163c73dfabb7f",
                "MacAddress": "0e:2c:71:a2:ac:d9",
                "IPv4Address": "172.22.0.3/16",
                "IPv6Address": ""
            },
            "c90979332a282b913e9b1ee0242aab470c249691b4e84a2d71e595a61853814e": {
                "Name": "php-fpm",
                "EndpointID": "3746e4da37fe5a0445f0affcec5002328c7a467d961de652b3477919abd7e46e",
                "MacAddress": "46:01:6a:79:ab:fa",
                "IPv4Address": "172.22.0.2/16",
                "IPv6Address": ""
            }
        },
...
```

### Etablissez une procédure de validation de l'isolation de la base de données. 

Nous allons nous connecter sur le container php-fpm et envoyer un ping vers mariadb et nginx-dyn. Les deux pings devraient être réussis.

```
aurelien@vps-1b3ffdfe:~$ docker exec -it php-fpm sh
# ping mariadb
PING mariadb (172.21.0.2) 56(84) bytes of data.
64 bytes from mariadb.tp6-secu_db_net (172.21.0.2): icmp_seq=1 ttl=64 time=0.295 ms
64 bytes from mariadb.tp6-secu_db_net (172.21.0.2): icmp_seq=2 ttl=64 time=0.081 ms
64 bytes from mariadb.tp6-secu_db_net (172.21.0.2): icmp_seq=3 ttl=64 time=0.126 ms
^C
--- mariadb ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 2011ms
rtt min/avg/max/mdev = 0.081/0.167/0.295/0.092 ms
# ping nginx-dyn
PING nginx-dyn (172.22.0.3) 56(84) bytes of data.
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=1 ttl=64 time=0.209 ms
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=2 ttl=64 time=0.137 ms
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=3 ttl=64 time=0.148 ms
64 bytes from nginx-dyn.tp6-secu_dmz (172.22.0.3): icmp_seq=4 ttl=64 time=0.071 ms
^C
--- nginx-dyn ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3005ms
rtt min/avg/max/mdev = 0.071/0.141/0.209/0.048 ms
```

Nous allons nous connecter sur le container nginx-dyn et envoyer un ping vers mariadb. Le ping doit échouer.

```
aurelien@vps-1b3ffdfe:~$ docker exec -it nginx-dyn sh
# ping mariadb
ping: mariadb: Name or service not known
# ping 172.21.0.2
PING 172.21.0.2 (172.21.0.2) 56(84) bytes of data.
^C
--- 172.21.0.2 ping statistics ---
7 packets transmitted, 0 received, 100% packet loss, time 6144ms
```

## 3.2. Configuration d'un utilisateur non privilégié

### Documentez les modifications effectuées :

Création du fichier init.sql
```nano ~/tp5-web/init.sql```
Contenu donné dans le TP :
```
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```
Contenu que nous utilisons et generé par ChatGPT en donnant les erreurs que nous avons recontrées :
```
-- Suppression des utilisateurs existants (si relance du conteneur)
DROP USER IF EXISTS 'wt-user'@'%';
DROP USER IF EXISTS 'wt-user'@'php-fpm.tp6-secu_db_net';

-- Création de l'utilisateur pour toutes les IP (optionnel)
CREATE USER 'wt-user'@'%' IDENTIFIED BY 'wt-password';

-- Création de l'utilisateur spécifiquement pour php-fpm
CREATE USER 'wt-user'@'php-fpm.tp6-secu_db_net' IDENTIFIED BY 'wt-password';

-- Donner uniquement le droit SELECT (lecture)
GRANT SELECT ON woodytoys.* TO 'wt-user'@'%';
GRANT SELECT ON woodytoys.* TO 'wt-user'@'php-fpm.tp6-secu_db_net';

-- Appliquer les changements
FLUSH PRIVILEGES;
```

Création du fichier my-resolve.cnf :
```nano ~/tp5-web/my-resolve.cnf```
Contenu:
```
[mariadb]
disable-skip-name-resolve=1
```

Ajouter 2 lignes dans le docker-compose.yml dans services: mariadb: volumes :
```nano ~/tp5-web/docker-compose.yml```
Contenu :
```
        - ./init.sql:/docker-entrypoints-initdb.d/init.sql
        - ./my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
```
et ceci dans services: mariadb: 
```
    env_file:
        - ./db.env
```

Dans tous les fichiers .php remplacez ceci:
```
$mysqli = new mysqli("mariadb", "tp5user", "tp5password", "tp5db");
```
avec ceci (Source: ChatGPT avec le prompt du erreur qu'on avait avec les permission du DB):
```
// Charger les variables depuis db.env
$envPath = '/var/www/db.env';
if (file_exists($envPath)) {
    $lines = file($envPath, FILE_IGNORE_NEW_LINES | FILE_SKIP_EMPTY_LINES);
    foreach ($lines as $line) {
        if (str_starts_with(trim($line), '#')) continue;
        putenv(trim($line));
    }
}

// Récupérer les variables d'environnement
$db_host = getenv("DB_HOST");
$db_user = getenv("DB_USER");
$db_pass = getenv("DB_PASS");
$db_name = getenv("DB_NAME");

// Connexion
$mysqli = new mysqli($db_host, $db_user, $db_pass, $db_name);
```
### Proposez une procédure de validation du fait que le serveur web ne peut pas effectuer d'opération dangereuse sur la DB. 

Tester sur la db les droits du wt-user qui peut faire des SELECT mais pas des INSERT.

```
aurelien@vps-1b3ffdfe:~$ docker exec -it mariadb sh
# mysql -h localhost -u wt-user -p
Enter password:
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 61
Server version: 10.6.21-MariaDB-ubu2004 mariadb.org binary distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> USE woodytoys
Reading table information for completion of table and column names
You can turn off this feature to get a quicker startup with -A

Database changed
MariaDB [woodytoys]> SELECT * FROM articles;
+----+-----------------+-------------------+
| id | titre           | contenu           |
+----+-----------------+-------------------+
|  1 | Premier article | Ceci est un test. |
+----+-----------------+-------------------+
1 row in set (0.001 sec)

MariaDB [woodytoys]> INSERT INTO articles(titre, contenu) VALUES ('deuxieme article', 'Ceci est un autre test');
ERROR 1142 (42000): INSERT command denied to user 'wt-user'@'localhost' for table `woodytoys`.`articles`
MariaDB [woodytoys]>
```

## 3.3.  Backup de la DB

### Documentez la procédure de backup de votre base de données. 

```
$ docker exec mariadb mariadb-dump --all-databases -uroot -p"rootpassword"'  > ~tp6-secu/all-databases.sql
```
- Si vous avez réalisé le bonus proposé, documentez-le et prouvez son fonctionnement.    

## 3.4. Logs de la DB

### Documentez brièvement comment accéder aux logs de la DB. 
```
docker logs mariadb
```

# 4. Sécurisation des communications avec HTTPS

## 4.1. HTTPS via un certificat auto-signé

### 4.1.1. Génération du certificat auto-signé avec OpenSSL
```sudo openssl req -nodes -newkey rsa:4096 -keyout certificate/nginx-selfsigned.key -out certificate/nginx-selfsigned.csr```

```sudo openssl x509 -signkey certificate/nginx-selfsigned.key -in certificate/nginx-selfsigned.csr -req -days 365 -out certificate/nginx-selfsigned.crt```

- Montrez par un screenshot la mise en place de votre certificat auto-signé. 
```
dnsadmin@vps-1b3ffdfe:~/tp6-secu/nginx$ openssl x509 -noout -text -in certificate/nginx-selfsigned.crt
Certificate:
    Data:
        Version: 1 (0x0)
        Serial Number:
            4c:4f:29:d5:6b:9a:e3:39:f4:fe:3c:32:41:13:f0:55:47:41:de:f0
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C = BE, ST = Brussels, L = Brussels, O = L1-8 EPHEC, OU = Web services, CN = www.l1-8.ephec-ti.be
        Validity
            Not Before: Mar 31 14:07:26 2025 GMT
            Not After : Mar 31 14:07:26 2026 GMT
        Subject: C = BE, ST = Brussels, L = Brussels, O = L1-8 EPHEC, OU = Web services, CN = www.l1-8.ephec-ti.be
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (4096 bit)
                Modulus:
``` 

{: .question }
>Que pense votre navigateur du certificat utilisé ?  Pourquoi ? Expliquez la problématique qui est ici mise en évidence.  
Le navigateur a un probléme avec notre certificat comme les info envoyé ne sont pas encrypté.

### 4.1.2. Configuration de Nginx en HTTPS pour le virtualhost ```www```

#### Documentez la configuration en HTTPS de nginx.  Montrez via des screenshots bien choisi qu'elle est fonctionnelle.  

nginx.conf :
```
server {
        listen 80;
        server_name www.l1-8.ephec-ti.be;
        return 301 https://$host$request_uri;


}

      server {
        listen 443 ssl;
        server_name www.l1-8.ephec-ti.be;

        ssl_certificate /etc/letsencrypt/live/www.l1-8.ephec-ti.be/fullchain.pem; 
        ssl_certificate_key /etc/letsencrypt/live/www.l1-8.ephec-ti.be/privkey.pem;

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
```


## 4.2. Obtention d'un certificat Let's Encrypt pour le site ```www```

Documentez et prouvez la mise en place du certificat let's Encrypt sur vos virtuals hosts.  

J'ai eu des problémes avec l'image nginx que je utilise, ChatGPT m'a proposé d'utiliser ce nginx.Dockerfile :

```
FROM debian:bullseye

# Installation de nginx, certbot, et plugin nginx
RUN apt-get update && \
    apt-get install -y nginx certbot python3-certbot-nginx && \
    apt-get clean

# Copie de la configuration nginx et du site
COPY ./nginx/nginx.conf /etc/nginx/nginx.conf
COPY ./html /var/www/html

# Exposer les ports
EXPOSE 80 443

# Lancer nginx au démarrage
CMD ["nginx", "-g", "daemon off;"]
```
Changement du docker-compose.yml :
```
  nginx-dyn:
    build:
      context: .
      dockerfile: nginx.Dockerfile
    container_name: nginx-dyn
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./html:/var/www/html
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf
      - ./nginx/certificate:/etc/nginx/certificate
      - ./letsencrypt:/etc/letsencrypt          
    depends_on:
      - php-fpm
      - mariadb
    networks:
      - dmz

```

```
docker exec -it nginx-dyn certbot --nginx -d www.l1-8.ephec-ti.be
```

Pour prouvez que nous avons un certifact let's encrypt :

```
dnsadmin@vps-1b3ffdfe:~/tp6-secu$ sudo openssl x509 -noout -text -in ./letsencrypt/live/www.l1-8.ephec-ti.be/fullchain.pem | head -n 20
Certificate:
    Data:
        Version: 3 (0x2)
        Serial Number:
            05:ef:6d:e5:ef:d5:68:52:a5:0b:7b:6f:2f:78:8e:c6:df:db
        Signature Algorithm: sha256WithRSAEncryption
        Issuer: C = US, O = Let's Encrypt, CN = R10
        Validity
            Not Before: Apr  4 15:50:58 2025 GMT
            Not After : Jul  3 15:50:57 2025 GMT
        Subject: CN = www.l1-8.ephec-ti.be
        Subject Public Key Info:
            Public Key Algorithm: rsaEncryption
                Public-Key: (2048 bit)
                Modulus:
                    00:ca:4c:3d:75:cd:07:38:03:3d:83:d7:e2:4b:19:
                    96:18:52:12:b0:17:bd:03:71:57:4f:97:93:80:05:
                    bc:ab:ae:74:86:bb:cd:d4:43:eb:05:c1:f3:b0:07:
                    9d:b4:5d:91:73:80:79:7c:ae:93:f1:93:02:ed:f6:
                    69:fc:c6:36:70:9c:fb:98:31:83:94:8f:5e:42:22:
```

### Question
>1. Examinez les logs dans le fichier ```/var/log/letsencrypt/letsencrypt.log```
	- Trouvez les trois challenges ACME proposés par let's encrypt, et le token utilisé 
	- Trouvez la configuration nginx temporaire utilisée par certbot pour répondre au challenge
	- Quelle est l'URL où se trouve le token sur votre serveur nginx? 
	- Voyez-vous le certificat reçu? De combien de parties se compose-t-il? 
	- Où sont stockés les fichiers du certificat et de la clé privée générées par ```certbot```?

a

>2. Vérifiez votre configuration ```nginx```: qu'est ce qui a changé? 

b

>3. Vérifiez si votre site web possède à présent un certificat signé par Let's Encrypt et s'il est accepté par votre navigateur

c

>4. Examinez le certificat reçu avec l'outil OpenSSL, et identifiez les champs indiquant la signature du CA. 

d

>5. Vérifiez également le statut HTTPS du second Virtual Host : ```blog.lx-y.ephec-ti.be```.  Que se passe-t-il?  Comment pouvez-vous corriger ça ?

Comme le blog n'a pas encore un certificat let's encrypt nous allons simplement utiliser ce commande ci pour blog :

```
docker exec -it nginx-dyn certbot --nginx -d blog.l1-8.ephec-ti.be
``` 


## 4.3.  Obtention manuelle d'un certificat pour le domaine

Si vous avez réalisé l'obtention d'un certificat wildcard, documentez la procédure et prouvez qu'elle fonctionne sur votre domaine (par ex. via des screenshots). 