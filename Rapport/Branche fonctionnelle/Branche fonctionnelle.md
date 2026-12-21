# Branche fonctionnelle

La branche fonctionnelle analyse les utilisateurs, leurs besoins et les comportements attendus avant le développement technique. Elle s'appuie sur les cartes d'empathie, les personas, la définition du problème, les questions « Comment pourrions-nous… ? », les parcours de navigation et le diagramme de cas d'utilisation.

## Personas

Les trois personas sont fictifs et synthétisent les hypothèses formulées dans la phase d'empathie ; les sources ne contiennent pas de résultats d'entretiens utilisateurs permettant de les présenter comme des profils validés.

| Persona | Profil | Objectifs et besoins principaux |
|---|---|---|
| Samir Benali — organisateur | 38 ans, Tanger, responsable événementiel, niveau numérique moyen | Publier des événements, suivre les stands, limiter les doublons et maintenir une liste fiable des exposants |
| Salma El Idrissi — exposante | 29 ans, Tétouan, gérante d'une entreprise de cosmétiques, utilise principalement son smartphone | Trouver des salons, comparer les prix et surfaces des stands, s'inscrire et obtenir une confirmation |
| Youssef Amrani — visiteur | 22 ans, Tanger, étudiant, utilise principalement son smartphone | Découvrir les événements à proximité et consulter rapidement les dates, lieux et exposants |

## Parcours utilisateur (User Flow)

Les parcours ci-dessous sont définis par les documents de conception ; ils décrivent la cible fonctionnelle et ne signifient pas que chaque étape est implémentée.

| Acteur | Parcours cible | État observé dans le prototype |
|---|---|---|
| Visiteur | Accueil → recherche/filtre → résultats → détails, avec retour aux filtres si aucun résultat | La maquette visiteur montre ce parcours ; elle n'est pas connectée à l'API |
| Exposant | Événement → connexion ou inscription → stands disponibles → réservation → confirmation | Parcours conçu, réalisation de bout en bout non constatée |
| Organisateur | Connexion → tableau de bord → événements → formulaire → validation → publication et création des stands | L'interface d'administration permet la gestion des événements, mais l'authentification et le tableau de bord décrits ne sont pas constatés |
| Organisateur | Liste des événements → suppression → confirmation ou annulation | Confirmation de suppression présente dans l'interface d'administration |

Les parcours détaillés en diagrammes Mermaid sont conservés dans `docs/conception/user-flow.md`.

## Besoins fonctionnels synthétisés

- Centraliser les informations sur les événements.
- Permettre la gestion des secteurs et événements.
- Donner aux organisateurs une visibilité sur les exposants et les stands.
- Permettre aux exposants de s'inscrire et de réserver un stand.
- Permettre aux visiteurs de rechercher des événements par critères.
- Assurer une consultation adaptée au mobile.

Les fonctionnalités attendues sont priorisées dans le Product Backlog. Les besoins non fonctionnels explicitement documentés comprennent notamment l'interface responsive, la maintenabilité et la sécurité prévues dans le cadrage.
