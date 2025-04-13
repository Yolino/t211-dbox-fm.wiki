# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```

## 1. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Le serveur choisi est un des VPS fourni pour le cours d'administration système et réseaux II. Le VPS possède un coeur virtuel, 20 Go de stockage, hébergé chez OVH.

## 2. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

Le projet a une branche de développement et une branche de production. Lors de la mise en production, on compile premièrement les fichiers React, avant de figer les conteneurs, pour enfin push les dockers sur Docker Hub et les récupérer sur le VPS. Pour lancer le projet, il suffit de changer l'image utilisée par le Docker Compose et de faire un ``docker compose up --build``.

## 4. Automatisation (CI/CD)

### 4.1 Passage en production
Nous avons réfléchi au sujet d'automatiser la mise en production directement sur le VPS. Cependant, étant donné l'importance de la procédure, des conséquences dûes à des erreurs (mise hors ligne du site par exemple), comparées à la simplicité d'exécution amenée par la conteneurisation, notre décision finale fut de passer du staging à la production manuellement.

### 4.2 Génération de certificats SSL/TLS
Nous avons mis en oeuvre un système de génération automatisée de certificats Let's Encrypt via Certbot, et plus particulièrement sa version Docker. Pour cela, nous avons configurés deux bind mounts, disponible dans le dossier `./certbot`, reliés au conteneur `nginx` (en read-only pour récupérer et servir les certificats), et au conteneur `certbot` (en read-write pour générer les certificats et les placer sur le File System de l'hôte).