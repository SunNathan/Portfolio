---
title: InfraDriver
slug: infradriver
imageSrc: /images/realisations/infradriver/site.png
projectTag: personnelles
aiTag: oui
images:
  - src: "/images/realisations/infradriver/site.png"
    alt: "Site InfraDriver"
    caption: "Site de présentation"
  - src: "/images/realisations/infradriver/docs.png"
    alt: "Documentation InfraDriver"
    caption: "Documentation"
  - src: "/images/realisations/infradriver/login.png"
    alt: "Connexion InfraDriver"
    caption: "Connexion"
  - src: "/images/realisations/infradriver/dashboard.png"
    alt: "Console InfraDriver"
    caption: "Console"
  - src: "/images/realisations/infradriver/status.png"
    alt: "Supervision des serveurs"
    caption: "Supervision"
---
[Voir le code sur GitLab](https://gitlab.com/infradriver)

## Technologies utilisées
- Java 25 / Spring Boot 4.2
- PostgreSQL / Flyway
- gRPC / mTLS
- React 19 / React Router 8
- Vite / TypeScript
- Tailwind CSS 4 / Radix UI
- Go 1.27 / Ansible
- Astro / Starlight
- Docker / Docker Compose

## Contexte du projet
InfraDriver est une console self-hosted de gestion et d'orchestration d'infrastructure. Le projet regroupe l'inventaire des serveurs, les connexions SSH, les playbooks Ansible, l'exécution de jobs et la supervision dans une seule interface.

L'architecture est répartie en plusieurs dépôts publics sur GitLab : un backend Spring Boot qui expose une API REST/SSE, gère l'authentification (sessions, RBAC, TOTP, passkeys WebAuthn), l'audit et la persistance PostgreSQL avec Flyway ; un frontend React en SSR construit avec Vite ; un runner Go/gRPC qui exécute les commandes et les playbooks Ansible avec mTLS optionnel ; ainsi qu'un site de présentation et de documentation réalisé avec Astro et Starlight.

Le projet est distribué sous forme d'images Docker publiées sur le GitLab Container Registry, avec SBOM, provenance, scan de vulnérabilités et signature cosign. Une démo et la documentation sont disponibles sur https://infradriver.sunnathan.fr.
