# Stack technologique

## Stack cible définie au cadrage

Le cadrage prévoit une application web basée sur Laravel et MySQL. Cette stack constitue la cible du produit et ne doit pas être confondue avec le prototype actuellement présent dans le dépôt.

| Couche | Technologie prévue | Rôle prévu |
|---|---|---|
| Frontend web | Blade, Tailwind CSS, Preline UI | Interfaces et composants |
| Interactions | Alpine.js | Interactions légères côté navigateur |
| Application | PHP avec Laravel | Routes, contrôleurs et modèles MVC |
| Authentification/API | Sessions Laravel, Laravel Sanctum | Comptes web et API protégée |
| Données | MySQL | Persistance relationnelle |
| Tests | PHPUnit | Tests unitaires et fonctionnels |
| Client mobile futur | Kotlin / Android | Évolution envisagée après le MVP |

## Technologies observées dans le prototype du dépôt

L'arborescence `Salons_Foires/` contient actuellement un prototype distinct de la stack cible :

| Couche | Technologie observée | Usage dans les fichiers |
|---|---|---|
| Interface d'administration | HTML, Tailwind CSS chargé par CDN | `frontend/index.html` |
| Interactions | JavaScript natif | `frontend/app.js` |
| Backend | PHP natif | API HTTP/JSON et classes métier |
| Persistance | Fichiers JSON | Données d'événements, secteurs, exposants et stands |

Le prototype ne contient pas de structure Laravel, de vues Blade, de schéma MySQL, de configuration Sanctum ni de suite PHPUnit. Aucun manifeste Composer ou npm et aucune procédure d'installation ne sont présents dans le dossier de l'application ; la version PHP requise et la configuration locale sont donc **à documenter**.

## Architecture technique cible

```text
Navigateur web
    ↓
Routes et contrôleurs Laravel
    ↓
Modèles Eloquent et validation
    ↓
Base de données MySQL
```

Cette architecture est l'objectif décrit dans le cadrage, pas l'architecture du prototype existant. Les choix effectifs du prototype sont décrits dans la section « Réalisation ».
