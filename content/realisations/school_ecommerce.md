---
title: Site E-commerce Symfony
slug: school_ecommerce
imageSrc: /images/realisations/school_ecommerce/catalogue.png
projectTag: etudes
aiTag: non
images:
  - src: "/images/realisations/school_ecommerce/catalogue.png"
    alt: "Catalogue du site e-commerce"
    caption: "Catalogue"
  - src: "/images/realisations/school_ecommerce/panier.png"
    alt: "Panier du site e-commerce"
    caption: "Panier"
  - src: "/images/realisations/school_ecommerce/admin-livres.png"
    alt: "Administration des livres"
    caption: "Administration des livres"
  - src: "/images/realisations/school_ecommerce/admin-musiques.png"
    alt: "Administration des musiques"
    caption: "Administration des musiques"
---
Code source privé

## Technologies utilisées
- Symfony 6.4
- PHP 8.1+
- Twig
- Doctrine ORM
- SQLite
- JavaScript / jQuery
- API Deezer

## Contexte du projet
Dans le cadre d'une SAé de BUT Informatique, nous avons développé un site e-commerce en PHP avec Symfony. Le catalogue regroupe des livres et des albums de musique, avec une page de recherche, des fiches produits et un panier stocké en session.

Le back-office permet d'ajouter, de modifier et de supprimer les livres et les musiques. Pour les albums, l'application s'appuie sur l'API Deezer pour récupérer les pistes et leur extrait audio, puis les lit directement dans la page grâce à jPlayer. L'interface reprend un thème de type WooCommerce et l'ensemble de l'application est construite avec l'architecture Symfony, Twig et Doctrine.
