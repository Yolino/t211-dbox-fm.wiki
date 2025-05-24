# Introduction
Nous avons décidé de mettre en place un service de centralisation des logs, ainsi qu'un monitoring basique. Cela nous offre de nombreux avantages, notamment une méthode rapide et efficace de détection et d'analyse des problèmes potentiels, une optimisation du temps de réaction, et des possibilités d'amélioration continue en observant le comportement des utilisateurs.

# Stack
## ELK (ElasticSearch, Logstash, Kibana)
Disposant de peu de connaissances sur les différentes options technologiques disponibles pour notre cas d'utilisation, nous nous sommes rapidement tournés vers notre cours d'administration de systèmes et réseau, recommendant la stack ELK, réputée pour sa robustesse et sa richesse en termes de fonctionnalités. Nous sommes parvenus à intégrer les différents services à notre infrastructure Docker en développement, ainsi qu'en staging. Cependant, lorsque nous avons tenté d'effectuer la mise en production, nous avons dû faire face à de gros problèmes de performances, et ELK, en plus de tourner très difficilement, empiétait sur les performances nécessaires pour l'application même. Nous avons tenté de délocaliser la stack sur un second serveur, mais même seule, les programmes souffraient du manque de performances, et la récupération des logs était très saccadée, voire incomplète. Nous avons donc été contraints d'abandonner ELK, dans la mesure où nous préférions opter pour des technologies plus légères plutôt que d'upgrade le serveur.

## Sentry
Comme conseillé par Mr Ramsamy, nous nous sommes renseignés sur Sentry pour potentiellement se charger du monitoring. Cependant, en lisant la [documentation](https://sentry.io/vs/logging/) et des posts sur des forums, nous étions suspicieux du rôle que Sentry jouerait dans notre application. Notre objectif principal était de centraliser toute l'information afin de pouvoir la lire et la visualiser, alors que Sentry est une solution adaptée pour la gestion d'erreurs/exceptions, mais pas vraiment le logging. Nous avons donc écarté cette option car elle s'écartait de nos intentions pour ce projet. Nous conservons cependant l'éventualité de rajouter Sentry en parallèle d'une solution de logging afin de bénéficier du meilleur des deux mondes.

## LAG (Loki, Alloy, Grafana)
En effectuant des recherches sur une solution légère (en comparaison avec ELK), nous sommes tombés sur l'option de Grafana, réputé pour sa légèreté, mais également sa modernité. En creusant un peu sur le site Grafana Labs, nous avons réussi à constituer une stack entière sous Docker, basée sur leurs logiciels Open Source : 
- Loki : Système d'agrégation de logs, solution de stockage de la stack.
- Alloy : Récupère les logs de l'ensemble des conteneurs, effectue des traitements selon une pipeline customisable, avant de les forwarder vers Loki.
- Grafana : Logiciel de visualisation des données permettant d'effectuer des recherches avancées sur les données contenues dans Loki, ainsi que de générer des visuels permettant un monitoring global de l'application.

# Infrastructure
Nous avons pris la décision d'héberger le système de monitoring sur un second serveur, afin d'améliorer notre résilience face à un crash du serveur exposant l'application. Nous retrouvons donc les conteneurs de base de l'application (nginx, Django, PostgreSQL et Docker Mailserver) sur le serveur principal. Nous y avons également ajouté un conteneur Alloy, qui dispose d'un accès au socket du Docker Engine, afin de récupérer les logs et le statut des healthchecks des différents services. Il est chargé de transférer l'information à Loki, qui se trouve sur le second serveur, accessible par Internet. Étant donné que les communications entre Alloy et Loki ne sont pas chiffrées, nous avons mis en place un VPN WireGuard afin de bénéficier d'un tunnel chiffré pour nos communications.

Sur le VPS de monitoring, Loki et Grafana, également sous forme de conteneurs, communiquent entre eux pour permettre la visualisation des données. Afin d'accéder à l'information de manière efficace et sécurisée, nous avons configuré nginx pour qu'il puisse servir l'interface web de Grafana. Cette interface est protégée par une authentification par mot de passe au niveau de l'application, mais également au niveau du reverse proxy par la vérification d'un certificat TLS client. Seuls les clients disposant d'un certificat signé et approuvé par l'autorité de certification de notre site sont autorisés à accéder à l'endpoint `/grafana`. Cette décision d'employer des certificats clients dans le cadre de notre application est peu commune, mais est justifiée par l'absence de réelle infrastructure réseau nous permettant d'accéder au monitoring de manière sécurisée en filtrant le trafic par IP par exemple (car nos adresses varient sans cesse).

![logging](https://github.com/user-attachments/assets/d28d8c01-e809-4152-873d-d7d5dfd5c824)

# Configuration
## Loki
## Alloy
## Grafana
## Intégration à notre application