## ***Le serveur DNS ne répond pas aux requêtes extérieures***

### ***Description du bug***
Après la mise en place de Bind9 dans le conteneur Docker, le serveur DNS fonctionne bien en local (avec ```dig @localhost```), mais les machines extérieures n’arrivent pas à obtenir de réponse.

### ***Résultat attendu***   
Un ```dig @54.36.183.245 l1-8.ephec-ti.be``` depuis une machine extérieure renvoie l’IP du domaine.

 ***Résultat obtenu***  
Timeout : aucune réponse du serveur DNS externe.

### ***Système concerné***  
- VPS hébergé chez OVH

- Docker avec Bind9 

- Configuration montée dans ```/etc/bind```

- Port UDP/TCP 53 exposés dans le ```docker run```

### ***Schéma simple*** 
```
[Client] ---> requête DNS ---> [VPS Docker Bind9]
                       ❌ Pas de réponse
```
### ***Fichiers impliqués***
- named.conf

- zone l1-8.ephec-ti.be

- Dockerfile personnalisé

### ***Étapes pour reproduire***
1. Déployer le conteneur DNS sur le VPS

2. Depuis une machine extérieure, faire dig @54.36.183.245 l1-8.ephec-ti.be

3. Observer qu’aucune réponse ne revient

## ***2. Analyse du problème***
### ***Symptôme 1***
- Commande : ```dig @localhost l1-8.ephec-ti.be``` depuis le VPS

- Résultat : Réponse OK

- Conclusion : Bind9 est bien fonctionnel localement.

### Symptôme 2
- Commande : ```dig @54.36.183.245 l1-8.ephec-ti.be``` depuis un poste EPHEC

- Résultat : timeout

- Conclusion : soit Bind9 ne reçoit pas les paquets, soit il ne peut pas y répondre.

### ***Symptôme 3***
- Commande : ```sudo ufw status``` ou ```iptables -L``` sur le VPS

- Résultat : ports 53 bloqués

- Conclusion : le pare-feu du VPS bloque les requêtes DNS

## ***3. Explication du problème***
Le port 53 (TCP et UDP) n’était pas autorisé dans le pare-feu du VPS. Même si Bind9 était bien configuré, les requêtes n’atteignaient jamais le conteneur. C’est une erreur courante après le déploiement sur un VPS sécurisé.
## ***4. Correction du bug***
### ***Étapes de correction :***

```
sudo ufw allow 53/tcp
sudo ufw allow 53/udp
```
Puis redémarrage du container :
```
docker restart dns
```
## ***5. Validation***
### ***Procédure de test***
1. dig @54.36.183.245 l1-8.ephec-ti.be depuis une autre machine 

2. dig www.l1-8.ephec-ti.be 

3. nslookup l1-8.ephec-ti.be 

