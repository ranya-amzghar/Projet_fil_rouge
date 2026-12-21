# Interfaces

Deux interfaces distinctes sont présentes dans le dépôt et ne doivent pas être confondues.

## Maquette visiteur

`docs/conception/maquettes/index.html` est une maquette HTML/CSS autonome de la page d'accueil visiteur ExpoSphere. Elle présente la recherche, les catégories, les salons, les exposants, le programme et des dialogues de démonstration. Elle utilise des données et comportements côté navigateur ; elle n'est pas reliée aux API PHP de l'administration.

## Prototype d'administration

`Projet_fil_rouge/Salons_Foires/frontend/index.html` et `app.js` forment l'interface d'administration présente. Elle permet de consulter et gérer les événements et les secteurs avec une recherche, un filtre de statut, des formulaires modaux, des confirmations de suppression, des notifications et des états vides. Elle communique avec les endpoints PHP correspondants.

Les endpoints d'exposants et de stands sont présents côté serveur, mais aucune interface de gestion correspondante n'est reliée à l'administration examinée. Les parcours authentifiés, les rôles et la réservation de bout en bout ne sont pas implémentés dans cette interface.

## Adaptation et accessibilité

La maquette visiteur comporte des règles responsive. Les vérifications responsive documentées dans le procès-verbal du Sprint 0 concernent 375 px, 768 px et 1280 px. Aucun résultat de test d'accessibilité formel n'est fourni. Les validations de fonctionnalités effectuées avant cette mise à jour ne sont pas documentées.
