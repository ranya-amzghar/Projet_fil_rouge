# Personas

Trois personas fictifs, construits à partir de la phase d'empathie.

---

## Persona 1 — Samir Benali, l'organisateur

| | |
|---|---|
| **Âge** | 38 ans |
| **Ville** | Tanger |
| **Métier** | Responsable événementiel d'une agence |
| **Niveau numérique** | Moyen (Excel, WhatsApp, e-mail) |
| **Appareil principal** | Ordinateur portable au bureau, smartphone sur le terrain |

> « Le jour du salon, je dois savoir en un coup d'œil quels stands sont occupés. »

**Objectifs**
- Publier un événement rapidement.
- Suivre les inscriptions et l'occupation des stands.
- Avoir une liste d'exposants fiable.

**Frustrations**
- Tableurs multiples et versions contradictoires.
- Relances manuelles.
- Erreurs d'attribution de stands.

**Scénario type** : crée un salon de l'artisanat, ajoute 40 stands, consulte chaque soir le nombre de réservations.

**Fonctionnalités clés** : CRUD événements, secteurs, stands, liste des exposants.

---

## Persona 2 — Salma El Idrissi, l'exposante

| | |
|---|---|
| **Âge** | 29 ans |
| **Ville** | Tétouan |
| **Métier** | Gérante d'une petite entreprise de cosmétiques naturels |
| **Niveau numérique** | Bon (réseaux sociaux, e-commerce) |
| **Appareil principal** | Smartphone |

> « Je veux m'inscrire à un salon depuis mon téléphone, sans paperasse. »

**Objectifs**
- Trouver les salons de son secteur.
- Réserver un stand adapté à son budget.
- Recevoir une confirmation claire.

**Frustrations**
- Informations incomplètes (prix, surface, dates).
- Formulaires longs, démarches par téléphone.
- Pas de visibilité sur les stands restants.

**Scénario type** : cherche un salon « Beauté & bien-être » à Tanger, compare deux stands, réserve celui à 1 500 MAD.

**Fonctionnalités clés** : inscription, filtres, liste des stands avec prix, réservation.

---

## Persona 3 — Youssef Amrani, le visiteur

| | |
|---|---|
| **Âge** | 22 ans |
| **Ville** | Tanger |
| **Métier** | Étudiant en informatique |
| **Niveau numérique** | Très bon |
| **Appareil principal** | Smartphone |

> « Je veux savoir ce qui se passe près de chez moi ce mois-ci. »

**Objectifs**
- Découvrir les salons tech et emploi.
- Connaître date, lieu et exposants.
- Partager l'événement avec ses amis.

**Frustrations**
- Informations éparpillées sur les réseaux sociaux.
- Pas de filtre par centre d'intérêt.

**Scénario type** : ouvre le site, filtre sur « Informatique » et « Tanger », consulte le salon de l'emploi, note la date.

**Fonctionnalités clés** : accueil avec événements à venir, filtres, page détails.

---

## Matrice personas × fonctionnalités

| Fonctionnalité | Samir | Salma | Youssef |
|---|:-:|:-:|:-:|
| Créer / modifier un événement | ● | | |
| Gérer les secteurs | ● | | |
| Créer des stands | ● | | |
| S'inscrire comme exposant | | ● | |
| Réserver un stand | | ● | |
| Filtrer les événements | ○ | ● | ● |
| Consulter les détails | ○ | ● | ● |

● usage principal — ○ usage secondaire
