# TP7 : Sécurisation du service mail

Noms des auteurs :  Aurélien Lannoye et Fabian Mone Canadell
Date de réalisation : 11/04/2025

# Introduction
Dans ce TP, nous avons mis en place un serveur mail sécurisé en utilisant Docker Mailserver. Le but est de garantir la confidentialité (via TLS), l’authenticité (SPF, DKIM, DMARC), et la protection contre le spam (SpamAssassin). Nous avons testé notre configuration avec des outils comme MXToolbox et DKIM Validator.
# Environnement de travail et organisation
Notre serveur mail est hébergé sur le même VPS que les autres services (web et DNS).
L’arborescence de notre projet mail est la suivante :  
```arduino
mailserver
├── compose.yaml
├── mailserver.env
└── docker-data
    └── dms
        ├── config
        ├── mail-data
        ├── mail-state
        └── mail-logs
```
Le nom de domaine utilisé est l1-8.ephec-ti.be, et le serveur mail est accessible à l’adresse mail.l1-8.ephec-ti.be.

Documentez brièvement la répartition de vos services sur les différents VPS, et notamment le service mail.  
 
# 1.  Mise en place du service mail

- ***Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.***
***Étapes principales :***  
- Installation de l’image ```docker-mailserver```

- Configuration de ```compose.yaml``` avec les bons ports

- Configuration du fichier ```mailserver.env``` 

- Ajout des utilisateurs dans ```postfix-accounts.cf```

- Ajout du routage dans ```postfix-virtual.cf```

- Lancement du conteneur avec ```docker compose up -d```

Génération de la clé DKIM via :
```
docker exec -it mailserver setup config dkim
```

    
- ***Indiquez les tests effectués pour vérifier le bon fonctionnement du service mail, sous forme d'une procédure de validation.***    
***Procédure de validation :***  
1. Test de réception :

  - Envoi d’un mail depuis Gmail → user1@l1-8.ephec-ti.be

  - Réception confirmée dans Roundcube/Thunderbird

2. Test d’envoi :

  - Envoi de mail depuis user1@l1-8.ephec-ti.be → Gmail

  - Vérification de l’arrivée sans erreur ni spam

3. Analyse MXToolbox :

  - Recherche de mail.l1-8.ephec-ti.be

  - Vérification : ports ouverts, enregistrements MX, SPF, DKIM, DMARC OK

- ***Montrez le résultat de cette première évaluation du service mail avec MXToolbox.***
     
![chrome_SlHVapqLOR](https://github.com/user-attachments/assets/fcca8f8e-3a35-43c6-acb3-8aef15c4bd91)

![chrome_Glhka0wDJs](https://github.com/user-attachments/assets/06a862f9-95db-43e5-8fb3-d94e3fde929d)

![chrome_oCZmB8iYTQ](https://github.com/user-attachments/assets/01919440-f4b3-4805-92af-1c601317c07a)

![chrome_fiAJFyaqc1](https://github.com/user-attachments/assets/b66d4023-0bbd-4a53-bea3-7c855bc7ad3d)

![chrome_7JIHT1y1TX](https://github.com/user-attachments/assets/448b5761-e13d-4829-a76a-0990d0768504)

![chrome_0UqciXSKtw](https://github.com/user-attachments/assets/f8ab2905-9107-4585-89aa-bc5168a8fa48)

![chrome_pJ2KM1lTPL](https://github.com/user-attachments/assets/a29476e3-c309-4fb8-8d3c-b5b6cfe7eede)


### Réponses aux questions

1. ***Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB?***  
Les utilisateurs sont définis dans un fichier ```postfix-accounts.cf``` au format ```µuser@domain|motdepassecrypté```. Il ne s’agit donc pas d’utilisateurs Unix.       
2. ***Quel est le format de mailbox utilisé?***     
Le format utilisé est Maildir, comme spécifié dans ```DOVECOT_MAILBOX_FORMAT=maildir```.  


# 2. Sécurisation du service mail


## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- ***Indiquez et analyser les ports ouverts pour le chiffrement du mail***   
- ***Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.***    
	- ***Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?***  
	- ***Même question pour la réception.*** 
***Vérification des ports ouverts avec :***  
```
docker ps
sudo netstat -tulpn | grep LISTEN
```
***Résultat :***  
Les ports suivants sont bien actifs, ce qui confirme que le chiffrement TLS est en place :  

- ***Port 25***  : SMTP avec STARTTLS

- ***Port 465*** : SMTP avec TLS implicite

- ***Port 587*** : SMTP avec STARTTLS

- ***Port 993*** : IMAP avec TLS implicite
![cmd_ViWiskh96T](https://github.com/user-attachments/assets/b1e28f62-c7ba-4b49-94ee-9e3707d04614)
Wireshark: 
- **Port 587** : la capture montre une phase en clair (`STARTTLS`), suivie d’un chiffrement TLS (paquet "Client Hello").
- **Port 993** : le chiffrement TLS commence dès le premier paquet (TLS implicite), aucune commande IMAP n'est visible en clair.

Cela confirme que le chiffrement TLS est bien en place pour l'envoi et la réception des emails.

![Wireshark_86D6dzdMlP](https://github.com/user-attachments/assets/6d85f8a0-8cc7-44cc-9c5d-4cd4d27e5ecc)

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

***Documentez et commentez le résultat MXToolbox de cette étape.***
- MX : mail.l1-8.ephec-ti.be

- A : 54.36.183.245

- PTR : Résout bien vers le FQDN 
    
![chrome_pJ2KM1lTPL](https://github.com/user-attachments/assets/b85afd33-707c-458c-960e-dfdce7cbf84a)

Les enregistrements sont bien alignés. L’adresse IP publique 54.36.183.245 correspond bien à l’enregistrement A de mail.l1-8.ephec-ti.be, et la résolution inverse PTR fonctionne également, ce qui est essentiel pour la réputation du serveur mail.
### 2.2.2. SPF

- ***Documentez et commentez le résultat MXToolbox de cette étape.***  

![image](https://github.com/user-attachments/assets/e85efd56-d679-41fb-8c83-86fa8c1429c2)

- mx : seuls les serveurs listés dans les enregistrements MX sont autorisés à envoyer des mails.  
Ce record protège efficacement contre l'usurpation d’identité (spoofing). Il est simple et strict, ce qui est recommandé.
- ```-all``` : tous les autres sont rejetés.
- ***Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.***   

![image](https://github.com/user-attachments/assets/ec563acc-e857-4f4d-80e1-6d373373ec2b)

![image](https://github.com/user-attachments/assets/fc175d34-6210-49ed-9ef7-0a1bc06f2648)

Le mail a bien été recu comme on peut voir sur les screen ci-dessus.

### 2.2.3. DKIM

- ***Documentez brièvement les étapes de mise en place du DKIM.*** 
1. Activer DKIM dans le conteneur docker-mailserver :

- Dans le fichier mailserver.env, s'assurer que la ligne ENABLE_DKIM=1 est bien présente.

- Exemple 
```
ENABLE_DKIM=1 
``` 
2. Lancer ou redémarrer le conteneur :
```
docker compose restart mailserver
```
3. Les clés publiques/privées DKIM sont générées automatiquement dans :

```
./docker-data/dkim/...
```
4. Copier la clé publique DKIM depuis les fichiers générés (exemple default._domainkey.l1-8.ephec-ti.be.txt) et la coller dans un enregistrement DNS TXT :

- Nom : default._domainkey.l1-8.ephec-ti.be

- Type : TXT

- Valeur : v=DKIM1; k=rsa; p=MIIBIjANB...
- ***Validez cette configuration en montrant un en-tête de mail***

![thunderbird_90FsVdJaAD](https://github.com/user-attachments/assets/5c8a193b-ee19-45b7-8ebb-6d25e67b6e55)

Dans Thunderbird, on voit bien dans les messages envoyés que l'email a été envoyé depuis user1@l1-8.ephec-ti.be vers l’adresse générée par DKIMValidator : o2yewku1uuqn2k@dkimvalidator.com.  
- ***Montrez et commentez le résultat de l'analyse DKIM Validator.***
   
![image](https://github.com/user-attachments/assets/d3f150d2-d58e-418e-95b7-1551d0f9af6b)

On voit bien dans le message retourné par DKIMValidator que l’en-tête DKIM-Signature est présent.
La signature DKIM est correctement ajoutée aux mails sortants, et les outils de validation confirment son bon fonctionnement.
### 2.2.4. DMARC


- ***Documentez brièvement la mise en place du DMARC et commentez le résultat MXToolbox obtenu.***    
Pour configurer DMARC, un enregistrement DNS de type TXT a été ajouté dans la zone DNS du domaine l1-8.ephec-ti.be.
Voici un exemple
```
_dmarc.l1-8.ephec-ti.be IN TXT "v=DMARC1; p=quarantine; rua=mailto:admin@l1-8.ephec-ti.be"
```
- v=DMARC1 → version du protocole

- p=quarantine → les mails non conformes sont placés en quarantaine

- rua= → adresse où les rapports agrégés sont envoyés


![chrome_pOz97Tke4f](https://github.com/user-attachments/assets/873f72d9-ae87-44c9-8c61-430af20a12c9)
- DMARC Record found

- The record is valid

- All external domains are giving permission to send them DMARC reports

- DMARC Quarantine/Reject policy enabled
Le domaine est protégé contre l’usurpation d’identité (spoofing), et le système de rapport est actif pour surveiller d’éventuelles anomalies.
- ***Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?***    
![chrome_Uypc8X7Tzm](https://github.com/user-attachments/assets/42e4a8c6-0acb-477f-8853-f48b1a15d153)
Le score SpamAssassin n’a pas été explicitement fourni dans les captures, mais on peut en tirer quelques infos indirectes :

- Le mail n’est pas parti en spam
- DKIM, SPF, et DMARC sont valides
## 2.3. Filtrage du spam

- ***Documentez brièvement l'activation et la configuration de SpamAssassin.***    
Le filtrage antispam a été activé via la variable ```ENABLE_SPAMASSASSIN=1``` dans le fichier ```mailserver.env```. Ce système est renforcé par les options suivantes :

- ```SPAMASSASSIN_SPAM_TO_INBOX=1``` : les mails considérés comme spam sont tout de même livrés, pour pouvoir les visualiser facilement.

- ```MOVE_SPAM_TO_JUNK=1``` : les spams sont automatiquement déplacés dans le dossier Junk.

- ```SA_TAG, SA_TAG2 et SA_KILL``` permettent d’ajouter des entêtes ou de marquer les mails selon leur score de spam.

Ce système est complété par Amavis, activé avec ```ENABLE_AMAVIS=1```, qui permet d’interfacer SpamAssassin au serveur de mail.
- ***Validez son fonctionnement via la réception d'un email valide***

![image](https://github.com/user-attachments/assets/7d13a7c5-5442-468e-9592-6ec460912a89)

Un mail classique a été envoyé depuis une adresse externe (Outlook EPHEC). Le message est bien arrivé dans la boîte de réception et n’a pas été marqué comme spam, preuve que le filtrage ne bloque pas les mails légitimes.  
- ***Validez son fonctionnement via la réception d'un email suspect***  

![image](https://github.com/user-attachments/assets/36aba141-2827-41ff-9f0a-bca3916bdf69)

Un mail de test avec des caractéristiques typiques de spam a été reçu, et celui-ci a bien été détecté comme spam par SpamAssassin.
# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  