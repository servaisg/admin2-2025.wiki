Le serveur DNS ne répond pas aux requêtes extérieures

Description du bug
Après la mise en place de Bind9 dans le conteneur Docker, le serveur DNS fonctionne bien en local (avec dig @localhost), mais les machines extérieures n’arrivent pas à obtenir de réponse.

✅ Résultat attendu
Un dig @<IP_PUBLIQUE> l1-8.ephec-ti.be depuis une machine extérieure renvoie l’IP du domaine.

❌ Résultat obtenu
Timeout : aucune réponse du serveur DNS externe.

Système concerné
VPS hébergé chez OVH

Docker avec Bind9 (image : internetsystemsconsortium/bind9:9.18)

Configuration montée dans /etc/bind

Port UDP/TCP 53 exposés dans le docker run

Schéma simple
css
Copier
Modifier
[Client] ---> requête DNS ---> [VPS Docker Bind9]
                       ❌ Pas de réponse
Fichiers impliqués
named.conf

zone l1-8.ephec-ti.be

Dockerfile personnalisé

Étapes pour reproduire
Déployer le conteneur DNS sur le VPS

Depuis une machine extérieure, faire dig @<IP_PUBLIQUE> l1-8.ephec-ti.be

Observer qu’aucune réponse ne revient

🔍 2. Analyse du problème
🧪 Symptôme 1
Commande : dig @localhost l1-8.ephec-ti.be depuis le VPS

Résultat : Réponse OK

Conclusion : Bind9 est bien fonctionnel localement.

🧪 Symptôme 2
Commande : dig @<IP_PUBLIQUE> l1-8.ephec-ti.be depuis un poste EPHEC

Résultat : timeout

Conclusion : soit Bind9 ne reçoit pas les paquets, soit il ne peut pas y répondre.

🧪 Symptôme 3
Commande : sudo ufw status ou iptables -L sur le VPS

Résultat : ports 53 bloqués

Conclusion : le pare-feu du VPS bloque les requêtes DNS

🧠 3. Explication du problème
Le port 53 (TCP et UDP) n’était pas autorisé dans le pare-feu du VPS. Même si Bind9 était bien configuré, les requêtes n’atteignaient jamais le conteneur. C’est une erreur courante après le déploiement sur un VPS sécurisé.