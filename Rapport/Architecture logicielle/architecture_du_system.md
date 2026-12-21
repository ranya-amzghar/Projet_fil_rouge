# Architecture logicielle

## Architecture cible prévue

Le cadrage propose une architecture Laravel MVC :

- **Modèle** : représente les entités métier et leurs relations avec la base MySQL.
- **Vue** : affiche les pages avec Blade et les styles définis dans le UI Kit.
- **Contrôleur** : reçoit les requêtes, applique la validation, utilise les modèles et retourne les vues ou réponses.

Cette architecture est la cible planifiée ; elle n'est pas celle utilisée par le prototype livré dans l'arborescence `Salons_Foires/`.

```mermaid
flowchart LR
    U[Utilisateur] --> R[Route Laravel]
    R --> C[Contrôleur]
    C --> V[Validation]
    C --> M[Modèle Eloquent]
    M --> DB[(MySQL)]
    DB --> M
    M --> C
    C --> B[Vue Blade]
    B --> U
```

## Architecture du prototype présent

Le prototype suit une séparation plus légère entre une interface HTML/JavaScript, des points d'accès PHP, des classes de validation et de gestion, puis un stockage dans des fichiers JSON.

```mermaid
flowchart LR
    UI[HTML et Tailwind CSS] --> JS[JavaScript natif]
    JS --> API[API PHP HTTP/JSON]
    API --> REQ[Classes Request]
    API --> MGR[Managers et entités PHP]
    MGR --> STORE[JsonStorage]
    STORE --> DATA[(Fichiers JSON)]
```

L'interface d'administration appelle les API Événements et Secteurs. Des API et classes existent aussi pour les Exposants et les Stands, mais elles ne sont pas reliées à cette interface dans le code examiné. Le prototype n'utilise ni Eloquent ni une base relationnelle : les identifiants de relation sont stockés dans les enregistrements JSON, sans contraintes relationnelles MySQL.

## Structure prévue par le cadrage

```text
app/
├── Http/Controllers/
├── Models/
└── Policies/
database/
├── migrations/
└── seeders/
resources/
├── views/
├── css/
└── js/
routes/
├── web.php
└── api.php
tests/
├── Feature/
└── Unit/
```

Cette structure Laravel n'est pas présente dans le prototype actuel. L'existence de cette structure, des règles d'accès par rôle et de tests PHPUnit reste à réaliser ou à documenter.
