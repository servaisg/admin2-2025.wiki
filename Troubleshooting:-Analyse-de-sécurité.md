## 4.1 Gestion de la sécurité informatique:
![AnalyseSécu drawio (1)](https://github.com/user-attachments/assets/63bfb700-e311-40c0-b272-f77807676b07)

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
| **Bien**                     | **Aspect concerné (CIA)** | **Vulnérabilités**                                                                 | **Menaces**                                                                 |
|-----------------------------|----------------------------|-------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| Serveur VPS                 | Disponibilité              | Accès root possible, failles système, overload CPU ou stockage                     | Déni de service (DoS), compromission totale du serveur                      |
| Accès SSH                   | Confidentialité            | Port exposé, brute force possible, mauvaise gestion des clés                       | Intrusion par force brute, vol d'identifiants                               |
| Zone DNS                    | Intégrité                  | Mauvaise configuration, absence de signature DNSSEC, fichiers modifiables          | Spoofing DNS, redirection vers des sites malveillants                       |
| Base de données             | Confidentialité / Intégrité | Mauvaise authentification, injection SQL, mot de passe root par défaut            | Vol de données, altération des contenus                                     |
| Code source sites web       | Intégrité                  | Vulnérabilités dans le code PHP, plugins non sécurisés                             | Injection de code malveillant, site defacé                                 |
| Service web (Nginx/PHP)     | Disponibilité              | Pas de rate limiting, faille XSS/CSRF possibles                                    | Attaque DDoS, vol de session, escalade de privilège                        |
| Comptes utilisateurs        | Confidentialité            | Mot de passe faible ou non chiffré, aucun 2FA                                      | Usurpation d’identité, fuite d’informations                                |
| Mails envoyés/reçus         | Confidentialité            | SMTP sans TLS, pas de chiffrement contenu                                          | Interception de mails, hameçonnage                                          |
| Réputation de l’organisation| Tous                       | Mauvais logs, absence de détection d’intrusion                                     | Perte de confiance des utilisateurs, sanctions externes (Blacklists, etc.) |

### 4.1.3 Analyse des risques

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure proposée                                                  |
|-------------------------------|-------------|--------|-----------------------|---------------------------------------------------------------------------|
| Attaque DDoS                 | Faible      | Moyen  | Faible                | Reverse proxy, limite de requête                                        |
| Brute force SSH              | Moyenne     | Fort   | Élevé                | Port non standard, fail2ban                                              |
| Spoofing DNS                 | Moyenne     | Fort   | Élevé                | DNSSEC activé, fichiers de zone en lecture seule                         |
| Vol de données               | Moyenne     | Fort   | Élevé                | Droits restreints, base de données sécurisée                             |
| Injection de code malveillant| Moyenne     | Moyen  | Moyen                | Mises à jour régulières, sécurité PHP/Web           |
| Vol de session utilisateur   | Moyenne     | Fort   | Élevé                | HTTPS obligatoire, tokens sécurisés, expiration des sessions             |
| Interception de mails        | Faible      | Fort   | Moyen                | SMTP avec TLS, DKIM, SPF, DMARC                                          |
| Perte de confiance           | Moyenne   | Fort   | Élevé                  | Monitoring, réponse rapide aux incidents, transparence                   |


### 4.1.4 Contre-mesures
**Contre-mesures humaines**  
- mots de passe forts  
- utilisateur non-root  
- clé SSH  
- gestion des secrets  
  
**Contre-mesures physiques**  
- fournisseur professionnel  
- données critiques  

**Contre-mesures techniques**
- Pare-feu UFW
- DNSSEC
- mail sécurisé
- HTTPS activé
- Fail2ban
- Logs surveillés
- volumes Docker

### 4.1.5 Gestion des risques résiduels et procédures de détection/réaction/récupération
1. Réaction aux incidents  
  1.1 **RPO**: 1 jours (pour les backups)  
  1.2 **RTO**: 4 à 6 heures (restaurer une sauvegarde)  
  1.3 **Backups**: pour les fichiers critiques  
  1.4 **Alertes**: Fail2ban envoie des mails si il y a tentative d'intrusion  
  1.5 **Documentation d'urgence**: README pour décrire les étapes de restauration  

2. Détection
  2.1 **Fail2ban**: pour détecter et bloquer les attaques SSH  
  2.2 **logs** : surveiller les logs  
  2.3 **DNS**: surveiller grace a des commandes  
3. Réaction  
  3.1 Fermeture temporair des ports  
  3.2 Verifier les conteneurs  
  3.3 Changer le MDP  
  3.4 Arrêt des services concernés  
  3.5 Backups des fichiers  
  3.6 redéploiement du conteneur  
4. Récupération  
  4.1 VPS inacessible: restauration sur un VPS Alternatif  
  4.2 Perte de donnée: Utiliser les backups  
  4.3 Parler avec les collègues pour une reprise rapide  
### 4.1.6 Amélioration continue
1. **vulnérabilités connues**
2. **Suivre les mises a jour de sécurité des services qu'on utilise**
3. **Suivre les nouveautés en cybersécurité pour les points qui nous concernent**
4. **Verification des logs**
5. **Verifier les certificats SSL/TLS**
6. **Tester les backups**
7. **Mettre a jour les règles Fail2ban**
8. **Documentation a jourdu github**
9. **Réunion pour parler des potentielles failles**
