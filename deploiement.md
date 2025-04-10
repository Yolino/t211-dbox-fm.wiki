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

Le serveur choisi est le VPS de Nathan Colson fourni pour le cours d'administration système et réseaux II. Le VPS possède un coeur virtuel, 20 Go de stockage, fournis par OVH.

## 2. Choix du serveur d'hébergement

[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

Le serveur est fourni par l'EPHEC pour le cours d'administration système et réseaux II et est accessible pour le cours de Développement Web III.

## 3. Technique de déploiement

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]

Le projet a une branche de développement et une branche de production. Lors de la mise en production, on fige les dockers et on compile les fichiers React, ensuite, on push les dockers sur Dockerhub pour ensuite les récupérer sur le VPS. Pour lancer le projet, il suffit de changer l'image utilisée par le composant et de faire un ``docker compose up --build``.

## 4. Automatisation (CI/CD)


