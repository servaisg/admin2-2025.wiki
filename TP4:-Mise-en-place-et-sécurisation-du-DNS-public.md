# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  Aurélien Lannoye et Fabian Mone Canadell   
Date de réalisation : 03/04/2025

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**
Sur notre VPS, on a créé une arborescence claire pour notre projet DNS.  
Quelle sera votre hiérarchie de répertoires? 
```
~/bind-config/
├── named.conf
├── l1-8.ephec-ti.be.zone
├── keys/
├── logs/
``` 

**Votre repository Github et son Wiki**
On a créé un dépôt GitHub pour versionner nos fichiers (zone, conf) et documenter tout sur le Wiki.

Quelle structure allez-vous donner au repository et au wiki ? 
```bind-config/``` : contient les fichiers de configuration.

```docs/``` : pour les captures d’écran ou fichiers de documentation.

Wiki : chaque étape du TP y est détaillée avec explications + screenshots si nécessaire. 

**Méthode de configuration**
On a choisi la méthode suivante :

- On modifie les fichiers named.conf et .zone sur le VPS via SSH.
- Ensuite, on les monte dans le container Bind9 via Docker.
- Quand la config est prête, on fige tout dans une image Docker personnalisée avec un Dockerfile.

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

l1-8.ephec-ti.be
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions. 
Pour tester le container de base, j’ai lancé la commande suivante :

```
docker run -d --name=dns -p 53:53/udp -p 53:53/tcp internetsystemsconsortium/bind9:9.18
```
Ensuite, j’ai utilisé cette commande pour tester s’il répondait bien :

```
dig @localhost www.google.com 
```
Le container répondait bien à la requête DNS vers ```www.google.com```.
### Conclusion : 
Le serveur Bind lancé avec l’image par défaut agit comme un résolveur DNS récursif, ce qui n’est pas ce qu’on veut.
Nous, on veut un serveur autoritaire, donc on va devoir modifier la configuration pour désactiver la récursion et ne répondre que pour notre propre zone (```l1-8.ephec-ti.be```)
### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 
```recursion no;``` pour interdire au serveur de faire des requêtes DNS récursives. Ça veut dire qu’il ne va répondre qu’aux requêtes sur sa propre zone, et ne va pas aller chercher des réponses ailleurs. C’est plus sécurisé car ça empêche d’utiliser notre serveur comme proxy DNS  
```allow-query { any; };``` dans le named.conf, ce qui autorise n’importe qui à faire des requêtes sur notre zone.  
```allow-query-cache { none; };``` on désactive la mise en cache des requêtes DNS, ce qui est logique car on veut juste servir notre propre zone.  
- Pourquoi interdit-on la récursion ?   
Parce que notre serveur DNS ne sert qu’à répondre pour notre domaine (l1-8.ephec-ti.be). Si on laisse la récursion, des gens pourraient utiliser notre serveur comme relais pour faire du spam DNS ou des attaques DDoS. Donc on bloque ça pour éviter les abus.
- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  
Non, on ne configure pas de zone inverse ici car elle ne nous appartient pas. Elle est liée à l’adresse IP publique de notre VPS, qui est à OVH. On ne peut pas gérer cette zone nous-mêmes.

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  
- Voici notre named.conf :
```
options {
  directory "/var/cache/bind";
  version "not currently available";
  allow-query { any; };
  allow-query-cache { none; };
  recursion no;
};

zone "l1-8.ephec-ti.be" {
  type master;
  file "/etc/bind/l1-8.zone";
  allow-transfer { none; };
  inline-signing yes;
  dnssec-policy default;
};
```
- Et notre fichier de zone l1-8.zone :
```
$TTL 86400
@   IN  SOA ns.l1-8.ephec-ti.be. root.l1-8.ephec-ti.be. (
        2025032504  ; Serial
        14400        ; Refresh
        3600         ; Retry
        604800       ; Expire
        86400        ; Minimum TTL
)

@     IN NS ns.l1-8.ephec-ti.be.
ns    IN A 54.36.183.245
www   IN A 54.36.183.245
blog  IN CNAME www.l1-8.ephec-ti.be.
```
Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
```
named-checkconf /bind-config/named.conf
named-checkzone l1-8.ephec-ti.be /bind-config/l1-8.zone
```
Nous avons utilisé les outils `named-checkconf` et `named-checkzone` pour valider la syntaxe des fichiers. Ces tests garantissent que la configuration ne contient pas d’erreurs de forme :
![cmd_7teX5EBlEr](https://github.com/user-attachments/assets/1f088dae-64da-4b16-9554-da8a3956dbda)
Puis nous avons testé si notre serveur répond bien aux requêtes avec :  
```dig @localhost www.l1-8.ephec-ti.be```  
![cmd_JlprLZ4Jmx](https://github.com/user-attachments/assets/b26ae61c-968f-4d67-893d-ac885a462408)
Le serveur renvoie bien l’adresse IP définie dans notre zone DNS, preuve qu’il fonctionne comme serveur autoritaire.  

Conclusion:  
- La validation syntaxique avec named-checkconf et named-checkzone permet de s’assurer que les fichiers sont valides mais ne suffit pas.

- La validation avec dig permet de tester le comportement réel du serveur et de vérifier qu’il répond bien aux requêtes.
- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ? 
Les commandes ne retournent pas d’erreurs → nos fichiers sont corrects. 
- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
On lance notre container avec la commande ```named -g``` pour que les logs s’affichent directement dans le terminal. Sinon on peut utiliser ```docker logs``` si on a bien modifié le CMD dans notre Dockerfile.
## 1.2.3. Construction d'une image pour votre serveur autoritaire
Pour rendre notre configuration plus propre et éviter de devoir remonter les fichiers à chaque lancement, on a construit notre propre image Docker à partir de l’image officielle bind9.  
- Documentez votre Dockerfile. 
```
FROM internetsystemsconsortium/bind9:9.18
ADD named.conf /etc/bind/named.conf
ADD l1-8.ephec-ti.be.zone /etc/bind/l1-8.ephec-ti.be.zone
RUN chown -R bind:bind /etc/bind/
CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```
- Comment avez-vous validé votre image ? 
On a construit l’image avec :
```
docker build -t bind-l1-8 .
```
Puis on a lancé notre container avec cette image :
```
docker run -d --name dns-auth \
  -p 53:53/udp \
  -p 53:53/tcp \
  bind-l1-8
```
Ensuite on a testé avec dig :
```
dig @localhost www.l1-8.ephec-ti.be
```
On a bien eu une réponse contenant l’IP de ```www.l1-8.ephec-ti.be```, donc notre serveur fonctionne comme serveur autoritaire.
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente  
Pour permettre à la zone parente ephec-ti.be de rediriger les requêtes vers notre serveur de noms, nous avons dû envoyer deux enregistrements (Resource Records) à nos professeurs :
```
l1-8.ephec-ti.be.   IN NS   ns.l1-8.ephec-ti.be.
ns.l1-8.ephec-ti.be. IN A    54.36.183.245
```
- Montrez via des screenshots que la délégation fonctionne.  
![image](https://github.com/user-attachments/assets/79653a2d-8e8d-465d-90a8-8f9fe99c614e)## 1.4. Validation du serveur autoritaire
![image](https://github.com/user-attachments/assets/07346a96-2e65-4ada-a92c-93f5a890a5a9)

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster
![image](https://github.com/user-attachments/assets/f8a2db22-9def-4fc1-8fe8-40410a4a66ee)
![image](https://github.com/user-attachments/assets/e72e4064-b9ed-44a9-a759-23cd27372ab4)

- Expliquez avec vos mots ce que signifie chaque test
1. Connectivité
Zonemaster regarde si les serveurs DNS sont dans des réseaux différents (AS) et avec des adresses IP différentes.
J’ai eu un avertissement car j’ai qu’un seul serveur, donc pas de diversité.
Mais pour un petit projet comme le nôtre, ce n’est pas grave.
2. DNSSEC
Ça vérifie si ma zone est sécurisée avec DNSSEC.
J’ai un warning car ma zone est bien signée (avec les clés et signatures), mais le record DS n’a pas été ajouté dans la zone parente (OVH ne le permet pas).
Du coup, la chaîne de confiance est incomplète, mais tout le reste est bien configuré : mes signatures, mes clés, etc.
3. Délégation
Ici, on me dit qu’il faut au moins deux serveurs DNS, mais moi j’en ai qu’un seul.
C’est recommandé d’en avoir deux pour que ça reste accessible même si un tombe en panne.
Mais encore une fois, pour ce TP, un seul serveur suffit.

- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 
1. J’ai qu’un seul serveur de noms  
Zonemaster m’indique que j’ai pas le nombre minimum de serveurs DNS (il en faut au moins deux normalement).
Dans mon cas j’en ai qu’un seul, donc si jamais il tombe, ma zone devient indisponible.
Pour améliorer ça, je pourrais ajouter un deuxième serveur sur un autre VPS ou machine si j’ai le temps.

2. Pas de record DS dans la zone parente  
J’ai bien activé DNSSEC dans ma zone, mais Zonemaster me signale qu’il n’y a pas de record DS dans la zone parente (ephec-ti.be).
En fait, c’est normal car on peut pas ajouter de record DS dans la zone parente vu qu’on dépend de OVH et que c’est bloqué pour nous.
Du coup, même si le DNSSEC est bien actif, la chaîne de confiance est considérée comme incomplète.

## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées

J'ai ajouté les deux lignes suivantes dans mon fichier de zone pour activer DNSSEC : 
```
inline-signing yes;
dnssec-policy default;
``` 
Ensuite, j'ai utilisé la commande suivante pour générer les clés DNSSEC :
```
dnssec-keygen -a RSASHA1 -b 2048 -n ZONE <your-zone>
```
Une fois les clés générées, j'ai redémarré mon serveur DNS pour appliquer la configuration DNSSEC.

- Après redémarrage de votre serveur, quels changements observez-vous?
- Une fois le serveur redémarré, j'ai pu observer que les signatures RRSIG étaient ajoutées à chaque record de ma zone.

- La validation DNSSEC était bien active et les enregistrements étaient correctement signés. J'ai vérifié en utilisant des outils comme ```dig``` pour m'assurer que tout était bien configuré. 
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
Pour garantir la validité de la clé publique, j'ai dû créer un record DS (Delegation Signer) pour l'envoyer à la zone parente (ephec-ti.be).
- Génération du record DS :
Après avoir généré mes clés DNSSEC (KSK), j'ai utilisé l'outil dnssec-dsfromkey pour générer le record DS. La commande était :
```
dnssec-dsfromkey -2 Kl1-8.ephec-ti.be.+008+35167.key
```
- Reproduisez ici votre record DS.
```
l1-8.ephec-ti.be. IN DS 35167 8 2 036B4C93AF0E5C711D9016FB0A6EEBCB2EF6E6DF7F87780732BB9F79E87E03A4
``` 

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 
![image](https://github.com/user-attachments/assets/9a725abc-b5d9-4d02-b890-88bef9a31546)
La signature DNSSEC est bien générée sur notre zone (RRSIG visible), mais la validation complète ne fonctionne pas car :

- Il manque le record DS dans la zone parente ephec-ti.be, empêchant une validation complète par les résolveurs.

- Ce comportement est attendu, car notre professeure a demandé uniquement de générer le record DS, sans l'ajouter à la zone parente 
En résumé, la signature fonctionne, mais la chaîne de confiance n'est pas complète, ce qui empêche l'apparition du flag ```ad``` dans ```dig```.

![image](https://github.com/user-attachments/assets/c9128e61-df00-4cd1-8b1f-8a45e7a3bd29)
- DNSViz : Le test a confirmé que la chaîne de confiance était correcte jusqu'à ma zone, mais il y avait un avertissement pour l'absence du record DS dans la zone parente.
![image](https://github.com/user-attachments/assets/085db64d-e279-4390-9791-80cb0901a6bb)
- DNSSEC Analyzer : La validation a montré que la signature DNSSEC était correctement appliquée à la zone, mais il manquait le record DS dans la zone parente, ce qui a été expliqué dans le rapport.
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  
Dans le fichier named.conf, la directive suivante permet de contrôler si le résolveur BIND valide ou non les signatures DNSSEC :
```dnssec-validation auto;```
Cette ligne signifie que BIND va automatiquement utiliser les clés publiques des zones racines (root hints) pour valider les signatures DNSSEC des zones qu’il interroge.
- Vérification de la validation DNSSEC dans Bind9 :   
Pour vérifier la validation DNSSEC, on peut utiliser : 
```dig +dnssec www.l1-8.ephec-ti.be```
Si le flag ad apparaît dans la section flags, cela signifie que la signature DNSSEC a été validée avec succès par le résolveur.
Dans notre cas, ce flag est absent, ce qui montre que la validation DNSSEC n’est pas complète, probablement parce que le record DS n’a pas été ajouté dans la zone parente ephec-ti.be.
# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  