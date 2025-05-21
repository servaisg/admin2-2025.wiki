## ***DNSSEC non fonctionnel : oubli de signature de la zone avec inline-signing activé***

### ***Description du bug***
Lors de la configuration de notre serveur DNS avec DNSSEC, nous avons ajouté les directives ```inline-signing yes;``` et ```dnssec-policy default;``` dans notre fichier named.conf, mais nous avons oublié de signer la zone ou de redémarrer correctement le serveur. Cela a entraîné un échec de validation DNSSEC.

### ***Résultat attendu***   
Une commande ```dig +dnssec``` doit retourner les enregistrements RRSIG et ne pas échouer avec une erreur SERVFAIL.

 ***Résultat obtenu***  
La commande ```dig +dnssec l1-8.ephec-ti.be``` renvoie une erreur :
```
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL
...
rcode=SERVFAIL for l1-8.ephec-ti.be
```
![cmd_ZOakjTLw9z](https://github.com/user-attachments/assets/1473bf90-5660-41ee-a8f8-2bd8c1db0328)
![WindowsTerminal_JUUH1OBPWJ](https://github.com/user-attachments/assets/24029ddb-f3bd-4ea7-a11a-62ce31edeffb)


### ***Description du système***  
- VPS Debian 12 avec BIND9

- DNS configuré via Docker

- Fichier de configuration : ```/etc/bind/named.conf```

- Fichier de zone : ```/etc/bind/l1-8.ephec-ti.be.zone```

### ***Schéma simple*** 
```
Client Ubuntu → Wireshark → VPS
```
### ***Fichiers impliqués***
- named.conf

### ***Étapes pour reproduire***
- Configurer ```named.conf``` avec ```inline-signing yes;``` et ```dnssec-policy default;```

- Ne pas signer la zone à l'aide de ```rndc``` ou de ```dnssec-signzone```

- Redémarrer le conteneur Docker

- Depuis une machine externe, exécuter ```dig +dnssec l1-8.ephec-ti.be```
### ***Symptômes collectés***

## ***2. Analyse du problème***
- Commande : ```dig +dnssec l1-8.ephec-ti.be```

- Résultat : erreur SERVFAIL

- Conclusion : DNSSEC échoue car la zone n'est pas signée

- Trace Wireshark :

![Wireshark_EV1zfVAPSR](https://github.com/user-attachments/assets/a6ee116f-5bd2-43fc-8d48-4e40c303495e)

### ***Symptôme 1***
- Commande : ```dig +dnssec l1-8.ephec-ti.be``` depuis 8.8.8.8

- Résultat : SERVFAIL

- Conclusion : la résolution DNSSEC échoue

### Symptôme 2
- Wireshark montre une réponse DNS "Server failure" pour ```l1-8.ephec-ti.be```

- Conclusion : le serveur DNS ne signe pas les réponses car la zone n'est pas signée


## ***3. Explication du problème***
- Bug : Le fichier de zone n'a pas été signé automatiquement (pas de .signed présent), bien que ```inline-signing``` soit activé.

- Explication : Le démon BIND9 n'a pas été redémarré ou la commande ```rndc signing -nsec3param``` n'a pas été exécutée, donc la zone est restée non signée et DNSSEC échoue.
## ***4. Correction du bug***
### ***Étapes de correction :***

1. Ajout des lignes dans ```named.conf``` :
```
zone "l1-8.ephec-ti.be." {
  type master;
  file "/etc/bind/l1-8.ephec-ti.be.zone";
  allow-transfer { none; };
  inline-signing yes;
  dnssec-policy default;
};
```
2. Exécuter :
```
sudo docker restart dns
```
3. Vérifier la génération du fichier ```.signed```
## ***5. Validation***
### ***Procédure de test***
1. Commande : ```dig +dnssec l1-8.ephec-ti.be```

  - Résultat attendu : affichage des enregistrements RRSIG

![cmd_keGwQ0kIec](https://github.com/user-attachments/assets/0990e8a9-8aa1-4c9e-8b99-c3b58868348b)



2. Commande : ```dig @54.36.183.245 l1-8.ephec-ti.be```

  - Résultat attendu : réponse correcte (NOERROR), même avec +dnssec

![WindowsTerminal_4azcIGvVl4](https://github.com/user-attachments/assets/1553ccaa-b733-4baa-b67f-bd7a4617d380)


3. Wireshark : ```filtre dns.qry.name == "l1-8.ephec-ti.be"```

  - Résultat attendu : réponse DNS normale avec réussite

![Wireshark_EdKIV5fai3](https://github.com/user-attachments/assets/17575b60-7c18-44e8-bcdf-f8450f0b287f)

