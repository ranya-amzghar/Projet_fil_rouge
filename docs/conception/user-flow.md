# User Flow

Parcours principaux de l'application. Les diagrammes sont en Mermaid (affichés automatiquement sur GitHub).

## 1. Parcours visiteur : trouver un événement

```mermaid
flowchart TD
    A([Arrivée sur l'accueil]) --> B[Voir les événements à venir]
    B --> C{Filtrer ?}
    C -- Oui --> D[Choisir secteur / ville / date]
    D --> E[Liste filtrée]
    C -- Non --> E
    E --> F{Résultat ?}
    F -- Aucun --> G[Message « Aucun événement » + réinitialiser]
    G --> D
    F -- Oui --> H[Ouvrir la page détails]
    H --> I([Fin : informations consultées])
```

## 2. Parcours exposant : s'inscrire et réserver un stand

```mermaid
flowchart TD
    A([Accueil]) --> B[Consulter un événement]
    B --> C{Connecté ?}
    C -- Non --> D[Page connexion / inscription]
    D --> E{Compte existant ?}
    E -- Non --> F[Formulaire d'inscription exposant]
    F --> G{Données valides ?}
    G -- Non --> F
    G -- Oui --> H[Compte créé]
    E -- Oui --> I[Connexion]
    H --> I
    I --> J{Identifiants corrects ?}
    J -- Non --> I
    J -- Oui --> K[Retour à l'événement]
    C -- Oui --> K
    K --> L[Voir la liste des stands]
    L --> M{Stand libre ?}
    M -- Non --> L
    M -- Oui --> N[Réserver le stand]
    N --> O[Confirmation, statut « réservé »]
    O --> P([Fin])
```

## 3. Parcours organisateur : créer un événement

```mermaid
flowchart TD
    A([Connexion administrateur]) --> B[Tableau de bord]
    B --> C[Liste des événements]
    C --> D[Cliquer « Ajouter »]
    D --> E[Remplir le formulaire]
    E --> F{Champs valides ?}
    F -- Non --> G[Afficher les erreurs]
    G --> E
    F -- Oui --> H[Enregistrer]
    H --> I[Message de succès]
    I --> J[Créer les stands de l'événement]
    J --> K([Fin : événement publié])
```

## 4. Parcours organisateur : supprimer un événement

```mermaid
flowchart LR
    A[Liste des événements] --> B[Cliquer « Supprimer »]
    B --> C{Confirmer ?}
    C -- Non --> A
    C -- Oui --> D[Contrôleur : méthode destroy]
    D --> E[Retour à la liste + message]
```

## 5. Plan de navigation

| Rôle | Pages accessibles |
|---|---|
| Visiteur | Accueil, liste des événements, détails, connexion, inscription |
| Exposant | + Mon profil, mes réservations, réserver un stand |
| Organisateur / admin | + Tableau de bord, CRUD secteurs, événements, exposants, stands |

## 6. Principes appliqués

- Maximum 3 clics pour atteindre un événement.
- Une action principale par écran (bouton mis en évidence).
- Confirmation obligatoire avant toute suppression.
- Messages de succès et d'erreur visibles après chaque action.
