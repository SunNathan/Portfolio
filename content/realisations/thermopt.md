---
title: Application "ThermOpt"
slug: thermopt
imageSrc: /images/realisations/thermopt/dashboard.png
projectTag: personnelles
aiTag: oui
images:
  - src: "/images/realisations/thermopt/dashboard.png"
    alt: "Tableau de bord ThermOpt"
    caption: "Tableau de bord"
  - src: "/images/realisations/thermopt/config.png"
    alt: "Configuration des pièces"
    caption: "Configuration"
  - src: "/images/realisations/thermopt/history.png"
    alt: "Historique et modèles"
    caption: "Historique"
---
[Voir le code sur GitHub](https://github.com/SunNathan/thermopt)

## Technologies utilisées
- Python
- Home Assistant
- MQTT
- aiohttp
- Jinja2
- NumPy
- Docker
- pytest

## Contexte du projet
ThermOpt est un projet personnel en cours (POC) développé pour un usage domestique. C'est une application Home Assistant qui supervise des radiateurs pilotés en fil pilote et publie ses entités via MQTT discovery.

L'application lit la température, la puissance et l'ordre en cours de chaque pièce, puis applique des garde-fous de confort : plancher de confort, hors-gel absolu, détection de fenêtre ouverte, respect d'un réglage manuel et vérification d'effet. Elle intègre un modèle thermique RC 2R2C et un optimiseur MPC, mais l'optimisation tarifaire reste en observation par défaut. Toute la configuration se fait depuis une interface web intégrée, sans fichier YAML.

Le projet est accompagné de tests unitaires sur les garde-fous, le modèle, le tarif et l'interface web. Il est distribué sous forme d'application Home Assistant installable depuis le dépôt.
