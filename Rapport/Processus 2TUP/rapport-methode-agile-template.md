# Processus 2TUP

La méthode 2TUP (*Two Tracks Unified Process*) organise le projet autour de deux branches qui travaillent en parallèle : la branche fonctionnelle et la branche technique.

## Branche fonctionnelle

Elle vise à comprendre les utilisateurs et les besoins métier :

- analyse de l'existant ;
- cartes d'empathie ;
- personas ;
- définition du problème ;
- cas d'utilisation ;
- parcours utilisateur ;
- backlog.

## Branche technique

Elle étudie les solutions techniques nécessaires :

- choix de PHP et Laravel ;
- conception de la base MySQL ;
- choix de Tailwind, Preline UI et Alpine.js ;
- architecture MVC ;
- sécurité ;
- tests.

```mermaid
flowchart LR
    B[Besoin métier] --> F[Branche fonctionnelle]
    B --> T[Branche technique]
    F --> A[Analyse, personas, cas d'utilisation]
    T --> C[Architecture, données, technologies]
    A --> R[Convergence]
    C --> R
    R --> D[Conception]
    D --> I[Implémentation]
    I --> X[Tests et validation]
```

La convergence des deux branches produit une solution cohérente : les besoins des utilisateurs sont traduits en fonctionnalités, tandis que l'architecture garantit leur implémentation, leur sécurité et leur maintenabilité.
