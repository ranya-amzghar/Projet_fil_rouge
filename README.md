# Application de Salons & Foires

Application web de gestion de salons et foires : elle permet aux organisateurs de publier et gérer des événements, aux exposants de s'inscrire et de réserver un stand, et aux visiteurs de découvrir les événements par secteur d'activité.

> Projet Fil Rouge / PFE — Auteure : **Ranya Amzghar** — Formation SOLICODE (SIMPLON / OFPPT), Tanger, 2026-2027.

## Statut

| Élément | État |
|---|---|
| Sprint 0 (cadrage, analyse, conception) | Terminé |
| Sprint 1 (modules Événement et Secteur d'activité) | À planifier |

## Fonctionnalités prévues (MVP)

- Gestion des **événements** : liste, ajout, modification, suppression, détails.
- Gestion des **secteurs d'activité** : liste, ajout, modification, suppression, détails.
- Gestion des **exposants** et des **stands** (réservation, disponibilité).
- Recherche et filtrage des événements par secteur, ville et date.
- Authentification et rôles (administrateur / organisateur, exposant).

## Stack technique

PHP, Laravel, MySQL, Tailwind CSS, Preline UI, Alpine.js, Laravel Sanctum, PHPUnit, Git/GitHub (application mobile Kotlin/Android prévue après le MVP). Détails : [`docs/cadrage/stack-technique.md`](docs/cadrage/stack-technique.md).

## Arborescence

```
salons-foires/
├── README.md
├── docs/
│   ├── cadrage/
│   │   ├── note-cadrage.md
│   │   └── stack-technique.md
│   ├── produit/
│   │   └── vision-produit.md
│   ├── analyse/
│   │   ├── empathie.md
│   │   └── personas.md
│   └── conception/
│       ├── user-flow.md
│       ├── ui-kit.md
│       └── maquettes/
│           └── index.html
├── scrum/
│   └── product-backlog.md
└── sprints/
    ├── pv-review-0.md
    └── retrospective-0.md
```

## Démarrage rapide (maquette)

La maquette de la page d'accueil (Tailwind CSS, Preline UI, Alpine.js par CDN) n'a besoin d'aucun serveur, seulement d'une connexion Internet : ouvrir `docs/conception/maquettes/index.html` dans un navigateur et redimensionner la fenêtre pour tester le responsive.

## Méthode de travail

Projet mené en **Scrum** (sprints courts, Product Backlog priorisé selon la méthode MoSCoW, revue et rétrospective à chaque sprint). Conception centrée utilisateur (empathie, personas, user flow, UI kit, maquette).

## Conventions

- Documentation en français, Markdown.
- Architecture Laravel : la logique reste dans les contrôleurs et les modèles, jamais dans les vues Blade.
- Design : uniquement les classes Tailwind définies dans le UI Kit.
- Travail du Sprint 0 enregistré sur la branche `sprint0`.
- Commits clairs, un par fonctionnalité (`feat:`, `docs:`, `fix:`).

## Auteure

Ranya Amzghar — ranyaamzghar@gmail.com — [github.com/ranya-amzghar](https://github.com/ranya-amzghar)
