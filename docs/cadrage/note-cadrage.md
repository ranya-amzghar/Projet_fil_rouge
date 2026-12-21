# Note de cadrage — Application de Salons & Foires

| | |
|---|---|
| **Projet** | Application de Salons & Foires |
| **Porteuse du projet** | Ranya Amzghar |
| **Contexte** | Projet Fil Rouge / PFE — formation SOLICODE (SIMPLON / OFPPT) |
| **Version** | 1.0 — Sprint 0 |
| **Date** | 20 décembre 2026 |

## 1. Contexte

Au Maroc, l'organisation de salons et de foires (salons professionnels, foires commerciales, événements sectoriels) repose encore largement sur des outils dispersés : tableurs, messageries, formulaires papier. Les organisateurs peinent à suivre les inscriptions des exposants et l'occupation des stands ; les exposants ont peu de visibilité sur les événements à venir ; les visiteurs n'ont pas de source unique d'information.

## 2. Problématique

> Comment centraliser la publication des événements, l'inscription des exposants et la réservation des stands dans une application web simple, accessible depuis un téléphone comme depuis un ordinateur ?

## 3. Objectifs

**Objectif général** : fournir une application web de gestion de salons et foires.

**Objectifs spécifiques**

1. Permettre la gestion complète (CRUD) des événements et des secteurs d'activité.
2. Permettre l'enregistrement des exposants et la réservation des stands.
3. Offrir aux visiteurs une consultation claire des événements, filtrable par secteur, ville et date.
4. Garantir une interface responsive (mobile first).
5. Livrer un code simple, structuré et maintenable (Laravel, MySQL, Tailwind CSS, Preline UI).

## 4. Périmètre

### Inclus (MVP)

- Module Événement : liste, ajout, modification, suppression, détails.
- Module Secteur d'activité : liste, ajout, modification, suppression, détails.
- Module Exposant : inscription, profil, liste.
- Module Stand : création, affectation à un exposant, statut (libre / réservé).
- Authentification et rôles : administrateur/organisateur, exposant.
- Recherche et filtres.

### Exclu (hors MVP)

- Paiement en ligne.
- Application mobile native Android (Kotlin) : prévue après le MVP, l'API Laravel Sanctum la rendra possible.
- Billetterie visiteur et QR code.
- Plan interactif des stands.
- Messagerie temps réel.

## 5. Parties prenantes

| Partie prenante | Rôle | Attentes |
|---|---|---|
| Ranya Amzghar | Développeuse, Product Owner et Scrum Master (projet individuel) | Livrer un MVP fonctionnel et documenté |
| Encadrant(e) / formateur(trice) | Évaluation | Respect de la méthode, qualité du code et des livrables |
| Organisateurs | Utilisateurs cibles | Gain de temps, vision claire des stands |
| Exposants | Utilisateurs cibles | Inscription simple, visibilité |
| Visiteurs | Utilisateurs cibles | Information fiable et rapide |

## 6. Modèle de données initial

Quatre entités principales :

- **Secteur d'activité** (id, nom, description)
- **Événement** (id, titre, description, date début, date fin, lieu, ville, statut, id secteur)
- **Exposant** (id, raison sociale, contact, email, téléphone, id secteur)
- **Stand** (id, numéro, surface, prix, statut, id événement, id exposant)

Relations : un secteur regroupe plusieurs événements et plusieurs exposants ; un événement contient plusieurs stands ; un stand est affecté à au plus un exposant ; un exposant peut occuper plusieurs stands.

## 7. Organisation et méthode

- Méthode **Scrum**, sprints de 2 semaines.
- **Sprint 0** : cadrage, backlog, analyse et conception UI/UX (sans développement).
- Sprints suivants : développement incrémental par module (Secteur, Événement, Exposant, Stand, Authentification).
- Outils : GitHub (versionnage, issues), Figma (maquettes), Markdown (documentation).

## 8. Planning prévisionnel

| Sprint | Objectif | Durée |
|---|---|---|
| 0 | Cadrage, backlog, analyse, conception | 2 semaines |
| 1 | Base de données + CRUD Secteur d'activité | 2 semaines |
| 2 | CRUD Événement | 2 semaines |
| 3 | Exposants et Stands | 2 semaines |
| 4 | Authentification, rôles, recherche/filtres | 2 semaines |
| 5 | Tests, corrections, déploiement, soutenance | 2 semaines |

## 9. Livrables

Documents de cadrage, vision produit, Product Backlog, analyse (empathie, personas), conception (user flow, UI kit, maquette HTML), puis application fonctionnelle, jeu d'essai et rapport final.

## 10. Risques

| Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|
| Projet mené seule : charge importante | Moyenne | Élevé | Périmètre MVP strict, priorisation MoSCoW |
| Prise en main de Laravel | Moyenne | Moyen | Sprint 1 sur un module court (Secteurs), documentation officielle, tests PHPUnit |
| Dérive du périmètre | Moyenne | Moyen | Backlog figé par sprint, extras en « Won't » |
| Perte de données / code | Faible | Élevé | Commits GitHub réguliers |
| Maquette éloignée du besoin réel | Faible | Moyen | Validation par personas et retours utilisateurs |

## 11. Critères de succès

- Les 4 modules du MVP fonctionnent de bout en bout.
- Interface utilisable sur mobile (320 px) et ordinateur.
- Architecture Laravel respectée (logique dans les contrôleurs et modèles, pas dans les vues) et fonctionnalités couvertes par des tests PHPUnit.
- Documentation et sprints à jour sur GitHub.
