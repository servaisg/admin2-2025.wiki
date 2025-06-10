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

## 4.1.5 Gestion des risques résiduels et procédures de détection/réaction/récupération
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
