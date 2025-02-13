# CAHIER DES CHARGES

**Projet** : Plateforme de partage de musique et de sons (inspirée de SoundCloud)

**Client** : Équipe de développement 

**Groupe** : Nathan Colson, Justin Stas, Tiago Carmo Silveirinha, Arnaud Vandermeulen, Matheo Hertmans

**Date** : 06/02/2025

---

## 1. Présentation du Client

Le projet est porté par une équipe d'étudiants en développement informatique qui souhaitent créer une plateforme de partage de musique et de sons. Cette plateforme permettra aux utilisateurs de publier, écouter, liker et interagir avec des contenus audio, tout en intégrant un système de modération pour garantir la qualité et la conformité des publications.

---

## 2. Présentation du Projet

Le projet consiste à développer une plateforme web inspirée de SoundCloud, où les utilisateurs pourront :

- Publier des sons ou des musiques.
- Écouter les sons partagés par d'autres utilisateurs.
- Interagir avec les contenus (likes, commentaires, abonnements).
- Recevoir des notifications lorsqu'un utilisateur suivi publie un nouveau son.
- Signaler des contenus inappropriés pour modération.

La plateforme sera composée d'un **frontend** en Angular avec Tailwind CSS pour l'interface utilisateur, et d'un **backend** en Node.js avec Express pour la gestion des données et des fonctionnalités. Une base de données sera utilisée pour stocker les informations des utilisateurs, les sons, les likes, les abonnements et les signalements.

---

## 3. Parties Prenantes

Les personnes impliquées dans la création de la plateforme :

- **Équipe de développement** : [Vos noms et rôles].
- **Utilisateurs finaux** :
  - Utilisateurs standards : Peuvent publier, écouter, liker, commenter et s'abonner.
  - Modérateurs : Peuvent vérifier et supprimer les sons signalés.
- **Client** : [Si applicable, sinon supprimer cette ligne].

---

## 4. Objectif du Projet

L'objectif est de créer une plateforme web interactive et conviviale permettant aux utilisateurs de partager et de découvrir des sons et des musiques. La plateforme doit offrir une expérience utilisateur fluide, avec des fonctionnalités sociales (likes, commentaires, abonnements) et un système de modération pour garantir la qualité des contenus.

---

## 5. Profils des Utilisateurs

La plateforme sera utilisée par :

1. **Utilisateurs standards** :
   - Peuvent créer un compte, se connecter et publier des sons.
   - Peuvent écouter, liker, commenter et s'abonner à d'autres utilisateurs.
   - Peuvent signaler des contenus inappropriés.

2. **Modérateurs** :
   - Peuvent consulter les signalements et vérifier les sons.
   - Peuvent supprimer les contenus non conformes.

3. **Administrateurs** :
   - Peuvent gérer les utilisateurs, les rôles et les paramètres de la plateforme.

---

## 6. Architecture Technique

### Frontend :
- **Framework** : React.js et Next.js
- **Styling** : Tailwind CSS
- **Fonctionnalités** :
  - Interface utilisateur responsive et moderne.
  - Pages principales : Accueil, Profil, Découverte, Upload, Notifications.
  - Interactions utilisateur : Likes, commentaires, abonnements.

### Backend :
- **Framework** : GraphQL et Node.js
- **Base de données** : PostgreSQL
- **Fonctionnalités** :
  - Gestion des utilisateurs (authentification, autorisation).
  - Gestion des sons (upload, écoute, suppression).
  - Gestion des interactions (likes, commentaires, abonnements).
  - Gestion des signalements et modération.

### Base de données :
- **Utilisateurs** : Informations des utilisateurs (nom, email, mot de passe, abonnements, etc.).
- **Sons** : Fichiers audio, métadonnées (titre, description, tags, etc.).
- **Interactions** : Likes, commentaires, signalements.
- **Notifications** : Notifications pour les nouveaux sons des abonnements.

---

## 7. Demandes Fonctionnelles

### 1. Gestion des Utilisateurs
- **Inscription et Connexion** : Les utilisateurs peuvent créer un compte et se connecter.
- **Profil Utilisateur** : Chaque utilisateur a un profil public avec ses sons, ses abonnements et ses abonnés.
- **Abonnements** : Les utilisateurs peuvent s'abonner à d'autres utilisateurs et recevoir des notifications.

### 2. Gestion des Sons
- **Upload de Sons** : Les utilisateurs peuvent uploader des fichiers audio avec un titre, une description et des tags.
- **Écoute de Sons** : Les utilisateurs peuvent écouter les sons partagés sur la plateforme.
- **Recherche et Découverte** : Les utilisateurs peuvent rechercher des sons par titre, tag ou utilisateur.

### 3. Interactions Sociales
- **Likes** : Les utilisateurs peuvent liker des sons.
- **Commentaires** : Les utilisateurs peuvent commenter les sons.
- **Signalements** : Les utilisateurs peuvent signaler des sons inappropriés.

### 4. Modération
- **Signalements** : Les modérateurs peuvent consulter les sons signalés.
- **Suppression** : Les modérateurs peuvent supprimer les sons non conformes.

### 5. Notifications
- **Notifications en Temps Réel** : Les utilisateurs reçoivent des notifications lorsqu'un utilisateur suivi publie un nouveau son.

---

## 8. Demandes Non Fonctionnelles

### 1. Performance
- La plateforme doit être rapide et réactive, même avec un grand nombre d'utilisateurs et de sons.

### 2. Sécurité
- Les données des utilisateurs doivent être sécurisées (mot de passe hashé, HTTPS).
- Les fichiers audio doivent être stockés de manière sécurisée.

### 3. Évolutivité
- La plateforme doit être conçue pour permettre l'ajout de nouvelles fonctionnalités à l'avenir.

### 4. Compatibilité
- La plateforme doit être compatible avec les navigateurs modernes (Chrome, Firefox, Safari, Edge).

---

## 9. Contraintes Techniques

- **Frontend** : Angular + Tailwind CSS.
- **Backend** : Node.js + Express.
- **Base de données** : [À définir : PostgreSQL ou MongoDB].
- **Hébergement** : [À définir : Heroku, Vercel, ou autre].
- **Stockage des fichiers** : [À définir : AWS S3, Cloudinary, ou stockage local].

---

## 10. Planification du Projet

### Phase 1 : Développement du MVP (2 mois)
- Semaine 1-2 : Conception de l'architecture et des maquettes.
- Semaine 3-4 : Développement du backend (gestion des utilisateurs et des sons).
- Semaine 5-6 : Développement du frontend (pages principales et interactions).
- Semaine 7-8 : Intégration et tests.

### Phase 2 : Ajout des Fonctionnalités Avancées (1 mois)
- Semaine 9 : Ajout des notifications et de la modération.
- Semaine 10 : Optimisation des performances et tests utilisateurs.

### Phase 3 : Déploiement et Maintenance (1 mois)
- Semaine 11 : Déploiement sur un serveur.
- Semaine 12 : Correction des bugs et améliorations.

---

## 11. Minimum Viable Product (MVP)

Le MVP inclut les fonctionnalités essentielles suivantes :
- Inscription et connexion des utilisateurs.
- Upload et écoute de sons.
- Likes et commentaires.
- Signalement des sons.
- Notifications pour les nouveaux sons des abonnements.

---

## 12. Budget

Le budget est à définir en fonction des ressources disponibles. Les coûts potentiels incluent :
- Hébergement et stockage des fichiers.
- Nom de domaine.
- Outils de développement (si nécessaire).

---

## 13. Suivi et Maintenance

- **Suivi** : Réunions hebdomadaires pour suivre l'avancement du projet.
- **Maintenance** : Correction des bugs et améliorations après le déploiement.

---

Ce cahier des charges a été généré par DeepSeek pour ensuite être relu et modifier par nous 