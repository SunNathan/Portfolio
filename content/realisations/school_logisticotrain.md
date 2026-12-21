---
title: LogisticoTrain
slug: school_logisticotrain
imageSrc: /images/realisations/school_logisticotrain/operateur-rame.png
projectTag: etudes
aiTag: non
images:
  - src: "/images/realisations/school_logisticotrain/landing.png"
    alt: "Connexion à LogisticoTrain"
    caption: "Connexion"
  - src: "/images/realisations/school_logisticotrain/operateur-rame.png"
    alt: "Vue opérateur avec une rame sélectionnée"
    caption: "Vue opérateur"
  - src: "/images/realisations/school_logisticotrain/technicien-rame.png"
    alt: "Vue technicien et tâches de la rame"
    caption: "Vue technicien"
  - src: "/images/realisations/school_logisticotrain/conducteur.png"
    alt: "Choix entrée ou sortie de rame"
    caption: "Vue conducteur"
  - src: "/images/realisations/school_logisticotrain/conducteur-entree.png"
    alt: "Formulaire de demande d'entrée"
    caption: "Demande d'entrée"
---
Code source privé

## Technologies utilisées
- Docker Compose
- Nginx
- React / MobX
- Bootstrap
- Webpack
- Python / Flask
- SQLAlchemy / MariaDB
- MongoDB
- Java / Spring Boot
- WebSocket / STOMP
- RabbitMQ

## Contexte du projet
Dans le cadre d'une SAé de BUT Informatique, nous avons travaillé sur LogisticoTrain, une application de gestion des entrées et sorties de rames dans un dépôt ferroviaire. Le conducteur envoie une demande d'entrée avec les tâches à réaliser, l'opérateur accepte ou rejette la demande et attribue une voie, puis le technicien consulte les tâches de la rame, en ajoute et marque celles qui sont terminées. Un historique des actions est conservé.

Le projet est constitué de plusieurs services : une application web React avec MobX, une API REST Python/Flask connectée à MariaDB et MongoDB, une API temps réel Java/Spring Boot reliée à RabbitMQ par STOMP, et un reverse proxy Nginx. L'ensemble est déployé avec Docker Compose, avec des réseaux séparés par service, des healthchecks et des secrets pour les bases de données.

Une partie du travail a porté sur le déploiement et la sécurité de la stack, avec une séparation des réseaux et une limitation des secrets dans le fichier Compose, en s'inspirant des recommandations de l'ANSSI sur les conteneurs Docker.
