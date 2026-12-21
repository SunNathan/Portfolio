---
title: Résolution de donjons par graphes
slug: school_donjon
imageSrc: /images/realisations/school_donjon/donjon1.png
projectTag: etudes
aiTag: non
images:
  - src: "/images/realisations/school_donjon/donjon1.png"
    alt: "Graphe du donjon 1 et chemin BFS"
    caption: "Graphe du premier donjon"
  - src: "/images/realisations/school_donjon/execution.png"
    alt: "Résultats BFS sur les donjons"
    caption: "Exécution sur les trois premiers donjons"
---
Code source privé

## Technologies utilisées
- Java
- Programmation orientée objet
- Graphes
- BFS
- A*

## Contexte du projet
Dans le cadre d'une SAé de BUT Informatique, nous avons développé une application Java pour résoudre des donjons représentés sous forme de graphes. Les salles sont modélisées par des nœuds avec leurs coordonnées et leurs directions, puis le donjon est transformé en graphe pour rechercher le plus court chemin entre une salle de départ et une salle d'arrivée.

Le projet comprend plusieurs scénarios de donjons définis dans le code ou chargés depuis des fichiers texte. La résolution par BFS est opérationnelle et renvoie la suite de directions à suivre. Le dépôt contient également les bases d'une résolution par A* avec une heuristique de Manhattan, dont l'implémentation n'est pas finalisée.
