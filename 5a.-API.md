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
Comme mentionné dans nos [choix technologiques](https://github.com/Yolino/t211-dbox-fm/wiki/Choix-technologiques), notre API est hybride et utilise deux technologies différentes : 

- GraphQL : permet la majorité des queries de données sous différents formats selon le cas d'utilisation, et l'intégralité des mutations pour les opérations qui modifient l'état de la base de données

- REST : nous sert pour récupérer les fichiers (audio et images) de manière plus efficace que GraphQL, mais également pour la récupération du programme "radio" par notre station réalisée dans le cadre du [projet d'électronique](https://github.com/Sleeeee/t207-dbox-fm/), étant donné que le Raspberry Pi Pico n'a pas de client GraphQL intégré

## 2a. Documentation de l'API GraphQL

Chaque application possède individuellement son système de query et mutation :
 
### Content
Types

- PublicationType

  - id: ID
  - title: String
  - author: User
  - cover: String (URL de l'image de couverture)
  - tag: Tag
  - description: String
  - view_count: Int
  - vote_count: Int
  - created_at: DateTime
  - visitor_vote: String (Type de vote de l'utilisateur actuel, le cas échéant)

- ViewType

  - id: ID
  - publication: Publication
  - user: User

- VoteType

  - id: ID
  - publication: Publication
  - user: User
  - type: Int

- CommentType

  - id: ID
  - text: String
  - author: User
  - parent: Comment
  - publication: Publication
  - created_at: DateTime

- TagType

  - name: String

Query
- publication(id: Int!)
  - Renvoie une publication unique par son ID.
  - Réponse: PublicationType
  - Erreurs:
    - La publication n'existe pas
    - L'utilisateur n'est pas autorisé à consulter une publication bannie

- publications(count: Int, order_by: String, author: String)
  - Renvoie une liste de publications, avec filtrage optionnel.
  - Paramètres:
    - count: Nombre maximum optionnel de publications à renvoyer
    - order_by: Champ optionnel pour le tri
    - author: Filtre optionnel par nom d'utilisateur de l'auteur

  - Réponse: [PublicationType!]
  - Note: Les publications bannies sont filtrées pour les non-modérateurs

- commentsByPublication(publicationId: Int!)
  - Renvoie tous les commentaires pour une publication spécifique.
  - Réponse: [CommentType!]
  - Note: Les commentaires bannis sont filtrés pour les non-modérateurs

- tags
  - Renvoie tous les tags disponibles.
  - Réponse: [TagType]

Mutation
- create_publication(title: String!, cover: Upload, tag: Int!, description: String!, audio: Upload!)
  - Crée une nouvelle publication.
  - Paramètres:
    - title: Titre de la publication
    - cover: Fichier image de couverture optionnel
    - tag: ID du tag
    - description: Description de la publication
    - audio: Fichier audio
  - Réponse: PublicationType
  - Erreurs:
    - Utilisateur non authentifié
    - Le tag n'existe pas
    - Format d'image invalide
    - Format audio invalide

- update_publication(publication_id: Int!, title: String, cover: Upload, remove_cover: Boolean!, tag: Int, description: String)
  - Met à jour une publication existante.
  - Paramètres:
    - publication_id: ID de la publication à mettre à jour
    - title: Nouveau titre optionnel
    - cover: Nouvelle image de couverture optionnelle
    - remove_cover: Indique s'il faut supprimer la couverture existante
    - tag: ID du nouveau tag optionnel
    - description: Nouvelle description optionnelle
  - Réponse: { success: Boolean }
  - Erreurs:
    - Utilisateur non authentifié
    - La publication n'existe pas
    - L'utilisateur n'est pas propriétaire de la publication
    - La publication est bannie
    - La publication est signalée pour examen
    - Aucun champ spécifié pour la mise à jour
    - Format d'image invalide
    - Le tag n'existe pas

- delete_publication(publication_id: Int!)
  - Supprime une publication.
  - Paramètres:
    - publication_id: ID de la publication à supprimer
  - Réponse: { success: Boolean }
  - Erreurs:
    - Utilisateur non authentifié
    - La publication n'existe pas
    - L'utilisateur n'est pas propriétaire de la publication
    - La publication est bannie
    - La publication est signalée pour examen

- create_view(publication_id: Int!)
  - Enregistre une vue sur une publication.
  - Paramètres:
    - publication_id: ID de la publication
    - Réponse: { view_count: Int }
  - Erreurs:
    - La publication n'existe pas
    - La publication est bannie
  - Note: Nécessite une authentification; ignore les vues en double

- create_vote(publication_id: Int!, type: Int!)
  - Crée un vote sur une publication.
  - Paramètres:
    - publication_id: ID de la publication
    - type: Type de vote (valeurs: -1, 1; le personnel peut utiliser des valeurs plus élevées)
  - Réponse: { vote_count: Int }
  - Erreurs:
    - La publication n'existe pas
    - La publication est bannie
    - Type de vote invalide
  - Note: Nécessite une authentification; ignore les votes en double

- update_vote(publication_id: Int!, type: Int!)
  - Met à jour un vote existant.
  - Paramètres:
    - publication_id: ID de la publication
    - type: Nouveau type de vote (valeurs: -1, 1; le personnel peut utiliser des valeurs plus élevées)
  - Réponse: { vote_count: Int }
  - Erreurs:
    - La publication n'existe pas
    - La publication est bannie
    - Le vote n'existe pas
    - Type de vote invalide
  - Note: Nécessite une authentification

- delete_vote(publication_id: Int!)
  - Supprime un vote.
  - Paramètres:
    - publication_id: ID de la publication
  - Réponse: { vote_count: Int }
  - Erreurs:
    - La publication n'existe pas
    - La publication est bannie
    - Le vote n'existe pas
  - Note: Nécessite une authentification

- create_comment(publication: Int!, parent: Int, text: String!)
  - Crée un commentaire sur une publication.
  - Paramètres:
    - publication: ID de la publication
    - parent: ID optionnel du commentaire parent (pour les réponses)
    - text: Texte du commentaire
  - Réponse: CommentType
  - Erreurs:
    - Utilisateur non authentifié
    - La publication n'existe pas
    - La publication est bannie
    - Le commentaire parent n'existe pas
    - La publication du commentaire parent ne correspond pas
  - Note: Permet des commentaires hiérarchiques grâce au paramètre parent

### Users

Types
- UserType
  - id: ID
  - username: String
  - email: String

- PrivilegesType
  - is_logged_in: Boolean
  - is_moderator: Boolean

- ProfileType
  - user: UserType
  - publications: [PublicationType!]
  - is_self: Boolean (indique si le profil appartient à l'utilisateur authentifié)

Query
- me
  - Renvoie les informations sur les privilèges de l'utilisateur actuel.
  - Réponse: PrivilegesType

- profile(username: String)
  - Renvoie le profil d'un utilisateur.
  - Paramètres:
    - username: Nom d'utilisateur optionnel (utilise l'utilisateur actuel si non spécifié)
  - Réponse: ProfileType
  - Erreurs:
    - Utilisateur non trouvé
    - L'utilisateur n'est pas autorisé à consulter ce profil (utilisateur inactif)

Mutation
- create_user(username: String!, email: String!, password: String!)
  - Crée un nouvel utilisateur.
  - Paramètres:
    - username: Nom d'utilisateur
    - email: Adresse e-mail
    - password: Mot de passe
  - Réponse: { user: UserType }
  - Erreurs:
    - L'utilisateur est déjà authentifié
    - Le nom d'utilisateur est déjà pris
    - L'adresse e-mail est déjà enregistrée
    - Mot de passe invalide

- login_user(username: String!, password: String!)
  - Connecte un utilisateur.
  - Paramètres:
    - username: Nom d'utilisateur
    - password: Mot de passe
  - Réponse: { success: Boolean, user: UserType }
  - Erreurs:
    - L'utilisateur est déjà authentifié
    - Identifiants invalides

- logout_user
  - Déconnecte l'utilisateur actuel.
  - Réponse: { user: UserType }
  - Erreurs:
    - L'utilisateur n'est pas authentifié

- update_username(new_username: String!, password: String!)
  - Met à jour le nom d'utilisateur.
  - Paramètres:
    - new_username: Nouveau nom d'utilisateur
    - password: Mot de passe actuel (pour confirmation)
  - Réponse: { success: Boolean }
  - Erreurs:
    - L'utilisateur n'est pas authentifié
    - Mot de passe incorrect
    - Le nom d'utilisateur est déjà pris

- update_password(current_password: String!, new_password: String!)
  - Met à jour le mot de passe.
  - Paramètres:
    - current_password: Mot de passe actuel
    - new_password: Nouveau mot de passe
  - Réponse: { success: Boolean }
  - Erreurs:
    - L'utilisateur n'est pas authentifié
    - Mot de passe actuel incorrect
    - Les mots de passe sont identiques
    - Nouveau mot de passe invalide

### Live

Types
- SchedulingType
  - id: ID
  - publication: Publication
  - time: DateTime (date et heure de programmation)

Query
- schedule(date: Date)
  - Renvoie la liste des programmations pour une date spécifique.
  - Paramètres:
    -date: Date optionnelle (utilise la date actuelle si non spécifiée)
  - Réponse: [SchedulingType]

Mutation
- create_scheduling(publication_id: Int!, time: DateTime!)
  - Crée une nouvelle programmation.
  - Paramètres:
    - publication_id: ID de la publication à programmer
    - time: Date et heure de la programmation
  - Réponse: { scheduling: SchedulingType }
  - Erreurs:
    - L'utilisateur n'est pas authentifié
    - L'utilisateur n'a pas les permissions requises
    - La date et l'heure sont déjà passées
    - La publication n'existe pas
  - Note: Nécessite la permission "live.add_scheduling"

- delete_scheduling(scheduling_id: Int!)
  - Supprime une programmation existante.
  - Paramètres:
    - scheduling_id: ID de la programmation à supprimer
  - Réponse: { success: Boolean }
  - Erreurs:
    - L'utilisateur n'est pas authentifié
    - L'utilisateur n'a pas les permissions requises
    - La programmation n'existe pas
    - La date et l'heure de la programmation sont déjà passées
  - Note: Nécessite la permission "live.delete_scheduling"

### Moderation

```
L'application de modération n'est pas encore implémentée, étant donné que cette fonctionnalité est de priorité secondaire
```

## 2b. Documentation de l'API REST

- GET /audio/{pk}/
  - Récupère le fichier audio associé à une publication.
  - URL: /audio/{pk}/
  - Paramètres d'URL:
    - pk: ID de la publication (entier)
  - Réponse réussie:
    - Code: 200 OK
    - Contenu: Flux du fichier audio
    - Type de contenu: audio/mpeg
  - Réponses d'erreur:
    - Code: 404 Not Found
      - Contenu: {"detail": "Audio not found"}
      - Condition: La publication avec l'ID spécifié n'existe pas
    - Code: 403 Forbidden
      - Contenu: {"detail": "This Publication has been banned. You can no longer access it"}
      - Condition: La publication a été bannie

- GET /schedule/
  - Récupère la liste complète des programmations.
  - URL: /schedule/
  - Paramètres: Aucun
  - Réponse réussie:
    - Code: 200 OK
    - Contenu: Liste des objets de programmation
    - Format: `[{"id": integer, "publication": integer, "time": datetime}, ...]`


## 3. Outils utilisés pour développer et tester l'API 
- Frontend : Apollo Client est le module utilisé par le client pour envoyer les queries/mutations et traiter leurs réponses
- Backend : Graphene Django est employé du côté serveur pour définir le schéma GraphQL. Dans le cadre du serveur de développement servi par Django, Graphene nous offre un environnement de test du schéma grâce à GraphiQL, disponible en `localhost:8000/graphql`