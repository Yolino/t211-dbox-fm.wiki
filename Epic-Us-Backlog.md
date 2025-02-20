# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Visiteur : Ce rôle permet de consulter l'application web.

* Utilisateurs connectés : Ce rôle permet de pouvoir rajouter des publications sur l'application web à partir d'un compte propre à l'utilisateur. Il peut évidement consulter comme le visiteur l'application web.

* Modérateur : Ce rôle consiste à pouvoir gérer la modération de l'application web. Le modérateur possède les mêmes accès que les autres utilisateurs mais avec la capacité de gérer les publications des ceux-ci.

* Administrateur : Ce rôle est le plus haut de la chaine hiérarchique, il possède les permissions des autres types d'utilisateurs. L'administrateur peut, en plus, gérer les groupes de modérateur en leur donnant ce rôle ou en leur enlevant. 

# 2. EPICs

Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)

* Gestion des utilisateurs:

Cette épic couvre toutes les fonctionnalités liées à l’inscription, l’authentification et la gestion des profils des utilisateurs. 

* Gestion des songs:

Cette épic concerne la gestion des fichiers audio uploadés par les utilisateurs connectés. L’objectif est de permettre aux utilisateurs de partager du contenu sonore de manière fluide et intuitive.

* Interactions sociales:

Cette épic englobe les fonctionnalités permettant aux utilisateurs d’interagir avec le contenus d'autres utilisateurs via des likes, des commentaires et des notifications.

* Modération:

Cette épic concerne la gestion des contenus signalés et la suppression des éléments non conformes aux conditions d'utilisations. Elle garantit la qualité et la sécurité des publications.

# 3. User Stories

| Code Unique | Nom                                                                                                                                                                                                                                                       | Description                                                                                                                                                                                                                                              | Critère d'acceptation | Complexité/Durée estimé |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|-------------------------|
| V-2         | En tant que visiteur, je veux pouvoir me connecter à un compte existant ou en créer un, afin de disposer des services de la webapp                                                                                                                        | Un visiteur du site web a la possibilité de se connecter à un compte utilisateur si celui-ci en possède déjà une grâce à un bouton "Log in". Si celui-ci ne possède pas encore de compte, il est en capacité d'en créer une grâce à un bouton "Sign in". | [A méditer]            | [A méditer]              |
| V-0         | En tant que visiteur, je veux pouvoir écouter les fichiers audio disponibles                                                                                                                                                                              | Un visiteur a les autorisations nécessaires pour cliquer et lancer un fichier audio sur le site web, il peut donc accéder au site web ainsi que voir les publications des autres utilisateurs.                                                           | [A méditer]            | [A méditer]              |
| V-1         | En tant que visiteur, je veux pouvoir partager une musique à d’autres visiteurs afin d’échanger mes découvertes avec mes pairs.                                                                                                                           | Un visiteur possède les autorisations nécessaires pour pouvoir partager le lien d'une publication grâce à un bouton type "Share".                                                                                                                        | [A méditer]            | [A méditer]              |
|             | L’utilisateur connecté dispose des mêmes droits que le visiteur en plus de la liste ci-dessous                                                                                                                                                            |                                                                                                                                                                                                                                                          |                       |                         |
| U-4         | En tant qu’utilisateur connecté, je souhaite recevoir des notifications dans l’application afin de connaître les nouveautés.                                                                                                                              | Un utilisateur connecté peut choisir dans les paramètres de son compte de recevoir des notifications qui seront accessibles depuis un onglet consacré aux notifications.                                                                                 | [A méditer]            | [A méditer]              |
| U-5         | En tant qu’utilisateur, je peux signaler un contenu qui me semble inapproprié afin de prévenir la modération qu’un utilisateur ne respecte pas les conditions d’utilisation.                                                                              | Un utilisateur connecté a la possibilité, à partir d'un bouton prévu à cet effet, de signaler une publication. Ce signalement sera relayé à la modération dans le cas où la publication aurait été signalée par de multiples utilisateurs.               | [A méditer]            | [A méditer]              |
| U-0         | En tant qu'utilisateur connecté, je veux pouvoir publier un fichier audio (et indiquer ses renseignements) afin que d'autres utilisateurs connectés ou non puissent l'écouter                                                                             | Un utilisateur connecté a la possibilité, à partir de son compte, de publier un fichier audio local pour que celui-ci soit disponible à tous. Ceux-ci pourront être supprimés par la modération s'ils sont inappropriés.                                 | [A méditer]            | [A méditer]              |
| U-1         | En tant qu'utilisateur connecté, je veux pouvoir vote et downvote un son afin d'influencer la popularité des audios                                                                                                                                       | Un utilisateur connecté a la possibilité d'"Upvote" et "Downvote" une application à la manière du site "Reddit". Ces boutons auront un rôle de "Like" et "Dislike" et impacteront directement le placement d'une publication.                            | [A méditer]            | [A méditer]              |
| U-2         | En tant qu’utilisateur connecté, je veux pouvoir commenter un son afin d’informer le créateur et les autres utilisateurs de mon avis                                                                                                                      | Un utilisateur a la possibilité de laisser un commentaire en dessous d'une publication visible par tout autre utilisateur. Ceux pourront être supprimés par la modération s'ils sont inappropriés.                                                       | [A méditer]            | [A méditer]              |
| U-3         | En tant qu’utilisateur connecté, je veux pouvoir disposer de statistiques me concernant (nombre d’écoutes reçues par exemple)                                                                                                                             | Un utilisateur a la possibilité d'accéder à ses statistiques personnelles par rapport à ses publications, dans un onglet prévu à cet effet. Celui-ci contiendra par exemple le nombre d'écoutes reçues au total                                          | [A méditer]            | [A méditer]              |
|             | Le modérateur dispose des mêmes droits que l’utilisateur connecté en plus de la liste ci-dessous                                                                                                                                                          |                                                                                                                                                                                                                                                          |                       |                         |
| M-0         | En tant que modérateur je veux pouvoir supprimer un contenu qui ne respecterait pas les Conditions d’Utilisations (C.U.) afin d’avoir une application qui respecte autrui sans avoir de contenu choquant.                                                 | Un modérateur a la possibilité de supprimer du contenu qui n'est pas en accord avec les C.U. que ce soient signalé par d'autres utilisateurs ou directement trouvé par un modérateur.                                                                    | [A méditer]            | [A méditer]              |
| M-1         | En tant que modérateur, je veux pouvoir avoir accès à un portail où je peux gérer les stats tels que le nombre de like, commentaires potentiellement vus, à l’aide de graph,… afin de pouvoir avoir une vue globale ou précise en fonction de paramètres. | Un modérateur a la possibilité d'accéder à un onglet dédié à des statistiques en temps "réel" grâce à un lien prévu à cet effet.                                                                                                                         | [A méditer]            | [A méditer]              |

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

[Lien du backlog](https://github.com/users/Yolino/projects/2/)

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté