---
marp: true
theme: default
size: 16:9
paginate: true
style: |
  section {
    font-family: "Aptos", "Segoe UI", sans-serif;
    background: linear-gradient(180deg, #f8fafc 0%, #eef4ff 100%);
    color: #172033;
    padding: 48px 64px;
    border-radius: 18px;
    box-shadow: inset 0 0 0 1px rgba(36, 59, 107, 0.08);
  }
  section:not(.title-slide) {
    background: linear-gradient(180deg, #ffffff 0%, #f3f7ff 100%);
  }
  h1, h2 {
    color: #243b6b;
    letter-spacing: 0.01em;
  }
  h1 {
    font-size: 2.3em;
    margin-bottom: 0.4em;
  }
  h2 {
    font-size: 1.8em;
    margin-bottom: 0.7em;
    padding-bottom: 0.2em;
    border-bottom: 2px solid rgba(36, 59, 107, 0.15);
  }
  p, li {
    font-size: 1.12em;
    line-height: 1.6;
  }
  ul {
    padding-left: 1.5em;
  }
  li + li {
    margin-top: 0.38em;
  }
  strong {
    color: #1d4ed8;
  }
  section.title-slide {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    text-align: center;
    gap: 12px;
    padding: 32px 48px 40px;
    background: linear-gradient(180deg, #f8fbff 0%, #eef4ff 100%);
  }
  section.title-slide .brand-row {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 28px;
    width: 100%;
    margin: 8px 0 18px;
  }
  section.title-slide .brand-row img {
    max-height: 88px;
    width: auto;
    object-fit: contain;
    filter: drop-shadow(0 3px 8px rgba(36, 59, 107, 0.12));
  }
  section.image-only {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 12px;
    padding: 24px;
  }
  section.image-only img {
    max-width: 96%;
    max-height: 78%;
    object-fit: contain;
    border-radius: 12px;
    box-shadow: 0 12px 28px rgba(15, 23, 42, 0.12);
  }
  section.design-slide {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 28px 48px 22px;
    background: #eef0eb;
  }
  section.design-slide h2 {
    margin: 0 0 18px;
    padding: 0;
    border: 0;
    font-size: 2.25em;
    line-height: 1.2;
    color: #243b6b;
    text-align: center;
  }
  section.design-slide .design-card {
    width: min(92%, 980px);
    background: rgba(223, 232, 200, 0.82);
    border-radius: 14px;
    padding: 18px 22px 14px;
    box-sizing: border-box;
    display: flex;
    justify-content: center;
    align-items: center;
    box-shadow: inset 0 0 0 1px rgba(25, 34, 45, 0.08);
  }
  section.design-slide .design-card img {
    display: block;
    width: 100%;
    max-width: 100%;
    max-height: 62vh;
    object-fit: contain;
    border-radius: 0;
    box-shadow: none;
  }
---

<!-- _class: title-slide -->

# Application de Salons & Foires

**Projet Fil Rouge — SOLICODE**

Ranya Amzghar  
Fouad Es-Saraj

2025–2026

---

## Remerciements

Je remercie :

- **SOLICODE** et les formateurs pour leur accompagnement ;
- **Fouad Es-Saraj** pour l'encadrement du projet ;
- les organisateurs, exposants et visiteurs à l'origine des besoins ;
- mes collègues pour leurs retours pendant les ateliers.

---

## Introduction

- Application destinée aux salons professionnels et foires ;
- Gestion des événements, secteurs, exposants et stands ;
- Trois utilisateurs : **organisateur, exposant, visiteur** ;
- Objectif : centraliser les informations et faciliter les réservations.

---

## Contexte du projet

- Informations dispersées entre WhatsApp, Excel, e-mails et affiches ;
- Suivi manuel des inscriptions et des stands ;
- Risque de doublons et d'informations contradictoires ;
- Besoin d'une interface simple, fiable et accessible sur mobile.

---

## Vision produit

- **Centraliser** événements, exposants et stands ;
- **Simplifier** la publication et la recherche ;
- **Fiabiliser** les réservations ;
- **Accéder** aux informations depuis un téléphone.

**Périmètre MVP**

Secteurs · Événements · Exposants · Stands · Recherche · Rôles

---

## Publics cibles

| Organisateur | Exposant | Visiteur |
|---|---|---|
| Publier les événements | Trouver un salon | Découvrir les événements |
| Gérer les stands | Réserver un emplacement | Filtrer par secteur |
| Suivre les inscriptions | Consulter son profil | Consulter les détails |

---

## Méthodologie Scrum

- Rôles : Product Owner, équipe, Scrum Master ;
- Travail découpé en sprints courts ;
- Backlog priorisé avec **MoSCoW** ;
- Réunions : planification, revue et rétrospective ;
- Sprint 0 terminé : cadrage, analyse et conception.

---

<!-- _class: image-only -->

## Méthode Scrum

![Méthode Scrum](../Rapport/M%C3%A9thodologie%20Scrum/scrum.png)

---

<!-- _class: image-only -->

## Processus 2TUP

![Processus 2TUP](../Rapport/Processus%202TUP/images.jpg)

---

<!-- _class: design-slide -->

## Design Thinking

<div class="design-card">
  <img src="../Rapport/Design%20Thinking/design_thinking.jpg" alt="Design Thinking" />
</div>

---

## Planification

- **Sprint 0** : cadrage, vision, backlog, empathie ;
- **Sprint 1** : socle technique et secteurs ;
- **Sprint 2** : événements ;
- **Sprint 3** : exposants et stands ;
- **Sprint 4** : authentification et recherche ;
- **Sprint 5** : tests, finitions et déploiement.

---

## Branche fonctionnelle

- Organisateur : création, modification et suppression ;
- Exposant : inscription et réservation ;
- Visiteur : recherche et consultation ;
- Règle principale : **un stand réservé ne peut être attribué deux fois**.

---

## Carte d'empathie

### Organisateur

Stress lié aux doublons et aux listes multiples.

### Exposant

Besoin de prix, dates, surface et confirmation rapide.

### Visiteur

Recherche d'événements fiables près de chez lui.

**Synthèse :** centraliser · simplifier · sécuriser · guider

---

## Définition du problème

- Les données sont réparties sur plusieurs outils ;
- Les stands sont suivis manuellement ;
- Les exposants reçoivent des informations incomplètes ;
- Les visiteurs ne trouvent pas facilement les événements.

> Comment permettre à chaque utilisateur d'accéder rapidement à une information fiable ?

---

## Idéation

- Une seule application pour tous les acteurs ;
- Tableau de bord pour l'organisateur ;
- Recherche combinée par secteur, ville et date ;
- États visuels : **libre** / **réservé** ;
- Confirmation avant chaque suppression ;
- Interface responsive à partir de 320 px.

---

## Diagramme de cas d'utilisation

### Acteurs

- Administrateur ;
- Organisateur ;
- Exposant ;
- Visiteur.

### Cas principaux

Gérer les événements · Gérer les stands · Réserver · Rechercher · Consulter

---

<!-- _class: image-only -->

## Diagramme de cas d'utilisation

![Diagramme de cas d'utilisation](../Rapport/Diagramme%20de%20cas%20d'utilisation/diagramme-de-cas-utilisation.png)

---

## Stack technologique

- **Backend prévu** : PHP 8 · Laravel ;
- **Base prévue** : MySQL ;
- **Frontend prévu** : Blade · Tailwind · Alpine.js ;
- **Sécurité** : validation, CSRF, rôles et hachage ;
- **Tests** : PHPUnit ;
- **Mobile prévu** : évolution Android avec API.

> La stack ci-dessus décrit la cible prévue du MVP.

---

## Architecture cible

**Navigateur**

↓

**Contrôleurs Laravel**

↓

**Modèles & règles métier**

↓

**Base de données MySQL**

---

## Architecture du prototype actuel

- Frontend : HTML · Tailwind CSS via CDN · JavaScript ;
- Backend : PHP natif ;
- API : endpoints HTTP / JSON ;
- Stockage : fichiers JSON ;
- Gestion partielle : événements et secteurs.

> Ce prototype n'est pas encore l'application Laravel/MySQL cible.

---

## Fonctionnalités du prototype

- CRUD des événements ;
- CRUD des secteurs ;
- Recherche et filtres ;
- Détails et modales ;
- Confirmation de suppression ;
- Notifications ;
- Endpoints pour exposants et stands.

---

## Relations des données

- **Événement** contient plusieurs **stands** ;
- **Exposant** réserve au plus un stand actif ;
- **Secteur** regroupe plusieurs **exposants** ;
- Un stand appartient à un seul événement.

![Diagramme de classes](../Rapport/Diagramme%20de%20classes/diagramme-de-classes.png)

---

## Diagramme de classes

- **Evenement** : nom, dates, lieu, ville, statut ;
- **Stand** : numéro, superficie, prix, statut ;
- **Exposant** : raison sociale, e-mail, téléphone ;
- **Secteur_activité** : nom, description.

**Intégrité**

Numéro unique · événement lié · stand réservé une seule fois

---

## Maquettes et interface

- Page d'accueil responsive ;
- Liste et filtres des événements ;
- Recherche par mot-clé, secteur, ville et date ;
- Interface d'administration pour événements et secteurs ;
- Charte : bleu marine, bleu principal et fond clair ;
- Affichage validé lors du Sprint 0 à 375, 768 et 1280 px.

---

## Parcours utilisateur

### Visiteur

Accueil → Recherche → Résultats → Détails

### Exposant

Connexion → Événement → Stands disponibles → Réservation

### Organisateur

Connexion → Tableau de bord → Ajouter ou modifier → Confirmation

---

## Réalisation

- Prototype PHP fonctionnel disponible ;
- Vérification syntaxique PHP réussie ;
- Vérification JavaScript réussie ;
- API testées avec des réponses HTTP 200 ;
- Laravel/MySQL et authentification encore à intégrer ;
- Réservation et interface complète des exposants à finaliser ;
- Tests PHPUnit à créer.

---

## Difficultés rencontrées

- Passage des données JSON vers une base relationnelle ;
- Organisation des relations entre événements, stands et exposants ;
- Validation des règles de réservation ;
- Séparation prévue des rôles ;
- Documentation des tests et de l'environnement ;
- Maintien de la cohérence entre maquette, prototype et cible.

---

## Prochaines étapes

1. Installer Laravel et configurer MySQL ;
2. Migrer les données JSON ;
3. Finaliser les CRUD ;
4. Implémenter authentification et rôles ;
5. Ajouter les tests PHPUnit ;
6. Tester les parcours sur mobile ;
7. Déployer une version démontrable.

---

## Démonstration

- Accueil et recherche ;
- Liste des événements ;
- Ajout, modification et suppression ;
- Recherche des secteurs ;
- Modales et notifications ;
- États vide, succès et erreur ;
- Réponse des API PHP/JSON.