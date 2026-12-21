---
title: Application de gestion de notes
slug: school_gestion_notes
imageSrc: /images/realisations/school_gestion_notes/students.png
projectTag: etudes
aiTag: non
images:
  - src: "/images/realisations/school_gestion_notes/login.png"
    alt: "Connexion à l'application de gestion de notes"
    caption: "Connexion"
  - src: "/images/realisations/school_gestion_notes/students.png"
    alt: "Liste des étudiants"
    caption: "Étudiants"
  - src: "/images/realisations/school_gestion_notes/courses.png"
    alt: "Gestion des cours"
    caption: "Cours"
  - src: "/images/realisations/school_gestion_notes/grades.png"
    alt: "Liste des notes"
    caption: "Notes"
---
[Voir le code de l'API sur GitHub](https://github.com/Sunnathan-School/r5-08-projet-gestion-notes-backend)

## Technologies utilisées
- React
- TypeScript
- Vite
- Tailwind CSS
- Node.js / Express
- PostgreSQL
- JWT
- Swagger
- PDFKit
- Jest

## Contexte du projet
Dans le cadre d'une SAé de BUT Informatique, nous avons développé une application de gestion des notes pour l'IUT de Laval. L'API REST permet aux professeurs de s'authentifier avec un jeton JWT, de gérer les étudiants, les cours et les notes, de générer des relevés de notes au format PDF et de consulter des statistiques par étudiant ou par cours. Elle est documentée avec Swagger.

Une interface React et TypeScript complète l'API pour la saisie et la consultation des données : liste des étudiants, détail d'un étudiant, gestion des cours, notes et statistiques. Le backend est disponible dans un dépôt public, tandis que le frontend se trouve dans un dépôt privé.
