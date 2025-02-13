## Introduction
Toutes les sections de l'application sont isolées dans des conteneurs Docker, ce qui implique notamment que les packages sont installés directement sur le conteneur et non sur la machine hôte, assurant la cohérence de l'application peu importe le système hôte.

## Installation de Docker et Docker Compose
Si ce n'est pas déjà fait, il est nécessaire d'installer le [Docker Engine](https://docs.docker.com/engine/install/) et [Docker Compose](https://docs.docker.com/compose/install/linux/#install-using-the-repository). Il existe également une alternative en interface graphique, [Docker Desktop](https://docs.docker.com/desktop/).

## Aperçu des fichiers liés à Docker
### Dockerfiles
Les fichiers de type `Dockerfile` permettent de décrire les actions nécessaires pour créer l'image d'un conteneur (un peu comme le rapport entre un code source et son fichier compilé). En voici un exemple pour notre front-end en Angular :
```
FROM node:lts-alpine AS build
WORKDIR /usr/src/app

COPY package.json package-lock.json ./
RUN npm install -g @angular/cli
RUN npm clean-install
COPY . .

EXPOSE 4200
CMD ["ng", "serve", "--host", "0.0.0.0"]
```
Dans cet exemple, on constate que le conteneur se base sur une image Alpine Linux configurée pour une utilisation de NodeJS. Après avoir spécifié le répertoire courant, on copie deux fichiers indiquant toutes les dépendances du projet. Il est ensuite nécessaire d'installer l'interface en ligne de commande d'Angular (`ng serve`), ainsi que les packages employés par notre application, via `npm` (Node Package Manager), qui lui, ira consulter les fichiers `package.json` et `package-lock.json`. Le conteneur est ensuite destiné à exposé son port 4200 (serveur web de développement Angular), et à déployer les pages web.

### Compose
Le fichier `compose.yaml` permet d'orchestrer le lancement de nos différents conteneurs beaucoup plus simplement. Voici un simple exemple : 
```
services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    volumes:
      - ./frontend:/usr/src/app
      - /usr/src/app/node_modules
    ports: "4200:4200"
```
Pour `frontend`, ce fichier indique l'emplacement logique du conteneur ainsi que le nom de son dockerfile. Il est aussi important de noter qu'au lancement du Docker, les dossiers `./frontend` (hôte) et `/usr/src/app` (conteneur) vont être reliés, permettant à ce dernier de disposer du code source de l'application. La ligne suivante indique que les packages installés resteront isolés au sein du conteneur sans être installés sur la machine hôte. Le fichier indique également que le port 4200 du conteneur sera mappé au port 4200 de l'hôte, rendant l'application disponible en `http://localhost:4200`.

## Utilisation
Voici les étapes nécessaires afin de créer et démarrer les conteneurs de l'application : 
- Télécharger la dernière version du code source si besoin, via `git clone` ou `git pull` et se déplacer dans le répertoire avec `cd`
- S'assurer que le daemon Docker tourne : `sudo systemctl status docker` devrait indiquer `running`, sinon il est nécessaire d'exécuter `sudo systemctl start docker` (une fois) ou `sudo systemctl enable docker` (au démarrage de la machine)
- Exécuter la commande `sudo docker compose up`. De nouvelles images de conteneurs devraient être automatiquement créées si le code a subi des modifications, et les conteneurs vont être démarrés. Note : l'option `--build` peut forcer l'image a être recréée
- L'application devrait maintenant être fonctionnelle, et toutes les modifications dans votre repository local mettront à jour les conteneurs