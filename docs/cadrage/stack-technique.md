# Stack technique

## 1. Technologies retenues

| Technologie | Rôle dans le projet |
|---|---|
| **PHP** | Développement de la logique côté serveur. |
| **Laravel** | Organise l'application : routes, contrôleurs, modèles (architecture MVC). |
| **MySQL** | Stocke les utilisateurs, les événements, les exposants, les stands et les secteurs d'activité. |
| **Tailwind CSS** | Création et personnalisation du design du site (classes utilitaires, responsive). |
| **Preline UI** | Composants prêts à l'emploi basés sur Tailwind : menus, boutons, cartes, modales. |
| **Alpine.js** | Interactions côté interface : ouverture des menus et des fenêtres, filtres. |
| **Sécurité native Laravel** | Protège l'application (CSRF, validation, hachage des mots de passe) et gère les permissions des utilisateurs. |
| **Laravel Sanctum** | Sécurise l'accès à l'API et gère l'authentification. |
| **PHPUnit** | Tests automatiques des fonctionnalités pour vérifier leur bon fonctionnement. |
| **Git** | Suivi des modifications du code (dépôt GitHub, branche `sprint0` pour ce sprint). |
| **Kotlin** | Langage utilisé pour développer les fonctionnalités et les interfaces des applications mobiles natives. |
| **Android** | Plateforme mobile cible : fournit l'environnement et les outils pour créer et exécuter les applications sur appareils Android. |
| **PHP natif** | Langage utilisé pour développer des fonctionnalités côté serveur sans framework, en gérant directement les traitements back-end et les échanges avec la base de données. |

## 2. Organisation de la stack

```
┌──────────────────────────────────────────────────────────┐
│ Interface   : Blade + Tailwind CSS + Preline UI + Alpine.js │
├──────────────────────────────────────────────────────────┤
│ Application : Laravel (routes → contrôleurs → modèles)      │
│               Sécurité native + Sanctum (API) + PHPUnit     │
├──────────────────────────────────────────────────────────┤
│ Données     : MySQL                                         │
├──────────────────────────────────────────────────────────┤
│ Clients     : Navigateur web · application Android (Kotlin) │
└──────────────────────────────────────────────────────────┘
```

- **Application web** : Laravel sert les pages (vues Blade) stylées avec Tailwind CSS et Preline UI ; Alpine.js gère les interactions légères.
- **API** : les mêmes données sont exposées par une API Laravel protégée par Sanctum, consommable par l'application mobile Android (Kotlin).
- **Application Android (Kotlin)** : hors MVP, prévue après le Sprint 5.
- **PHP natif** : utilisé pour les traitements back-end sans framework, avec accès direct à la base de données, lorsque ce choix est retenu.

## 3. Architecture Laravel (aperçu)

```
salons-foires-app/
├── app/
│   ├── Http/Controllers/     # EvenementController, SecteurController, ExposantController, StandController
│   ├── Models/               # Evenement, Secteur, Exposant, Stand, User
│   └── Policies/             # permissions par rôle
├── database/
│   ├── migrations/           # tables MySQL
│   └── seeders/              # jeu d'essai
├── resources/
│   ├── views/                # vues Blade (accueil, evenements/, secteurs/, ...)
│   ├── css/app.css           # Tailwind
│   └── js/app.js             # Preline + Alpine.js
├── routes/
│   ├── web.php               # routes de l'application web
│   └── api.php               # routes API (Sanctum)
└── tests/
    ├── Feature/              # tests PHPUnit des fonctionnalités
    └── Unit/
```

## 4. Modèle de données (aperçu)

```
users (id, name, email, password, role)
secteurs (id, nom, description)
evenements (id, titre, description, date_debut, date_fin, lieu, ville, statut, secteur_id)
exposants (id, raison_sociale, contact, email, telephone, secteur_id, user_id)
stands (id, numero, surface, prix, statut, evenement_id, exposant_id nullable)
```

## 5. Règles de développement

1. La logique métier reste dans les contrôleurs et les modèles, jamais dans les vues Blade.
2. Les formulaires sont validés côté serveur (Form Requests) et protégés par le jeton CSRF.
3. L'accès aux pages d'administration est contrôlé par rôle (middleware et policies).
4. Le design utilise uniquement les classes Tailwind définies dans le [UI Kit](../conception/ui-kit.md).
5. Chaque fonctionnalité livrée est couverte par au moins un test PHPUnit.
6. Un commit par fonctionnalité (`feat:`, `docs:`, `fix:`, `test:`).

## 6. Installation de l'interface (Tailwind + Preline)

```bash
npm install -D tailwindcss postcss autoprefixer preline
npx tailwindcss init -p
```

`tailwind.config.js` :

```js
module.exports = {
  content: [
    './resources/**/*.blade.php',
    './resources/**/*.js',
    './node_modules/preline/dist/*.js',
  ],
  plugins: [require('preline/plugin')],
}
```

`resources/js/app.js` : `import 'preline'` (et Alpine.js).

## 7. Outils de travail

| Outil | Usage |
|---|---|
| Visual Studio Code | Éditeur |
| XAMPP ou Laravel Herd | Environnement local (PHP, MySQL) |
| Composer, npm | Gestion des dépendances PHP et JavaScript |
| GitHub | Dépôt distant, issues, GitHub Pages pour la maquette |
| Figma | Maquettes d'écrans |
| Android Studio | Développement de l'application Android (Kotlin) |
