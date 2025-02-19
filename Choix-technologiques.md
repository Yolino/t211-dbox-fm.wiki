# Résumé coaching 2c 
# 1. Backend

Django

## 1.1 Justification du choix 

La technologie que nous avons décidé d'adopter pour le Backend est Django, pour plusieurs raisons. La plus importante est sa puissante capacité d'intégration avec les autres technologies de notre stack. En effet, Django dispose notamment d'un ORM intégré [[2]](https://github.com/Yolino/t211-dbox-fm/wiki/Bibliographie) pour gérer nos bases de données PostgreSQL, d'un outil natif d'authentification, et de la librairie Graphene [[1]](https://github.com/Yolino/t211-dbox-fm/wiki/Bibliographie) permettant de travailler efficacement et rapidement avec GraphQL. Django apporte également de la structure et des conventions, permettant de maintenir notre code rigoureux afin de le porter à échelle.

Django est un des leaders en termes de backend, et sa simplicité d'utilisation nous permet de bénéficier d'une meilleure efficacité dans les étapes du développement. Comparé aux autres technologies côté serveur, nous y avons trouvé une majorité d'avantages, mais il est également important de mentionner quelques inconvénients : 
- Par rapport à ExpressJS, Django rajoute de la complexité car il nécessite d'ajouter un langage de programmation à la stack (car le frontend emploie JavaScript), et dispose également d'une communauté moindre comparée à celle d'Express. Cependant, la philosophie minimaliste d'Express ne convient pas forcément à notre use case, là où Django est un réel avantage en termes d'intégration. La structure que nous amène Django est également un point positif qui nous a écarté d'Express [[4]](https://github.com/Yolino/t211-dbox-fm/wiki/Bibliographie).
- Ruby on Rails aurait également pu nous apporter des avantages, grâce à sa rapidité de développement très intéressante. Cependant, son manque de flexibilité et ses faibles performances nous ont amenés à nous tourner vers Django, qui est une meilleure alternative à ce niveau [[5]](https://github.com/Yolino/t211-dbox-fm/wiki/Bibliographie).

# 2. Backend : base de données

PostgreSQL

## 2.1 Justification du choix
La question de la technologie de stockage de données s'est rapidement posée, et le problème initial fut le choix entre une base de données de type relationnel et une base de données NoSQL.

# 3. Frontend

React

## 3.1 Justification du choix 

Nous avons choisi **React** pour le frontend en raison de sa **flexibilité**, de sa **performance optimisée** grâce au DOM virtuel, et de son **écosystème riche**. React permet de créer des interfaces modulaires avec des composants réutilisables, ce qui est idéal pour une application dynamique comme la nôtre. De plus, React s'intègre parfaitement avec notre backend en Django et GraphQL, permettant une communication fluide via des requêtes API modernes. La communauté massive et la documentation exhaustive de React facilitent également le développement et la résolution de problèmes.

Comparé à **Angular**, React est plus léger et plus adapté à des projets de taille moyenne, évitant la complexité inutile d'un framework complet. **Vue.js** est une alternative simple, mais React offre un écosystème plus mature et une communauté plus large. 
Enfin, bien que **Svelte** soit performant, il est moins établi que React, ce qui rend ce dernier plus fiable pour un projet à long terme. React reste donc le meilleur choix pour notre plateforme de partage de musique.

Cependant, React présente quelques **inconvénients**. Sa courbe d'apprentissage initiale peut être intimidante, notamment à cause de concepts comme le JSX, les hooks et la gestion d'état, qui nécessitent un temps d'adaptation. De plus, React étant une bibliothèque et non un framework complet, il faut souvent recourir à des bibliothèques tierces pour des fonctionnalités avancées (comme le routage avec React Router ou la gestion d'état global avec Redux ou Context API). Cela peut ajouter de la complexité à la configuration initiale du projet. Enfin, bien que React soit performant, une mauvaise gestion des composants ou des rendus inutiles peut entraîner des problèmes de performance dans des applications très complexes.

# 4. API
GraphQL + REST
## 4.1 Justification du choix

# 5. Conteneurisation

Nous avons mis en place des conteneurs Docker pour chaque section (frontend, backend, db) de notre application

## 5.1 Justification du choix
