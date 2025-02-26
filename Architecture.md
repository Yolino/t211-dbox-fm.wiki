# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

Ci-dessous se trouve la structure de notre back-end Django. On y retrouve le Dockerfile ainsi que le script `entrypoint.sh` exécuté au lancement du conteneur, le fichier `manage.py` pour la gestion du projet Django, et `requirements.txt` indiquant nos dépendances. On y trouve également le dossier `backend/` contenant la configuration du framework, avec les réglages, routes, ... Les deux dossiers restants, `content` et `moderation`, sont des apps Django, qui ont été séparées pour assurer la modularité du projet global. Ils contiennent notamment des modèles de structures de données ainsi que leur schéma GraphQL, exposant ces modèles pour les requêtes du front-end.
```
backend
├── Dockerfile
├── entrypoint.sh
├── manage.py
├── requirements.txt
├── backend
│   ├── asgi.py
│   ├── __init__.py
│   ├── schema.py
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
├── content
│   ├── admin.py
│   ├── apps.py
│   ├── __init__.py
│   ├── models.py
│   ├── schema.py
│   ├── tests.py
│   └── views.py
├── moderation
│   ├── admin.py
│   ├── apps.py
│   ├── __init__.py
│   ├── models.py
│   ├── schema.py
│   ├── tests.py
└── └── views.py
```

## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données
![Dev 3 (1)](https://github.com/user-attachments/assets/8fefa5ab-00ee-4745-9db4-9b3c8bb40d4f)
[Schémas EA / Relationnel de la DB]
[Texte expliquant les diagrammes et justifiant les choix de conception]

## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

```
├── Dockerfile
├── package-lock.json
├── package.json
├── tsconfig.json
├── public
│   ├── favicon.ico
│   ├── index.html
│   ├── logo192.png
│   ├── logo512.png
│   ├── manifest.json
│   └── robots.txt
├── src
│   ├── apolloClient.ts
│   ├── App.test.tsx
│   ├── App.tsx
│   ├── backup-App.tsx
│   ├── declaration.d.ts
│   ├── index.tsx
│   ├── logo.svg
│   ├── react-app-env.d.ts
│   ├── reportWebVitals.ts
│   ├── setupTests.ts
│   ├── components/
│   ├── images/
│   ├── music/
│   └── styles/
└── node_modules/
```

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

