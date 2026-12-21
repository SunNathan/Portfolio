---
title: Application Android Quizzy
slug: school_quizzy
imageSrc: /images/realisations/school_quizzy/home.png
projectTag: etudes
aiTag: non
images:
  - src: "/images/realisations/school_quizzy/home.png"
    alt: "Écran d'accueil de Quizzy"
    caption: "Accueil"
  - src: "/images/realisations/school_quizzy/list.png"
    alt: "Liste des quiz"
    caption: "Liste des quiz"
  - src: "/images/realisations/school_quizzy/create-quiz.png"
    alt: "Création d'un quiz"
    caption: "Création d'un quiz"
  - src: "/images/realisations/school_quizzy/edit-quiz.png"
    alt: "Modification d'un quiz et ajout de questions"
    caption: "Ajout de questions"
  - src: "/images/realisations/school_quizzy/study.png"
    alt: "Choix du quiz et du mode de révision"
    caption: "Choix du mode de révision"
  - src: "/images/realisations/school_quizzy/play.png"
    alt: "Question en mode Challenge"
    caption: "Question"
  - src: "/images/realisations/school_quizzy/result.png"
    alt: "Résultat du quiz"
    caption: "Résultat"
---
[Voir le code sur GitHub](https://github.com/Sunnathan-School/App_Android_Quizzy)

## Technologies utilisées
- Java
- Android SDK
- Gradle
- Material Components
- AppCompat
- Stockage local Android

## Contexte du projet
Dans le cadre d'un projet Android de BUT Informatique, nous avons développé une application de révision par quiz. L'application permet de créer, modifier et supprimer des listes de quiz, puis d'ajouter des questions avec une ou plusieurs bonnes réponses et des propositions fausses séparées par des points-virgules.

Différents modes de révision sont disponibles : Classique, Challenge avec système de points et Contre la montre. L'utilisateur peut également activer l'ordre aléatoire des questions. Pendant une partie, les propositions sont mélangées, le temps passé sur chaque question est mesuré, et un écran de fin affiche le score, la moyenne de temps par question et le détail des réponses.

Les données sont stockées localement sur l'appareil par sérialisation Java, sans serveur ni base de données externe. Les captures ont été réalisées sur un émulateur Android.
