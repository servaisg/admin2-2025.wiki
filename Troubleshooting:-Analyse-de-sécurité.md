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
**Biens/CIA(Confidentialité/Intégrité/Disponibilité)/Vulnérabilité**
### 4.1.3 Analyse des risques
### 4.1.4 Contre-mesures
### 4.1.5 Gestion des risques résiduels et procédures de détection/réaction/récupération
### 4.1.6 Amélioration continue
