## 4.1 Gestion de la sécurité informatique:


#### Explication Du schéma:
# Analyse du schéma réseau

Ce schéma représente l’**architecture réseau sécurisée** d’un serveur VPS hébergeant différents services via **Docker**. L’objectif est de montrer comment les services (web, DNS, mail, DB) sont **isolés** tout en restant **accessibles** selon les besoins.

---

### 1. VPS & Pare-feu

- **VPS IP publique :** `54.36.183.245`
- **Port SSH exposé :** `2222` → accès **admin** uniquement
- **Pare-feu UFW actif** : il filtre les connexions entrantes/sortantes et n'autorise que les ports nécessaires.

---

### 2. Docker Engine

Docker isole chaque service dans un **conteneur distinct**, chaque conteneur étant attaché à un **réseau privé** (bridge par défaut ou `user-defined`).

---

### 3. Répartition des services

#### DNS (BIND)
- **IP locale :** `172.17.0.2`
- **Port exposé :** `53` (UDP + TCP)
- Sert à résoudre les noms de domaine pour les autres services ou clients du réseau.

#### Mail (Docker Mailserver)
- **IP locale :** `172.20.0.2`
- **Ports exposés :** `25`, `143`, `465`, `587`
- Gère SMTP, IMAP, SSL/TLS pour envoi et réception de mails.

#### NGINX (Web)
- **IP locale :** `172.22.0.3`
- **Ports exposés :** `80`, `443`
- Sert le site web (HTTP/HTTPS) et redirige les requêtes PHP vers PHP-FPM.

#### PHP-FPM
- **IP locale :** `172.22.0.2`
- **Port :** `9000`
- Ne communique qu’avec NGINX pour interpréter les scripts PHP.

#### MariaDB
- **IP locale :** `172.21.0.2`
- **Port :** `3306`
- Accès restreint à PHP-FPM via le réseau interne Docker.

---

### 4. Flux réseau

| Source        | Destination     | Port(s)         | Protocole(s) | Rôle                          |
|---------------|------------------|------------------|---------------|-------------------------------|
| Internet       | NGINX            | 80, 443          | HTTP/HTTPS    | Accès utilisateur au site web |
| Internet       | Mailserver       | 25, 143, 465, 587| SMTP/IMAP     | Envoi et réception d'emails   |
| NGINX          | PHP-FPM          | 9000             | FastCGI       | Traitement des scripts PHP    |
| PHP-FPM        | MariaDB          | 3306             | MySQL         | Lecture/écriture BDD          |
| Docker Engine  | DNS              | 53               | TCP/UDP       | Résolution DNS interne        |

---

### Résumé sécurité

- **Services non exposés à l’extérieur** : PHP-FPM, MariaDB, DNS
- **Services exposés** : NGINX (80/443), Mailserver (25/143/465/587)
- **Pare-feu UFW** actif et restreint
- **Réseaux Docker séparés par service** pour un cloisonnement optimal

---



## 4.1.1 Identifications des biens  
**Biens Physiques:** (importance)    
- Serveur VPS (Haute)  

**Biens Logiques:** (importance)    
- Accès SSH (Haute)  
- Zone DNS (Haute)  
- Base de données (Haute)  
- Mails envoyés/recus (Haute)  
- Certificat TLS/SSL (Moyenne)  
- Code des sites web (Basse)  
- Service Web (Basse)  

**Biens Immatériel:** (importance)  
- Comptes utilisateurs (Haute)  
- Réputation de l'organisation (Haute)  

## 4.1.2 Vulnérabilités et menaces
### 1. Serveur VPS
- **Aspect concerné (CIA)** : Disponibilité  
- **Vulnérabilités** : Accès root possible, failles système, surcharge CPU ou stockage.  
- **Menaces** : Déni de service (DoS), compromission totale du serveur.


### 2. Accès SSH
- **Aspect concerné** : Confidentialité  
- **Vulnérabilités** : Port exposé, attaque par brute force possible, mauvaise gestion des clés.  
- **Menaces** : Intrusion, vol d'identifiants.


### 3. Zone DNS
- **Aspect concerné** : Intégrité  
- **Vulnérabilités** : Mauvaise configuration, absence de signature DNSSEC, fichiers modifiables.  
- **Menaces** : Spoofing DNS, redirection vers des sites malveillants.


### 4. Base de données
- **Aspect concerné** : Confidentialité & Intégrité  
- **Vulnérabilités** : Authentification faible, injection SQL, mot de passe root par défaut.  
- **Menaces** : Vol de données, altération de contenus.


### 5. Code source des sites web
- **Aspect concerné** : Intégrité  
- **Vulnérabilités** : Vulnérabilités dans le code PHP, plugins non sécurisés.  
- **Menaces** : Injection de code malveillant, site défiguré.


### 6. Service Web (Nginx / PHP)
- **Aspect concerné** : Disponibilité  
- **Vulnérabilités** : Absence de rate limiting, failles XSS/CSRF possibles.  
- **Menaces** : Attaque DDoS, vol de session, escalade de privilège.


### 7. Comptes utilisateurs
- **Aspect concerné** : Confidentialité  
- **Vulnérabilités** : Mot de passe faible ou non chiffré, absence de 2FA.  
- **Menaces** : Usurpation d’identité, fuite d’informations.


### 8. Mails envoyés/reçus
- **Aspect concerné** : Confidentialité  
- **Vulnérabilités** : SMTP sans TLS, contenu non chiffré.  
- **Menaces** : Interception de mails, hameçonnage.


### 9. Réputation de l’organisation
- **Aspect concerné** : Tous (Confidentialité, Intégrité, Disponibilité)  
- **Vulnérabilités** : Logs insuffisants, absence de détection d’intrusion.  
- **Menaces** : Perte de confiance, sanctions externes, blacklist.

## 4.1.3 Analyse des risques


| Menace                          | Probabilité | Impact | Estimation du risque | Contre-mesure proposée                                                   |
|---------------------------------|-------------|--------|-----------------------|----------------------------------------------------------------------------|
| Déni de service (DoS / DDoS)    | Faible      | Moyen  | Faible                | Reverse proxy, limitation des requêtes                   |
| Intrusion SSH (brute force)     | Moyenne     | Fort   | Élevé                 | Port SSH personnalisé, fail2ban, clés SSH                                 |
| Spoofing DNS                    | Moyenne     | Fort   | Élevé                 | DNSSEC, droits en lecture seule sur la zone DNS                           |
| Vol de données                  | Moyenne     | Fort   | Élevé                 | Droits d’accès restreints, mot de passe fort, accès depuis VLAN sécurisé  |
| Injection de code malveillant   | Moyenne     | Moyen  | Moyen                 | Mises à jour fréquentes, filtrage des entrées, désactivation fonctions PHP |
| Vol de session utilisateur      | Moyenne     | Fort   | Élevé                 | HTTPS obligatoire, tokens avec expiration, SameSite cookies               |
| Interception de mails           | Faible      | Fort   | Moyen                 | TLS obligatoire, SPF, DKIM, DMARC                                         |
| Perte de confiance des usagers  | Moyenne     | Fort   | Élevé                 | Monitoring, alertes, réponse rapide, communication transparente           |


## 4.1.4 Contre-mesures
Contre-mesures humaines

- Mots de passe forts : utilisation de mots de passe complexes pour les bases de données et services critiques afin de limiter les accès non autorisés. ✅

- Utilisateur non-root : connexion SSH via un utilisateur non-root (dnsadmin) pour éviter toute compromission totale du VPS en cas d’intrusion. ✅

- Clé SSH : authentification configurée par clé publique/privée pour remplacer les mots de passe SSH, réduisant fortement les risques de brute force. ✅

- Gestion des secrets : utilisation de fichiers .env (ex. mailserver.env) pour éviter de stocker les identifiants ou mots de passe directement dans le code. ✅
  
**Contre-mesures physiques**  
- Fournisseur professionnel : le serveur est hébergé chez un fournisseur VPS fiable qui assure une certaine sécurité physique (électricité, accès restreint, etc.). ✅

- Données critiques : aucune stratégie claire de backup externe ou redondance mise en place pour les données sensibles. ❌

**Contre-mesures techniques**
- **Pare-feu UFW** : UFW est actif et configure les ports strictement nécessaires pour limiter la surface d’attaque. ✅

- **DNSSEC** : les zones DNS sont signées avec DNSSEC pour assurer l’intégrité des réponses DNS et contrer le spoofing. ✅

- **Mail sécurisé** : le serveur mail utilise TLS pour le chiffrement des communications, et les standards SPF, DKIM et DMARC sont configurés. ✅

- **HTTPS activé** : les services web sont sécurisés avec HTTPS, utilisant un certificat auto-signé ou Let's Encrypt. ✅

- **Fail2ban** : installé pour surveiller les tentatives de connexion SSH et bannir les IP malveillantes. ✅

- **Logs surveillés** : les logs des conteneurs sont redirigés vers des fichiers sur le VPS pour permettre leur consultation. ✅

- **Volumes Docker** : les conteneurs critiques comme MariaDB ou mailserver utilisent des volumes persistants pour ne pas perdre les données au redémarrage. ✅

## 4.1.5 Gestion des risques résiduels et procédures de détection/réaction/récupération
1. **Réaction aux incidents**

  1.1 **RPO**: On accepte de perdre au maximum 1 jour de données, donc les sauvegardes critiques sont faites tous les jours.  
  1.2 **RTO** : On estime pouvoir restaurer un système en 4 jours maximum, selon le type de service impacté.  
  1.3 **Backups** : Des backups sont réalisés pour les fichiers critiques comme la base de données ou la configuration mail.  
  1.4 **Alertes** : Fail2ban est configuré pour envoyer des mails lorsqu’il y a des tentatives d’intrusion par SSH.  
  1.5 **Documentation d'urgence** : Un fichier README contient les étapes à suivre pour restaurer un service ou relancer un conteneur.  

---

2. **Détection**  

  **2.1 Fail2ban** : Bloque automatiquement les IP après plusieurs échecs de connexion SSH.  
  **2.2 Logs** : Les logs des conteneurs et du VPS sont régulièrement vérifiés manuellement.  
  **2.3 DNS** : Des commandes comme dig sont utilisées pour surveiller les réponses DNS et vérifier que tout fonctionne.  

---

3. **Réaction**  

  3.1 **Fermeture temporaire des ports** via UFW en cas d’attaque active.  
  3.2 **Vérification des conteneurs** pour s’assurer qu’il n’y a pas de comportement suspect.  
  3.3 **Changement des mots de passe** si un doute existe.  
  3.4 **Arrêt des services concernés** pour éviter d’aggraver les dégâts.  
  3.5 **Backup des fichiers encore accessibles** avant toute restauration.  
  3.6 **Redéploiement du conteneur** concerné à partir de l’image ou des fichiers de config sauvegardés.   

---

4. **Récupération**  

  4.1 **VPS inaccessible** : possibilité de relancer les services sur un autre VPS si besoin.  
  4.2 **Perte de données** : on restaure les fichiers critiques à partir des sauvegardes.  
  4.3 **Coordination** : communication rapide avec les collègues pour relancer les services ensemble.  

## 4.1.6 Amélioration continue
1. **vulnérabilités connues**
2. **Suivre les mises a jour de sécurité des services qu'on utilise**
3. **Suivre les nouveautés en cybersécurité pour les points qui nous concernent**
4. **Verification des logs**
5. **Verifier les certificats SSL/TLS**
6. **Tester les backups**
7. **Mettre a jour les règles Fail2ban**
8. **Documentation a jourdu github**
9. **Réunion pour parler des potentielles failles**
