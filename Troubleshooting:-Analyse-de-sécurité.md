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
## 🧮 4.1.3 – Analyse des risques

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure proposée                                                  |
|-------------------------------|-------------|--------|-----------------------|---------------------------------------------------------------------------|
| Attaque DDoS                 | Faible      | Moyen  | Faible                | Reverse proxy, limite de requêtes (rate limiting), Cloudflare éventuel   |
| Brute force SSH              | Moyenne     | Fort   | Élevé                | Port non standard, fail2ban, désactiver root login, authentification par clé |
| Spoofing DNS                 | Moyenne     | Fort   | Élevé                | DNSSEC activé, fichiers de zone en lecture seule, vérification DNS       |
| Vol de données               | Moyenne     | Fort   | Élevé                | Droits restreints, base de données sécurisée, pas de credentials en clair |
| Injection de code malveillant| Moyenne     | Moyen  | Moyen                | Filtrage des inputs, mises à jour régulières, sécurité PHP/Web           |
| Vol de session utilisateur   | Moyenne     | Fort   | Élevé                | HTTPS obligatoire, tokens sécurisés, expiration des sessions             |
| Interception de mails        | Faible      | Fort   | Moyen                | SMTP avec TLS, DKIM, SPF, DMARC                                          |
| Perte de confiance (réputation)| Moyenne   | Fort   | Élevé                | Monitoring, réponse rapide aux incidents, transparence responsable       |


### 4.1.4 Contre-mesures
### 4.1.5 Gestion des risques résiduels et procédures de détection/réaction/récupération
### 4.1.6 Amélioration continue
