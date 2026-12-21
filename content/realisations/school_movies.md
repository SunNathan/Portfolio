---
title: Analyse de données et modélisation
slug: school_movies
imageSrc: /images/realisations/school_movies/notebook-intro.png
projectTag: etudes
aiTag: non
images:
  - src: "/images/realisations/school_movies/notebook-intro.png"
    alt: "Introduction du notebook Student Performance"
    caption: "Introduction du notebook"
  - src: "/images/realisations/school_movies/notebook-analyse.png"
    alt: "Analyse de Hours_Studied"
    caption: "Analyse des variables"
  - src: "/images/realisations/school_movies/notebook-regression.png"
    alt: "Régression linéaire et présence"
    caption: "Régression linéaire"
  - src: "/images/realisations/school_movies/movies-notebook.png"
    alt: "Notebook d'analyse des films"
    caption: "Notebook films"
  - src: "/images/realisations/school_movies/StudentPerf_c070_0.png"
    alt: "Nuage de points présence et score"
    caption: "Présence et score à l'examen"
  - src: "/images/realisations/school_movies/StudentPerf_c076_0.png"
    alt: "Nuage de points heures d'étude et score"
    caption: "Heures d'étude et score à l'examen"
  - src: "/images/realisations/school_movies/StudentPerf_c081_0.png"
    alt: "Nuage de points scores précédents et score"
    caption: "Scores précédents et score à l'examen"
---
Code source privé

## Technologies utilisées
- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib / Seaborn
- scikit-learn
- TensorFlow / Keras

## Contexte du projet
Dans le cadre d'un module de data science, nous avons travaillé sur deux notebooks d'analyse de données. Le premier, issu du dataset Kaggle StudentPerformanceFactors, étudie les facteurs influençant la réussite scolaire à partir de variables comme les heures d'étude, la présence, l'implication des parents ou les scores précédents.

Le notebook réalise une analyse exploratoire des variables, des visualisations et des régressions linéaires, puis compare plusieurs modèles avec scikit-learn (VotingRegressor, Bagging, GradientBoostingRegressor, Stacking). Il expérimente ensuite des réseaux de neurones avec TensorFlow/Keras et une conversion du problème en classification à 3 puis 5 classes.

Le second notebook, basé sur un dataset de films, explore la relation entre budget et revenus avec pandas et Matplotlib. Les captures présentées ci-dessous sont des extraits des notebooks exécutés.
