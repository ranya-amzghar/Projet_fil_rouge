---
layout: default
title: Rapport
---

# Rapport

#### Table des matières

- [Remerciements](#remerciements)
- [Introduction](#introduction)
- [Contexte du projet](#contexte-du-projet)
- [Cahier des charges](#cahier-des-charges)
  - [Exigences non fonctionnelles prévues](#exigences-non-fonctionnelles-prévues)
- [Méthodologie de travail](#méthodologie-de-travail)
  - [Méthodologie Scrum](#méthodologie-scrum)
  - [Processus 2TUP](#processus-2tup)
  - [Design Thinking](#design-thinking)
- [Planification](#planification)
- [Branche fonctionnelle](#branche-fonctionnelle)
  - [Personas](#personas)
  - [Parcours utilisateur (User Flow)](#parcours-utilisateur-user-flow)
  - [Carte d'empathie](#carte-dempathie)
  - [Définition du problème](#définition-du-problème)
  - [Idéation](#idéation)
  - [Diagramme de cas d'utilisation](#diagramme-de-cas-dutilisation)
- [Branche technique](#branche-technique)
  - [Stack technologique](#stack-technologique)
  - [Architecture logicielle](#architecture-logicielle)
  - [Prototype (fonctionnalités, classes)](#prototype-fonctionnalités-classes)
- [Conception](#conception)
  - [Diagramme de classes](#diagramme-de-classes)
  - [Maquettes](#maquettes)
- [Réalisation](#réalisation)
  - [État du développement](#état-du-développement)
  - [Structure et technologies effectivement utilisées](#structure-et-technologies-effectivement-utilisées)
  - [Fonctionnalités implémentées constatées](#fonctionnalités-implémentées-constatées)
  - [Fonctionnalités restant à réaliser ou à valider](#fonctionnalités-restant-à-réaliser-ou-à-valider)
  - [Tests et validation](#tests-et-validation)
  - [Interfaces](#interfaces)
- [Conclusion](#conclusion)

## Remerciements

Au terme de ce projet de fin d’études, je souhaite adresser mes remerciements les plus sincères à toutes les personnes qui ont accompagné, soutenu et enrichi la réalisation de ce travail. Leur disponibilité et leurs encouragements ont joué un rôle déterminant dans l’aboutissement de ce mémoire.

J’exprime tout d’abord ma profonde reconnaissance à mon encadrant pédagogique pour la qualité de son suivi, sa patience et la pertinence de ses recommandations. Ses éclairages techniques, sa rigueur méthodologique et ses remarques constructives m’ont permis de structurer ma démarche et de surmonter chaque étape du développement avec assurance.

Mes remerciements vont également à toute l’équipe pédagogique et administrative de **Solicode** pour l’excellence de l’encadrement et l’environnement d’apprentissage stimulant mis à notre disposition. Les enseignements reçus, les ateliers pratiques et l’approche orientée projet m’ont doté des compétences essentielles pour mener à bien cette réalisation.

Je tiens aussi à saluer mes camarades de promotion pour l’esprit d’équipe, l’entraide quotidienne et les échanges enrichissants partagés tout au long de cette formation. Ces moments de collaboration ont été une véritable source de motivation et d’inspiration.

Enfin, j’adresse une pensée toute particulière à ma famille pour son soutien indéfectible, ses sacrifices et sa confiance constante en ma réussite. Leur présence bienveillante a constitué un appui précieux tout au long de mon parcours.

À toutes et à tous, merci.

## Introduction

La transformation numérique offre aux organisateurs d'événements la possibilité de remplacer les outils dispersés par une plateforme unique, claire et accessible. Ce projet propose de répondre à ce besoin dans le domaine des salons professionnels, foires commerciales et événements sectoriels au Maroc.

L'**Application de Salons & Foires**, développée dans le cadre du Projet Fil Rouge à SOLICODE, vise à centraliser les informations sur les événements, les secteurs d'activité, les exposants et les stands. Elle s'adresse à trois utilisateurs principaux : l'organisateur, qui pilote les inscriptions et les stands ; l'exposant, qui recherche et réserve un emplacement ; et le visiteur, qui découvre les événements qui lui correspondent.

La vision produit est de proposer une source unique, à jour et accessible sur mobile pour publier les événements, inscrire les exposants et réserver les stands. Les objectifs de conception incluent la prévention des doubles attributions, une recherche en trois clics maximum et une interface utilisable dès 320 px ; ces indicateurs sont des objectifs, pas des résultats mesurés.

Ce rapport présente la démarche suivie pour concevoir puis réaliser cette application. Il couvre le cadrage du besoin, l'analyse des utilisateurs, les méthodes de travail Scrum, 2TUP et Design Thinking, ainsi que la planification, la modélisation, la stack technique, les maquettes et l'état partiel du prototype.

## Contexte du projet

Le projet s'inscrit dans la formation **SOLICODE / OFPPT** et constitue un Projet Fil Rouge réalisé par Ranya Amzghar. Il porte sur la gestion numérique des salons et foires au Maroc.

Aujourd'hui, de nombreux organisateurs utilisent des fichiers Excel, des formulaires papier, WhatsApp ou des appels téléphoniques pour gérer leurs événements. Ces méthodes rendent difficile le suivi des inscriptions, provoquent des erreurs de saisie et peuvent conduire à l'attribution du même stand à plusieurs exposants.

Les exposants rencontrent également des difficultés pour trouver les événements à venir, comparer les stands disponibles et obtenir une confirmation rapide. Du côté des visiteurs, les dates, lieux et secteurs sont souvent dispersés entre plusieurs réseaux sociaux ou documents.

L'application doit donc constituer une source unique d'information et centraliser les opérations essentielles : consultation des événements, gestion des secteurs, inscription des exposants, réservation et suivi des stands. Le périmètre prévu reste volontairement limité au produit minimum viable afin de garantir une livraison fiable.

## Cahier des charges

Les besoins et exigences ci-dessous décrivent le périmètre cible du MVP. Ils ne constituent pas une déclaration que toutes les fonctionnalités ou technologies sont déjà réalisées ; l'état constaté du prototype est détaillé dans la section Réalisation.

### Objectif général

Développer une application web permettant aux organisateurs de publier et piloter des salons ou foires, aux exposants de réserver des stands et aux visiteurs de rechercher des événements.

### Utilisateurs

| Utilisateur | Besoins | Droits |
|---|---|---|
| Visiteur | Consulter les événements et les filtrer | Lecture publique |
| Exposant | S'inscrire, consulter les stands et réserver | Création de réservation |
| Organisateur / administrateur | Gérer les événements, secteurs, exposants et stands | Gestion complète |

### Fonctionnalités du MVP

1. Gestion complète des secteurs d'activité.
2. Gestion complète des événements : liste, ajout, modification, suppression et détails.
3. Gestion des exposants : inscription, profil et liste.
4. Gestion des stands : création, affectation, statut libre/réservé et libération.
5. Authentification et séparation des rôles.
6. Recherche et filtres combinables par mot-clé, secteur, ville et date.
7. Interface responsive sur mobile et ordinateur.

### Exigences fonctionnelles

- Le titre d'un événement, ses dates, sa ville et son secteur sont obligatoires.
- La date de fin ne peut pas précéder la date de début.
- Le nom d'un secteur doit être unique.
- Le numéro d'un stand doit être unique dans un événement.
- Un stand réservé ne peut pas être attribué à deux exposants.
- Une suppression est confirmée avant exécution.
- Une action est accompagnée d'un message de succès ou d'erreur.

### Exigences techniques prévues

- Architecture Laravel MVC.
- Base de données MySQL.
- Interface Blade, Tailwind CSS, Preline UI et Alpine.js.
- Sécurisation avec CSRF, validation serveur, hachage des mots de passe et règles d'autorisation.
- API et authentification Laravel Sanctum prévues pour une évolution Android.
- Tests PHPUnit et validation manuelle responsive.

### Exigences non fonctionnelles prévues

- Interface responsive et utilisable sur téléphone à partir de 320 px.
- Code simple, structuré et maintenable.
- Sécurité des formulaires et des comptes : validation serveur, protection CSRF, mots de passe hachés et autorisations selon le rôle.
- Fiabilité des réservations : un stand ne doit pas être attribué à plusieurs exposants.
- Recherche d'un événement en trois clics maximum, selon les objectifs produit.

### Hors périmètre

Paiement en ligne, billetterie, QR code, plan interactif des stands, notifications SMS/e-mail et application Android native dans le MVP.

## Méthodologie de travail

Le projet est réalisé selon une approche progressive qui combine Scrum pour l'organisation des sprints, 2TUP pour la convergence des analyses fonctionnelle et technique, et Design Thinking pour rester centré sur les utilisateurs.

### Organisation générale

Le travail est découpé en versions incrémentales. Chaque sprint débute par la sélection des user stories prioritaires du Product Backlog et se termine par une revue, une validation et une rétrospective.

Les documents de cadrage prévoient les outils et technologies suivants. Leur présence dans l'application réalisée doit être distinguée de leur planification :

- **GitHub** pour le suivi du code, les commits et les issues ;
- **Visual Studio Code** pour le développement ;
- **Figma** pour les maquettes ;
- **Markdown** pour la documentation ;
- **Laravel, MySQL, Tailwind CSS, Preline UI et Alpine.js** comme stack cible de l'application ;
- **PHPUnit** comme outil de test prévu.

Le prototype disponible utilise PHP natif, HTML, Tailwind CSS chargé par CDN, JavaScript natif et des fichiers JSON. Aucun dépôt de tests PHPUnit ni rapport de tests fonctionnels antérieurs n'est fourni.

### Cycle de développement

1. Cadrage du besoin et rédaction de la vision.
2. Analyse des utilisateurs par empathie et personas.
3. Conception des parcours, des modèles et de l'interface.
4. Implémentation incrémentale par sprint, selon le backlog.
5. Tests manuels et automatisés prévus par la Definition of Done.
6. Déploiement et préparation de la soutenance prévus au Sprint 5.

Dans les documents disponibles, seul le Sprint 0 est déclaré terminé. Les activités de développement, de test et de déploiement sont à distinguer du prototype observé et restent à documenter au niveau des sprints.

### Méthodologie Scrum

Scrum organise le travail en sprints, avec priorisation du Product Backlog, revue des livrables et rétrospective. Le projet est individuel : Ranya Amzghar cumule les rôles de Product Owner, Scrum Master et développeuse, selon la note de cadrage.

![Figure 3 : La méthode SCRUM](Méthodologie Scrum/scrum.png)

*Figure 3 : La méthode SCRUM*

#### Sprint 0 réalisé

Le Sprint 0 a porté sur le cadrage, la vision produit, le Product Backlog, l'analyse (empathie et personas), les parcours, le UI Kit et les maquettes. Le procès-verbal daté du 20 décembre 2026 indique que le sprint a été accepté et que les livrables de conception prévus ont été présentés. La rétrospective correspondante est également disponible.

#### Product Backlog

Le Product Backlog recense 31 user stories totalisant 134 points, priorisées selon MoSCoW : 20 Must, 6 Should, 3 Could et 2 Won't pour le MVP. Il est organisé autour des epics suivants :

| Epic | Périmètre |
|---|---|
| E1 | Base de données et socle technique |
| E2 | Secteurs d'activité |
| E3 | Événements |
| E4 | Exposants |
| E5 | Stands |
| E6 | Authentification et rôles |
| E7 | Consultation publique et recherche |
| E8 | Qualité, tests et déploiement |

Le fichier `scrum/product-backlog.md` contient les user stories, leurs critères d'acceptation, leurs priorités, estimations et sprint cible. Aucun découpage en tâches d'exécution par user story n'est consigné dans les documents examinés.

La Definition of Ready demande une story formulée, des critères d'acceptation, une estimation et des dépendances identifiées. La Definition of Done prévue inclut le développement, les tests, le responsive, le commit et la mise à jour documentaire.

#### Sprints prévus

Les sprints 1 à 5 et leurs objectifs sont une planification prévisionnelle issue du backlog. Le README de la racine indique que le Sprint 1 est « À planifier ». Le prototype PHP visible dans le dépôt est bien un état de réalisation, mais les documents de sprint fournis ne l'affectent pas à un sprint formel ni ne consignent sa revue.

| Sprint | Objectif planifié | État établi par les documents |
|---|---|---|
| 1 | Socle technique et CRUD Secteurs | À planifier selon le README |
| 2 | CRUD Événements | Prévu |
| 3 | Exposants et Stands | Prévu |
| 4 | Authentification, rôles et recherche | Prévu |
| 5 | Tests, corrections, déploiement et soutenance | Prévu |

Les seules revue et rétrospective fournies concernent le Sprint 0. Les résultats des entretiens utilisateurs annoncés comme action du Sprint 1 ne sont pas documentés.

### Processus 2TUP

La méthode 2TUP (*Two Tracks Unified Process*) organise le projet autour de deux branches qui travaillent en parallèle : la branche fonctionnelle et la branche technique.

#### Branche fonctionnelle

Elle vise à comprendre les utilisateurs et les besoins métier :

- analyse de l'existant ;
- cartes d'empathie ;
- personas ;
- définition du problème ;
- cas d'utilisation ;
- parcours utilisateur ;
- backlog.

#### Branche technique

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

### Design Thinking

Le Design Thinking a été utilisé pour garder les organisateurs, exposants et visiteurs au centre des décisions de conception de l'application ExpoSphere.

#### Design thinking

Le Design Thinking est une approche de résolution de problèmes centrée sur l’humain. Elle vise à comprendre en profondeur les besoins réels des utilisateurs afin de concevoir des solutions innovantes, utiles et adaptées. Cette méthode est largement utilisée dans les domaines du design, de la technologie, de l’éducation et de l’innovation pour répondre à des problématiques complexes.

<div align="center">
  <img src="Design Thinking/design_thinking.jpg" alt="Méthodologie Design Thinking" width="700" />
</div>

*Figure : Méthodologie Design Thinking*

Le Design Thinking est particulièrement utilisé pour :

- Encourager la créativité et l’innovation dans la conception de solutions ;
- Proposer des réponses réellement adaptées aux besoins des utilisateurs ;
- Favoriser la collaboration entre différentes équipes de travail ;
- Résoudre des problèmes complexes ou mal définis de manière structurée.

#### Les étapes du Design Thinking

Le processus du Design Thinking se compose de plusieurs étapes essentielles :

- **Empathie (Empathize)** : cette étape consiste à comprendre l’utilisateur en l’observant, en l’interrogeant et en analysant son comportement. L’objectif est d’identifier ses besoins, ses attentes et ses difficultés réelles.
- **Définition du problème (Define)** : elle permet de regrouper les informations collectées afin de formuler un problème clair et centré sur l’utilisateur, souvent exprimé sous forme de question comme : « Comment pourrions-nous améliorer… ? »
- **Idéation (Ideate)** : cette phase consiste à générer un maximum d’idées possibles sans jugement, en utilisant des techniques comme le brainstorming ou le mind mapping afin de stimuler la créativité.
- **Prototype** : elle consiste à créer une version simplifiée de la solution proposée (maquette, interface ou modèle) afin de tester rapidement les idées.
- **Test** : cette dernière étape permet de tester le prototype auprès des utilisateurs, de recueillir leurs retours et d’améliorer la solution en fonction des résultats obtenus.

#### Application au projet

- **Empathie** : cartes d'empathie pour les trois types d'utilisateurs.
- **Définition** : problème formulé autour de la dispersion des informations et des stands.
- **Idéation** : filtres, listes centralisées, statuts des stands et formulaires courts.
- **Prototype** : maquette HTML responsive de la page d'accueil.
- **Test** : validation prévue sur mobile, tablette et ordinateur, puis entretiens avec les utilisateurs.

## Planification

Le cadrage prévoit six sprints de deux semaines. Les durées et contenus des sprints 1 à 5 sont des prévisions, et non des résultats validés.

| Sprint | Contenu planifié | État d'après les documents disponibles |
|---|---|---|
| Sprint 0 | Cadrage, vision, backlog, empathie, personas et conception UI/UX | Terminé ; revue et rétrospective documentées |
| Sprint 1 | Socle Laravel/MySQL et CRUD Secteurs (US01 à US07, 18 points) | À planifier selon le README |
| Sprint 2 | CRUD Événements (US08 à US12, 17 points) | Prévu |
| Sprint 3 | Exposants et Stands (US14 à US19, 29 points) | Prévu |
| Sprint 4 | Authentification, rôles et recherche (US20 à US25, 22 points) | Prévu |
| Sprint 5 | Finitions, tests et déploiement (US13, US26 à US28, 14 points) | Prévu |

Le Product Backlog contient 31 user stories estimées à 134 points : 20 Must, 6 Should, 3 Could et 2 Won't pour le MVP. Ces éléments expriment la planification de référence et ne signifient pas que les fonctionnalités sont achevées.

Le dépôt contient par ailleurs un prototype PHP avec une interface Événements/Secteurs et des endpoints pour quatre ressources. Les documents ne précisent pas dans quel sprint cette réalisation a été produite ; son état fonctionnel est décrit dans la section Réalisation.

## Branche fonctionnelle

La branche fonctionnelle analyse les utilisateurs, leurs besoins et les comportements attendus avant le développement technique. Elle s'appuie sur les cartes d'empathie, les personas, la définition du problème, les questions « Comment pourrions-nous… ? », les parcours de navigation et le diagramme de cas d'utilisation.

### Personas

Les trois personas sont fictifs et synthétisent les hypothèses formulées dans la phase d'empathie ; les sources ne contiennent pas de résultats d'entretiens utilisateurs permettant de les présenter comme des profils validés.

| Persona | Profil | Objectifs et besoins principaux |
|---|---|---|
| Samir Benali — organisateur | 38 ans, Tanger, responsable événementiel, niveau numérique moyen | Publier des événements, suivre les stands, limiter les doublons et maintenir une liste fiable des exposants |
| Salma El Idrissi — exposante | 29 ans, Tétouan, gérante d'une entreprise de cosmétiques, utilise principalement son smartphone | Trouver des salons, comparer les prix et surfaces des stands, s'inscrire et obtenir une confirmation |
| Youssef Amrani — visiteur | 22 ans, Tanger, étudiant, utilise principalement son smartphone | Découvrir les événements à proximité et consulter rapidement les dates, lieux et exposants |

### Parcours utilisateur (User Flow)

Les parcours ci-dessous sont définis par les documents de conception ; ils décrivent la cible fonctionnelle et ne signifient pas que chaque étape est implémentée.

| Acteur | Parcours cible | État observé dans le prototype |
|---|---|---|
| Visiteur | Accueil → recherche/filtre → résultats → détails, avec retour aux filtres si aucun résultat | La maquette visiteur montre ce parcours ; elle n'est pas connectée à l'API |
| Exposant | Événement → connexion ou inscription → stands disponibles → réservation → confirmation | Parcours conçu, réalisation de bout en bout non constatée |
| Organisateur | Connexion → tableau de bord → événements → formulaire → validation → publication et création des stands | L'interface d'administration permet la gestion des événements, mais l'authentification et le tableau de bord décrits ne sont pas constatés |
| Organisateur | Liste des événements → suppression → confirmation ou annulation | Confirmation de suppression présente dans l'interface d'administration |

Les parcours détaillés en diagrammes Mermaid sont conservés dans `docs/conception/user-flow.md`.

### Besoins fonctionnels synthétisés

- Centraliser les informations sur les événements.
- Permettre la gestion des secteurs et événements.
- Donner aux organisateurs une visibilité sur les exposants et les stands.
- Permettre aux exposants de s'inscrire et de réserver un stand.
- Permettre aux visiteurs de rechercher des événements par critères.
- Assurer une consultation adaptée au mobile.

Les fonctionnalités attendues sont priorisées dans le Product Backlog. Les besoins non fonctionnels explicitement documentés comprennent notamment l'interface responsive, la maintenabilité et la sécurité prévues dans le cadrage.

### Carte d'empathie

#### Organisateur

L'organisateur utilise encore Excel, WhatsApp, papier et appels téléphoniques pour gérer les stands. Il ressent du stress lorsqu'il doit vérifier les réservations avant le jour de l'événement. Ses besoins principaux sont une vue claire des stands libres/réservés, une création rapide d'événements et une liste d'exposants fiable.

#### Exposant

L'exposant cherche les salons sur les réseaux sociaux ou par recommandation. Il veut connaître rapidement les dates, la ville, le secteur, le prix et la surface du stand. Ses principales douleurs sont les informations incomplètes, une procédure longue et l'incertitude sur sa réservation.

#### Visiteur

Le visiteur veut savoir quel salon aura lieu près de chez lui. Il recherche principalement la date, le lieu et les exposants présents. Les informations éparpillées et les filtres absents rendent sa recherche difficile.

#### Besoins synthétiques

| Besoin | Utilisateurs | Réponse |
|---|---|---|
| Centraliser les informations | Tous | Une application web unique |
| Éviter les doublons | Organisateur | Statuts libre/réservé |
| S'inscrire rapidement | Exposant | Formulaire court |
| Trouver un événement | Exposant, visiteur | Recherche et filtres |
| Utiliser sur téléphone | Tous | Interface responsive |
| Sécuriser les données | Tous | Authentification et rôles |

### Définition du problème

#### Problème constaté

Les informations relatives aux salons et foires sont dispersées entre plusieurs outils : tableurs, WhatsApp, e-mails, affiches et réseaux sociaux. Les organisateurs disposent de peu de moyens pour suivre les réservations en temps réel, tandis que les exposants et les visiteurs ne disposent pas toujours d'une information fiable.

#### Formulation du problème

**Comment centraliser la publication des événements, l'inscription des exposants et la réservation des stands dans une application web simple, rapide et accessible sur mobile ?**

#### Causes

- Absence de source centralisée.
- Mise à jour manuelle des tableaux et documents.
- Risque d'attribution de plusieurs exposants au même stand.
- Recherche limitée sur les réseaux sociaux.
- Processus d'inscription peu standardisé.

#### Solutions attendues

- CRUD des secteurs et des événements.
- Fiche détaillée pour chaque événement.
- Liste des stands avec leur statut.
- Inscription et authentification des exposants.
- Recherche combinée par mot-clé, secteur, ville et date.
- Interface responsive adaptée aux téléphones.

#### Critères de réussite

- Aucun stand réservé n'est attribué deux fois.
- Un organisateur trouve l'état des stands en un coup d'œil.
- Un exposant réserve en quelques clics après connexion.
- Un visiteur trouve un événement pertinent en trois clics maximum.

### Idéation

Les besoins identifiés ont été transformés en questions « Comment pourrions-nous… ? » :

- Comment permettre à un organisateur de voir immédiatement quels stands sont libres ou réservés ?
- Comment réduire l'inscription d'un exposant à moins de deux minutes ?
- Comment aider un visiteur à trouver un événement en trois clics ?
- Comment éviter qu'un stand soit attribué à plusieurs exposants ?
- Comment rendre les informations utilisables sur un téléphone ?

#### Pistes retenues

| Problème | Idée | Priorité |
|---|---|---|
| Informations dispersées | Accueil centralisé avec événements à venir | Haute |
| Doublons de stands | Statut libre/réservé et contrainte d'unicité | Haute |
| Recherche difficile | Filtres secteur, ville et date | Haute |
| Inscription longue | Formulaire exposant court | Haute |
| Suivi organisateur | Tableau de bord et listes CRUD | Haute |
| Mobilité | Interface responsive mobile first | Haute |
| Évolutions futures | Paiement, QR code, plan interactif | Basse |

L'UI Kit a également été utilisé pour limiter les variations visuelles et permettre une application cohérente des couleurs, boutons, cartes, formulaires et états.

### Diagramme de cas d'utilisation

Le diagramme de cas d’utilisation présente les fonctions principales du système et les interactions entre les acteurs et l’application de gestion des salons et foires. Il permet de définir les besoins fonctionnels, d’identifier les services attendus et de structurer les processus de gestion des événements, des stands et des exposants.

![Diagramme_de_cas_d_utilisation](Diagramme de cas d'utilisation/diagramme-de-cas-utilisation.png)

*Figure : Diagramme de cas d’utilisation de l’application de gestion des salons et foires*

##### Acteurs du système

- Administrateur : gère les événements, les stands et les informations générales de l’application.
- Exposant : consulte les événements disponibles, réserve des stands et suit son statut de réservation.
- Visiteur : consulte les salons et foires, recherche les événements et découvre les exposants.
- Responsable d’événement : organise les salons, valide les réservations et contrôle la disponibilité des stands.

##### Cas d’utilisation principaux

| Cas d’utilisation | Acteur | Description |
| --- | --- | --- |
| Gérer les événements | Administrateur, Responsable d’événement | Créer, modifier, consulter et supprimer les salons ou foires. |
| Gérer les stands | Administrateur, Responsable d’événement | Ajouter, modifier, consulter et supprimer les stands d’un événement. |
| Vérifier la disponibilité des stands | Administrateur, Responsable d’événement | Consulter l’état d’un stand (disponible, réservé, occupé). |
| Réserver un stand | Exposant | Sélectionner un stand disponible et effectuer une réservation. |
| Consulter les détails d’un événement | Exposant, Visiteur | Obtenir les informations sur le salon, la date, le lieu et les exposants participants. |
| Rechercher un exposant ou un secteur d’activité | Visiteur, Exposant | Trouver un exposant, un type de secteur ou un stand selon les critères recherchés. |
| Gérer les exposants | Administrateur | Enregistrer les informations des entreprises et leurs coordonnées. |
| Associer un exposant à un stand | Administrateur, Responsable d’événement | Lier un exposant à un stand réservé selon les règles de disponibilité. |
| Suivre les réservations | Exposant, Responsable d’événement | Consulter le statut de sa demande ou valider une réservation. |

##### Relations entre les cas d’utilisation

- Un administrateur peut gérer les événements, les exposants et les stands.
- Un exposant peut consulter les événements et réserver un stand disponible.
- Un responsable d’événement valide les demandes de réservation et contrôle la disponibilité des emplacements.
- Un visiteur peut seulement consulter les événements et les informations associées, sans modifier les données du système.

##### Règles métier principales

- Un stand ne peut être réservé que s’il est disponible.
- Un exposant peut réserver un ou plusieurs stands selon les capacités de l’événement.
- Un stand appartient à un seul événement.
- Un événement contient plusieurs stands.
- Un exposant appartient à un secteur d’activité précis.
- La réservation ou l’attribution d’un stand doit être validée avant confirmation définitive.

##### Bénéfices du diagramme

Ce diagramme permet de clarifier le comportement attendu de l’application, de faciliter la compréhension des fonctionnalités par les utilisateurs et les développeurs, et de servir de base à la conception détaillée des classes, des interfaces et des traitements du système.

## Branche technique

La branche technique étudie l'architecture, la persistance des données et les outils nécessaires pour répondre aux besoins fonctionnels. Le cadrage retient Laravel, MySQL, Blade, Tailwind CSS, Preline UI, Alpine.js et PHPUnit comme stack cible ; les rôles prévus et les raisons de ces choix sont détaillés dans la section [Stack technologique].

Le prototype réellement présent dans le dépôt suit une architecture différente : interface HTML/Tailwind CSS, JavaScript natif, endpoints HTTP/JSON en PHP natif et stockage dans des fichiers JSON. Cette architecture et ses limites sont décrites dans la section [Architecture logicielle].

### Stack technologique

#### Stack cible définie au cadrage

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

#### Technologies observées dans le prototype du dépôt

L'arborescence `Salons_Foires/` contient actuellement un prototype distinct de la stack cible :

| Couche | Technologie observée | Usage dans les fichiers |
|---|---|---|
| Interface d'administration | HTML, Tailwind CSS chargé par CDN | `frontend/index.html` |
| Interactions | JavaScript natif | `frontend/app.js` |
| Backend | PHP natif | API HTTP/JSON et classes métier |
| Persistance | Fichiers JSON | Données d'événements, secteurs, exposants et stands |

Le prototype ne contient pas de structure Laravel, de vues Blade, de schéma MySQL, de configuration Sanctum ni de suite PHPUnit. Aucun manifeste Composer ou npm et aucune procédure d'installation ne sont présents dans le dossier de l'application ; la version PHP requise et la configuration locale sont donc **à documenter**.

#### Architecture technique cible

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

### Architecture logicielle

#### Architecture cible prévue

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

#### Architecture du prototype présent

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

#### Structure prévue par le cadrage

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

### Prototype (fonctionnalités, classes)

Le prototype disponible dans `Salons_Foires/` est une première réalisation partielle. Il ne couvre pas l'ensemble du MVP décrit dans le backlog.

#### Fonctionnalités présentes dans l'interface

- Consultation, ajout, modification et suppression des événements.
- Recherche d'événements par titre, lieu et ville, et filtre par statut.
- Consultation, ajout, modification et suppression des secteurs.
- Recherche de secteurs par nom ou mot-clé.
- Affichage des détails, confirmations de suppression, notifications et états vides.

Ces fonctionnalités de l'interface d'administration communiquent avec les API Événements et Secteurs.

#### Fonctionnalités disponibles côté API

Des endpoints PHP CRUD (`GET`, `POST`, `PUT`, `DELETE`) existent également pour les exposants et les stands. Les classes de requête valident les champs transmis. Dans l'état du dépôt inspecté, ces deux ressources ne sont pas intégrées à l'interface d'administration ; le parcours complet d'inscription ou de réservation n'est donc pas démontré.

#### Classes présentes

| Classe | Responsabilité observée |
|---|---|
| `Evenement` | Représentation d'un événement : titre, type, description, dates, lieu, ville et statut |
| `Secteur` | Représentation d'un secteur : nom, icône, couleur et description |
| `Exposant` | Représentation d'un exposant et référence à un secteur |
| `Stand` | Représentation d'un stand et références à un événement et, éventuellement, un exposant |
| `EvenementManager`, `SecteurManager`, `ExposantManager`, `StandManager` | Lecture et opérations CRUD sur les données JSON |
| `EvenementRequest`, `SecteurRequest`, `ExposantRequest`, `StandRequest` | Validation des données reçues par les endpoints |
| `JsonStorage` | Lecture et écriture des fichiers de données JSON |
| `ApiResponse` | Format des réponses HTTP/JSON |

#### Données et limites constatées

Les données de démonstration sont stockées dans quatre fichiers : `evenements.json`, `secteurs.json`, `exposants.json` et `stands.json`. Certaines relations sont représentées par des identifiants (`secteur_id`, `evenement_id`, `exposant_id`), mais elles ne reposent pas sur des clés étrangères. Les événements fournis ne contiennent pas de référence à un secteur. Les contraintes métier et l'intégrité relationnelle du modèle prévu restent donc à compléter.

L'authentification, les rôles, la réservation exposant de bout en bout, le paiement et le tableau de bord statistique ne sont pas établis comme fonctionnalités terminées dans le code examiné.

## Conception

La phase de conception transforme les besoins identifiés en parcours, écrans et modèles cohérents.

Les livrables de cette phase sont :

- les parcours utilisateur ;
- les maquettes de l'accueil ;
- le UI Kit ;
- le diagramme de cas d'utilisation ;
- le diagramme de classes ;
- les règles d'interaction et les états de l'interface.

La conception applique les principes suivants : une action principale par écran, une navigation simple, une présentation responsive et des confirmations avant les suppressions.

### Diagramme de classes

#### Diagramme de class:

Le diagramme de classes présente la structure des données de l’application de gestion des salons et foires. Il découle de l’analyse fonctionnelle (diagramme de cas d’utilisation) et des choix techniques présentés précédemment. Il définit les classes principales du système, leurs attributs et les relations qui les unissent.

![Digramme_de_class](Diagramme de classes/diagramme-de-classes.png)

*Figure : Diagramme de classes de l’application de gestion des salons et foires*

##### Description des classes

| Classe | Rôle | Attributs principaux |
| --- | --- | --- |
| Evenement | Représente un salon ou une foire | nom, type, description, dates de début et de fin, lieu, ville, statut |
| Stand | Espace réservable lors d’un événement | numéro, superficie, prix, statut (disponible ou réservé) |
| Exposant | Entreprise qui réserve un ou plusieurs stands | raison sociale, email, téléphone, site web |
| Secteur_activité | Domaine d’activité d’un exposant | nom, description |

##### Relations entre les classes

- Un événement contient un ou plusieurs stands ; un stand appartient à un seul événement.
- Un exposant réserve un ou plusieurs stands ; un stand est réservé par au plus un exposant à la fois.
- Un exposant appartient à un seul secteur d’activité ; un secteur d’activité regroupe plusieurs exposants.

##### Cardinalités

| Relation | Cardinalité |
| --- | --- |
| Evenement — Stand (contient) | 1 — 1..* |
| Exposant — Stand (réserve) | 0..1 — 1..* |
| Exposant — Secteur_activité (appartient à) | 0..* — 1 |

##### Choix de conception

1. Chaque classe possède un identifiant unique (id_evenement, id_stand, id_exposant, id_secteur) qui sert de clé primaire et permet de relier les classes entre elles.
2. L’attribut statut de la classe Stand indique s’il est disponible ou déjà réservé, ce qui évite qu’un même stand soit attribué à deux exposants.
3. Le secteur d’activité est une classe distincte afin de le réutiliser pour plusieurs exposants et de faciliter le filtrage et la recherche des exposants par domaine.
4. Le numéro de téléphone est de type varchar pour conserver le zéro initial et le signe « + ».

### Maquettes

La maquette visiteur est `docs/conception/maquettes/index.html`. Elle propose une page d'accueil responsive avec recherche et filtres, cartes de salons, exposants, programme, accès au badge de démonstration et modales côté navigateur. Elle constitue une maquette autonome et n'est pas connectée au backend PHP.

#### Interface et technologies

La maquette est construite en HTML5 avec CSS personnalisé, des variables CSS et les polices Inter, Plus Jakarta Sans et JetBrains Mono chargées depuis Google Fonts. Les interactions de démonstration sont écrites en JavaScript dans la page.

La charte graphique s'appuie sur le bleu marine (`#1E3A8A`), le bleu principal (`#2563EB`), l'ambre (`#F59E0B`), un fond clair (`#F8FAFC`) et des surfaces blanches. Inter est utilisée pour le texte courant, Plus Jakarta Sans pour les titres et JetBrains Mono pour les codes et identifiants.

Le README et le procès-verbal de la revue Sprint 0 décrivent la maquette comme utilisant Tailwind CSS, Preline UI et Alpine.js. Cette description diffère du fichier de maquette visiteur présent, qui charge du CSS personnalisé et du JavaScript natif ; la technologie effectivement visible dans le fichier est retenue ici. Le texte de présentation de la maquette mentionne aussi une stack prévue, qui ne constitue pas une preuve de son intégration.

La console d'administration constitue un artefact séparé dans `Projet_fil_rouge/Salons_Foires/frontend/` : HTML avec Tailwind CSS via CDN et JavaScript natif, relié aux API PHP pour les événements et les secteurs.

#### Écrans envisagés

| Écran | État dans les fichiers examinés |
|---|---|
| Accueil visiteur | Maquette présente |
| Liste et détails d'événements publics | Maquette / objectif de conception |
| Connexion et inscription | Parcours prévu ; réalisation reliée au backend non constatée |
| Réservation | Fonctionnalité prévue ; parcours de bout en bout non constaté |
| Administration des événements et secteurs | Prototype d'interface relié aux API |
| Administration des exposants et stands | Endpoints serveur présents ; interface intégrée non constatée |

Le procès-verbal de la revue Sprint 0 indique une vérification responsive de la maquette à 375 px, 768 px et 1280 px. Les autres validations d'affichage ne sont pas documentées.

## Réalisation

### État du développement

Le dépôt contient un prototype partiel en PHP, mais pas l'application Laravel/MySQL planifiée dans le cadrage. Le prototype se trouve dans `Salons_Foires/` et comprend une interface d'administration HTML, un script JavaScript, des endpoints PHP et des fichiers JSON de démonstration.

### Structure et technologies effectivement utilisées

```text
Salons_Foires/
├── frontend/
│   ├── index.html       # Interface d'administration HTML et Tailwind CSS via CDN
│   └── app.js           # Interactions et appels HTTP/JSON en JavaScript natif
└── backend/
    ├── api/             # Endpoints Événements, Secteurs, Exposants, Stands
    ├── classes/         # Entités, managers, validations et stockage JSON
    └── database/        # Fichiers JSON de démonstration
```

Le backend est écrit en PHP natif. `JsonStorage` lit et écrit les fichiers JSON ; aucune base MySQL ni configuration Laravel n'est présente dans ce dossier.

### Fonctionnalités implémentées constatées

- Interface d'administration de consultation et gestion CRUD des événements et des secteurs.
- Recherche d'événements par titre, lieu et ville, avec filtre par statut.
- Recherche de secteurs par nom ou mot-clé.
- Affichage des détails, modales de formulaire, confirmation des suppressions, notifications et états vides.
- Endpoints HTTP/JSON CRUD pour les événements, les secteurs, les exposants et les stands.
- Classes de requête assurant des validations de champs, notamment les dates d'événement, les formats de données, l'e-mail d'exposant et les statuts.
- Données d'exemple conservées en JSON pour les quatre ressources.

L'interface web appelle les endpoints Événements et Secteurs. Les endpoints Exposants et Stands existent côté serveur, mais leur gestion n'est pas intégrée à cette interface dans le code examiné.

### Fonctionnalités restant à réaliser ou à valider

- Mise en place de la stack Laravel/MySQL prévue et migration des données JSON vers une base relationnelle.
- Intégration de la gestion des exposants et des stands dans l'interface.
- Parcours complet de réservation et vérification de ses règles métier.
- Authentification, autorisations et rôles.
- Association des événements aux secteurs dans les données actuelles.
- Tests automatisés et tests fonctionnels documentés.
- Déploiement et documentation des étapes d'installation.

Le paiement, la billetterie et le client Android sont hors MVP selon le cadrage. L'absence de captures d'écran de l'application dans les fichiers inspectés est à noter.

### Tests et validation

Aucune suite de tests automatisés, configuration PHPUnit ou commande de test n'est présente dans les fichiers de l'application. Les tests fonctionnels manuels antérieurs ne sont pas documentés.

Lors de la mise à jour de ce rapport, les vérifications suivantes ont été exécutées :

| Vérification | Résultat |
|---|---|
| Analyse syntaxique PHP (`php -l`) sur les 18 fichiers PHP | Réussie : aucune erreur de syntaxe |
| Vérification syntaxique JavaScript (`node --check frontend/app.js`) | Réussie |
| Requêtes HTTP GET vers l'interface et les quatre endpoints API | Réussies : réponses HTTP 200 et données JSON lisibles |

Ces vérifications confirment uniquement le chargement et la syntaxe du prototype ; elles ne remplacent ni les tests automatisés métier ni la validation du MVP complet. Les problèmes précédemment détectés et les corrections associées sont **non documentés**.

### Environnement et difficultés

Le dossier de l'application ne contient pas de manifeste Composer/npm, de procédure de démarrage, ni de documentation de versions requises. L'environnement de développement utilisé pour produire le prototype et les difficultés rencontrées sont **à documenter**.

### Interfaces

Deux interfaces distinctes sont présentes dans le dépôt et ne doivent pas être confondues.

#### Maquette visiteur

`docs/conception/maquettes/index.html` est une maquette HTML/CSS autonome de la page d'accueil visiteur ExpoSphere. Elle présente la recherche, les catégories, les salons, les exposants, le programme et des dialogues de démonstration. Elle utilise des données et comportements côté navigateur ; elle n'est pas reliée aux API PHP de l'administration.

#### Prototype d'administration

`Projet_fil_rouge/Salons_Foires/frontend/index.html` et `app.js` forment l'interface d'administration présente. Elle permet de consulter et gérer les événements et les secteurs avec une recherche, un filtre de statut, des formulaires modaux, des confirmations de suppression, des notifications et des états vides. Elle communique avec les endpoints PHP correspondants.

Les endpoints d'exposants et de stands sont présents côté serveur, mais aucune interface de gestion correspondante n'est reliée à l'administration examinée. Les parcours authentifiés, les rôles et la réservation de bout en bout ne sont pas implémentés dans cette interface.

#### Adaptation et accessibilité

La maquette visiteur comporte des règles responsive. Les vérifications responsive documentées dans le procès-verbal du Sprint 0 concernent 375 px, 768 px et 1280 px. Aucun résultat de test d'accessibilité formel n'est fourni. Les validations de fonctionnalités effectuées avant cette mise à jour ne sont pas documentées.

## Conclusion

Le Sprint 0 a produit les éléments de cadrage, d'analyse et de conception documentés dans ce rapport. Le dépôt contient aussi un prototype composé d'une interface d'administration pour les événements et les secteurs, d'endpoints PHP pour quatre ressources et de données JSON de démonstration. Les vérifications syntaxiques et les requêtes de lecture décrites dans la section Réalisation ont réussi ; elles ne démontrent pas la conformité du produit complet.

Le prototype ne correspond pas encore à la stack cible Laravel/MySQL et ne réalise pas le MVP complet. La gestion intégrée des exposants et des stands, le parcours de réservation, l'authentification, les rôles, une base relationnelle, les tests automatisés métier et le déploiement restent à réaliser ou à valider. Selon le README, le Sprint 1 reste à planifier ; les documents de sprint fournis ne permettent pas d'attribuer le prototype à un sprint précis.

Les travaux futurs devront rapprocher l'implémentation du cadrage et mettre à jour les documents de suivi au fil des sprints. Le paiement en ligne, la billetterie, le plan interactif, les notifications et l'application Android restent hors MVP ou prévus comme évolutions ultérieures. Les difficultés rencontrées et les compétences acquises ne sont pas documentées dans les sources examinées.
