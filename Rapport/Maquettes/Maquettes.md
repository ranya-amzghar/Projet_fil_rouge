# Maquettes

La maquette visiteur est `docs/conception/maquettes/index.html`. Elle propose une page d'accueil responsive avec recherche et filtres, cartes de salons, exposants, programme, accès au badge de démonstration et modales côté navigateur. Elle constitue une maquette autonome et n'est pas connectée au backend PHP.

## Interface et technologies

La maquette est construite en HTML5 avec CSS personnalisé, des variables CSS et les polices Inter, Plus Jakarta Sans et JetBrains Mono chargées depuis Google Fonts. Les interactions de démonstration sont écrites en JavaScript dans la page.

La charte graphique s'appuie sur le bleu marine (`#1E3A8A`), le bleu principal (`#2563EB`), l'ambre (`#F59E0B`), un fond clair (`#F8FAFC`) et des surfaces blanches. Inter est utilisée pour le texte courant, Plus Jakarta Sans pour les titres et JetBrains Mono pour les codes et identifiants.

Le README et le procès-verbal de la revue Sprint 0 décrivent la maquette comme utilisant Tailwind CSS, Preline UI et Alpine.js. Cette description diffère du fichier de maquette visiteur présent, qui charge du CSS personnalisé et du JavaScript natif ; la technologie effectivement visible dans le fichier est retenue ici. Le texte de présentation de la maquette mentionne aussi une stack prévue, qui ne constitue pas une preuve de son intégration.

La console d'administration constitue un artefact séparé dans `Projet_fil_rouge/Salons_Foires/frontend/` : HTML avec Tailwind CSS via CDN et JavaScript natif, relié aux API PHP pour les événements et les secteurs.

## Écrans envisagés

| Écran | État dans les fichiers examinés |
|---|---|
| Accueil visiteur | Maquette présente |
| Liste et détails d'événements publics | Maquette / objectif de conception |
| Connexion et inscription | Parcours prévu ; réalisation reliée au backend non constatée |
| Réservation | Fonctionnalité prévue ; parcours de bout en bout non constaté |
| Administration des événements et secteurs | Prototype d'interface relié aux API |
| Administration des exposants et stands | Endpoints serveur présents ; interface intégrée non constatée |

Le procès-verbal de la revue Sprint 0 indique une vérification responsive de la maquette à 375 px, 768 px et 1280 px. Les autres validations d'affichage ne sont pas documentées.
