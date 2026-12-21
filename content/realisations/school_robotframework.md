---
title: Automatisation de tests avec Robot Framework
slug: school_robotframework
imageSrc: /images/realisations/school_robotframework/report.png
projectTag: etudes
aiTag: non
images:
  - src: "/images/realisations/school_robotframework/report.png"
    alt: "Rapport Robot Framework"
    caption: "Rapport d'exécution"
  - src: "/images/realisations/school_robotframework/log.png"
    alt: "Journal d'exécution Robot Framework"
    caption: "Journal détaillé"
---
Code source privé

## Technologies utilisées
- Robot Framework
- SeleniumLibrary
- DataDriver
- FakerLibrary
- CSVLibrary
- ExcelLibrary
- RPA Framework / PDF

## Contexte du projet
Dans le cadre d'un module d'automatisation de la chaîne de production, nous avons réalisé plusieurs scénarios de tests automatisés avec Robot Framework. Le projet principal couvre le parcours utilisateur du site DemoWebShop : inscription et connexion, modification d'un compte, mot de passe oublié, recherche d'articles et processus d'achat complet.

Des tests paramétrés s'appuient sur DataDriver pour lire des jeux de données CSV et Excel, tandis que d'autres scénarios génèrent des données aléatoires dans un fichier CSV ou un fichier Excel. Une partie du projet concerne également l'automatisation de tâches RPA, avec le tri de CV PDF selon un critère et l'envoi d'un rapport par mail.

Les rapports et journaux présentés correspondent à l'exécution des scénarios de génération de données, réalisée dans un environnement isolé.
