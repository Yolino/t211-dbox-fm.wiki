# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API
En terme d'API, nous avons porté notre choix sur GraphQL et REST.

Notre choix de deux API est réfléchi par leurs utilisations et intégrations différentes.

REST nous sert à gérer la partie fichier audio car plus compliqué pour la mise en place de celle ci sur GraphQL.

GraphQL nous a séduit par sa modularité (le fait que l'on puisse sélectionner la data que l'on vise).

Nous utilisons même plus précisément Graphene qui est une intégration de GraphQL dans Django, notre Backend.
## 2. Documentation de l'API
_Lien vers la doc, ou directement la documentation_
[Graphene](https://docs.graphene-python.org/projects/django/en/latest/)

## 3. Outils utilisés pour développer et tester l'API 