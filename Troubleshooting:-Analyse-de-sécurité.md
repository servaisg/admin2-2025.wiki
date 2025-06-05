## 4.1 Gestion de la sécurité informatique:
![AnalyseSécu drawio](https://github.com/user-attachments/assets/b98feda3-8418-410e-9005-dd49f68a75be)
#### Explication Du schéma:
Voici le schéma représentant l'infrastrucuture réseau:
1. Accès SSH via le port 2222
2. VPS Publique avec come adresse ip 54.36.183.245
3. Pare-feu UFW
4. Docker permet de lancées les ervice suivant:
  4.1 Service DNS 
  4.2 Service Mail
  4.3 Service Web
### 4.1.1 Identifications des biens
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

### 4.1.2 Vulnérabilités et menaces
**Biens/CIA(Confidentialité/Intégrité/Disponibilité)/Vulnérabilité/Menaces**
**Serveur VPS** (Disponibilté): Accès root possible, faille dans le systeme --> DDOS
**Accès SSH** (Confidentialité): Brute force, Port exposé --> Brute Force
**Zone DNS** (Intégrité): Mauvaise config, absence DNSSEC --> Spoofing DNS
**Base de données** (Confidentialité / Intégrité): Mauvaise authentification --> Vole de données
**Code source sites web** (Intégrité): Vulnérabilités dans le code PHP, plugins non sécurisés -->Injection de code Malveillant
**Service web** (Disponibilité): pas de rate limit --> DD0S, vol session
**Mails envoyés/reçus** (Confidentialité): pas de chiffrement contenu --> Interception de mails
**Réputation de l’organisation** (Tous):  détection d'intrusion, mauvais logs --> Perte de confiance
### 4.1.3 Analyse des risques
| # | Menace                                          | Probabilité | Impact | Estimation du risque | Contre-mesure proposée                                      |
|---|--------------------------------------------------|-------------|--------|-----------------------|--------------------------------------------------------------|
| 1 | Accès SSH non autorisé (brute force)            | Moyenne     | Fort   | Élevé                | Port non standard, mot de passe fort, Fail2ban, clé SSH     |
| 2 | Spoofing DNS / zone corrompue                   | Moyenne     | Fort   | Élevé                | Activation DNSSEC, permissions restreintes sur fichiers     |
| 3 | Fuite de mails sensibles                        | Faible      | Fort   | Moyen                | SMTP sécurisé (TLS), SPF, DKIM, DMARC                       |
| 4 | Injection SQL sur le site web                   | Moyenne     | Moyen  | Moyen                | Validation des entrées, préparation des requêtes            |
| 5 | Perte de données (erreur humaine ou panne VPS)  | Moyenne     | Fort   | Élevé                | Sauvegarde automatique hors VPS, réplication éventuelle     |
| 6 | Site web indisponible (DoS)                     | Faible      | Moyen  | Faible               | Reverse proxy, limitation de requêtes (rate limit)          |
| 7 | Défacement ou altération de site                | Moyenne     | Moyen  | Moyen                | Mise à jour régulière, droits d’écriture restreints         |
| 8 | Usurpation de comptes utilisateurs              | Moyenne     | Fort   | Élevé                | Hash des mots de passe, mot de passe fort, logs & alertes   |
| 9 | Perte de réputation suite à faille publique     | Moyenne     | Fort   | Élevé                | Surveillance des logs, publication responsable, patch rapide|


### 4.1.4 Contre-mesures
### 4.1.5 Gestion des risques résiduels et procédures de détection/réaction/récupération
### 4.1.6 Amélioration continue
