# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 
- Nous avons utilisé notre VPS principal (même que celui utilisé pour le DNS dans les TP précédents) pour héberger notre service web.

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 
- On a créé un dossier /tp5-web dans notre dépôt pour stocker tous les fichiers de config liés au service web.
```
tp5-web/
├── docker-compose.yml  
├── php.Dockerfile  
├── html/  
│   ├── blog/  
│   │   └── index.html  
│   ├── dyn/  
│   │   ├── ajout.php  
│   │   ├── article.php  
│   │   ├── articles.php  
│   │   ├── index.php  
│   │   └── products.php  
│   └── www/  
│       └── index.html  
├── nginx/  
│   ├── Dockerfile  
│   └── nginx.conf  
```
- html/www/ contient la page statique de notre premier site.
- html/blog/ contient une page statique séparée pour le VirtualHost blog.
- html/dyn/ contient les pages PHP dynamiques de notre projet (ajout.php, article.php, etc.).
- nginx/ contient notre Dockerfile nginx et le fichier de configuration nginx.conf.
- php.Dockerfile permet de créer notre image PHP-FPM.
- docker-compose.yml orchestre tout le projet.
# 1. Configuration de base d'un serveur web

Documentez la première version de votre configuration Web avec : 
- la configuration de base pour le premier site
- le Virtual Hosting
- la configuration des logs. 

Prouvez, via quelques screenshots bien choisis et soigneusement expliqués, le bon fonctionnement de chaque élément.   


# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  


