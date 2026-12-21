---
title: SimagicFix
slug: simagicfix
imageSrc: /images/realisations/simagicfix/banner.png
projectTag: personnelles
aiTag: oui
images:
  - src: "/images/realisations/simagicfix/banner.png"
    alt: "Bannière SimagicFix"
    caption: "Bannière"
  - src: "/images/realisations/simagicfix/icon.png"
    alt: "Icône SimagicFix"
    caption: "Icône de l'application"
---
[Voir le code sur GitHub](https://github.com/SunNathan/SimMagicFix)

## Technologies utilisées
- C++
- CMake
- vcpkg
- MinHook
- nlohmann/json
- API Windows

## Contexte du projet
SimagicFix est un utilitaire Windows qui corrige l'affichage de la télémétrie de Le Mans Ultimate sur SimPro Manager 2.1.8 avec un volant Simagic FX Pro.

L'application lit les valeurs TC, TC Cut, ABS, Motor Map, SoC et ARB avant/arrière dans la mémoire partagée du jeu, puis les écrit dans le processus de SimPro via une DLL injectée uniquement dans SimPro. Le processus du jeu n'est pas modifié et ses fichiers restent inchangés.

SimagicFix propose une interface avec icône dans la zone de notification, l'installation et la désinstallation de l'outil, l'activation du démarrage automatique et l'accès aux journaux. Les réglages sont conservés dans un fichier d'état restauré au lancement.
