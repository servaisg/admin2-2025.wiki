### VIDEO DÉMO : https://youtu.be/wg-y3l_LCZ0

# TP8 :  Docker Swarm & High availability


# 1.  Publier une image Docker sur dockerHub

## Documentez brièvement l'image que vous avez conçue et publiée sur le Docker Hub, ainsi que les vérifications effectuées pour valider son fonctionnement.

Nous utilisons le dockerfile qui nous a été proposé dans le TP. C'est une image basée sur nginx:1.25.4 qui utilise le fichier index.html qui nous allons créer.

Dockerfile :

```
FROM nginx:1.25.4

COPY ./index.html /usr/share/nginx/html/
```

index.html :

```
<!DOCTYPE html>
<html>
<head>
  <title>A Simple Page</title>
</head>
<body>

  <h1>Hello World!</h1>

</body>
</html>
```

Construction de l'image :

```
docker build -t gaspardservais/nginx2:1.0 .
```

Lancer l'image créer :

```
docker run -d -p 8080:80 gaspardservais/nginx2:1.0
```

VPS 1 - Manager 1 :

![pic-1](https://github.com/user-attachments/assets/451916fc-b632-4b57-a2f4-7c47ddff75c0)


VPS 2 - Manager 2 :

![VPS 2 - custom image](https://github.com/user-attachments/assets/93b9e468-aa45-415b-a7fb-75553bd39605)

On peut voir que le container tourne correctement l'image nginx, affiche le correcte index.html et tourne sur le bon port.

# 2. Mise en place de votre Swarm

Documentez ce que vous avez mis en place pour obtenir votre Swarm.  En particulier, faites, pour chaque configuration testée, un schéma qui représente votre service avec les différents noeuds du swarm, leurs rôles respectifs et les containers qu'ils font tourner.  Notez, après chaque manipulation, vos observations et les conclusions que vous en tirez.  

## 2.1. Initialisation

Pour initialiser un Swarm dans le vps Manager-1 :

```
docker swarm init

Output:
    Swarm initialized: current node (rz6xjcmfgb5hkaqmj1ev9p8ea) is now a manager.

    To add a worker to this swarm, run the following command:

    docker swarm join --token <Token> 54.36.183.245:2377

    To add a manager to this swarm, run 'docker swarm join-token manager' and follow the instructions.
```

Pour joindre un swarm dans l'autre VPS : 

```
docker swarm join --token <Token> 54.36.183.245:2377
```

Vérification, ici on peut voir que les 3 VPS sont dans le swarm :

```
debian@manager-2:~/tp8-swarm$ docker node ls
ID                            HOSTNAME       STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
txch3uq062tu8mpfoox56v490 *   manager-2      Ready     Active         Leader           28.0.2
qf45hgq7asaq0m4u049j3m8ec     manager-3      Ready     Active         Reachable        28.1.1
rz6xjcmfgb5hkaqmj1ev9p8ea     vps-1b3ffdfe   Ready     Active         Reachable        28.1.1
```

## 2.2. Gestion des Node

Pour la gestion des node nous utilisons la commande ```docker node```

## 2.3. Docker Service

Commande données dans le tp et leur outputs :

```
docker service create --name web -p 8080:80 --replicas 2 gaspardservais/nginx2:1.0

# Output :

ehnithrafp3xs45suqnq2a90s
overall progress: 2 out of 2 tasks
1/2: running   [==================================================>]
2/2: running   [==================================================>]
verify: Service ehnithrafp3xs45suqnq2a90s converged
```

```
docker service ls

# Output :

ID             NAME      MODE         REPLICAS   IMAGE                       PORTS
ehnithrafp3x   web       replicated   2/2        gaspardservais/nginx2:1.0   *:8080->80/tcp
```

## Structure du Cluster

```
DOCKER SWARM CLUSTER
VPS 1 - Manager
VPS 2 - Manager
VPS 3 - Manager
```

## Réponses aux questions

- Comment changer le type d'un node? 

```
docker node promote <NODE>
docker node demote <NODE>
```

- Quelles commandes `docker node` sont disponibles, et lesquelles pourraient vous être utiles ? 

```
demote      Demote one or more nodes from manager in the swarm
inspect     Display detailed information on one or more nodes
ls          List nodes in the swarm
promote     Promote one or more nodes to manager in the swarm
ps          List tasks running on one or more nodes, defaults to current node
rm          Remove one or more nodes from the swarm
update      Update a node
```

- Après avoir lancé pour la première fois votre service, sur quels nodes ce service est-il exécuté?  Comment avez-vous obtenu la réponse ?

Le service est exécuté sur le VPS 1 et VPS 2. Pour obtenir cette réponse nous allons utilser deux commander ```docker service ls``` pour trouver l'ID ou nom du service et ```docker service ps <ID> / <nom_du_service>```.

Example :

```
dnsadmin@vps-1b3ffdfe:~/tp8-swarm$ docker service ls
ID             NAME      MODE         REPLICAS   IMAGE                       PORTS
ehnithrafp3x   web       replicated   2/2        gaspardservais/nginx2:1.0   *:8080->80/tcp
dnsadmin@vps-1b3ffdfe:~/tp8-swarm$ docker service ps ehnithrafp3x
ID             NAME      IMAGE                       NODE           DESIRED STATE   CURRENT STATE            ERROR     PORTS
uxsyrv1wl5d8   web.1     gaspardservais/nginx2:1.0   manager-2      Running         Running 10 minutes ago
81quuhbp243k   web.2     gaspardservais/nginx2:1.0   vps-1b3ffdfe   Running         Running 10 minutes ago
```

- Le service a été lancé sur un port spécifique.  Sur quel(s) VPS ce port est-il ouvert ? 

Le service a été lancé sur le port 8080, comme on peut voir avec la commande ```docker service ls```

- Que se passe-t'il si vous stoppez un node ?  Et si vous aviez 'scalé' votre service à un seul replica et que vous stoppez le node sur lequel il tourne ?

Quand on stop un node, le swarm va activer un autre node qui prends la place du node déactivé. Dans notre cas manager 2 a été déactivé et manager 3 a pris ça place :

```
dnsadmin@vps-1b3ffdfe:~/tp8-swarm$ docker service ps web
ID             NAME        IMAGE                       NODE           DESIRED STATE   CURRENT STATE             ERROR     PORTS
cnr76myldgt6   web.1       gaspardservais/nginx2:1.0   manager-3      Running         Running 9 seconds ago
uxsyrv1wl5d8    \_ web.1   gaspardservais/nginx2:1.0   manager-2      Shutdown        Complete 35 seconds ago
81quuhbp243k   web.2       gaspardservais/nginx2:1.0   vps-1b3ffdfe   Running         Running 47 seconds ago
```

Si le service a un seul replica et qu'on stop le node, docker va simplement changé a un autre node actif :

```
dnsadmin@vps-1b3ffdfe:~/tp8-swarm$ docker service ps ehnithrafp3x
ID             NAME        IMAGE                       NODE        DESIRED STATE   CURRENT STATE             ERROR     PORTS
m17wmgzr6y6e   web.1       gaspardservais/nginx2:1.0   manager-2   Running         Running 22 seconds ago
cnr76myldgt6    \_ web.1   gaspardservais/nginx2:1.0   manager-3   Shutdown        Complete 28 seconds ago
uxsyrv1wl5d8    \_ web.1   gaspardservais/nginx2:1.0   manager-2   Shutdown        Complete 11 minutes ago
```

# 3. DNS Round robin

Documentez la mise en oeuvre du Round Robin DNS, et montrez qu'il fonctionne en documentant les commandes ou manipulations de validation.   

Nous avons simplement ajouter des A Records dans la zone DNS.

```
;Round Robin
swarm.l1-8.ephec-ti.be. 150     IN      A       54.35.183.245
swarm.l1-8.ephec-ti.be. 150     IN      A       54.36.183.74
swarm.l1-8.ephec-ti.be. 150     IN      A       109.123.248.249
```

Vérification :

```
dig swarm.l1-8.ephec-ti.be

Output:

...

;; ANSWER SECTION:
swarm.l1-8.ephec-ti.be. 150     IN      A       54.35.183.245
swarm.l1-8.ephec-ti.be. 150     IN      A       109.123.248.249
swarm.l1-8.ephec-ti.be. 150     IN      A       54.36.183.74

...
```

# 4. Pour aller plus loin

Documentez vos recherches, manipulations et conclusions sur les trois points d'approfondissement proposés si vous les avez réalisés.  
## 4.1. Sécurité

## 4.2. Configuration (et secrets)

## 4.3 Woodytoys

