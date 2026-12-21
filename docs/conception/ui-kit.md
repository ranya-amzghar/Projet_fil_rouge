# UI Kit - ExpoSphere

Ce document décrit le système visuel réellement appliqué dans la maquette `maquettes/index.html`.

La maquette utilise du CSS personnalisé dans une balise `<style>`, Google Fonts et des composants HTML natifs. Les variables CSS centralisent les couleurs principales.

## 1. Identité visuelle

**ExpoSphere** utilise une identité professionnelle et institutionnelle :

- Bleu marine pour la confiance et la navigation.
- Bleu vif pour les actions principales.
- Ambre pour l'énergie et les accents secondaires.
- Gris bleuté clair pour les fonds et les séparations.
- Vert pour les états disponibles ou réservables.
- Rouge rosé pour les catégories alimentaires ou les états importants.

## 2. Typographie

Polices chargées depuis Google Fonts :

| Usage | Police | Graisse |
|---|---|---|
| Texte courant | Inter | 400, 500, 600, 700 |
| Titres | Plus Jakarta Sans | 600, 700, 800 |
| Codes, stands, badges | JetBrains Mono | 500, 600 |

```css
font-family: 'Inter', system-ui, -apple-system, sans-serif;
font-family: 'Plus Jakarta Sans', system-ui, sans-serif;
font-family: 'JetBrains Mono', monospace;
```

### Échelle de texte

| Élément | Taille |
|---|---|
| Titre principal | `clamp(1.95rem, 3.6vw, 2.8rem)` |
| Titres de section | `clamp(1.4rem, 2.5vw, 1.85rem)` |
| Sous-titre de carte | 1.1 rem |
| Texte courant | 0.9 à 1.04 rem |
| Métadonnées | 0.75 à 0.86 rem |

Les titres utilisent `line-height: 1.25` et une couleur principale sombre. Les liens héritent de la couleur du texte et sont stylisés au survol.

## 3. Palette

### Variables principales

| Rôle | Variable | Valeur |
|---|---|---|
| Bleu marine | `--color-navy` | `#1E3A8A` |
| Bleu principal | `--color-primary` | `#2563EB` |
| Bleu au survol | `--color-primary-hover` | `#1D4ED8` |
| Bleu très clair | `--color-primary-soft` | `#EFF6FF` |
| Bleu doux | `--color-soft-blue` | `#DBEAFE` |
| Accent ambre | `--color-accent` | `#F59E0B` |
| Accent ambre foncé | `--color-accent-dark` | `#D97706` |
| Fond de page | `--color-bg` | `#F8FAFC` |
| Surface | `--color-surface` | `#FFFFFF` |
| Bordure | `--color-border` | `#E5E7EB` |
| Texte principal | `--color-text-main` | `#1F2937` |
| Texte secondaire | `--color-text-muted` | `#4B5563` |
| Succès | `--color-success` | `#10B981` |
| Fond succès | `--color-success-bg` | `#ECFDF5` |
| Texte succès | `--color-success-text` | `#047857` |
| Fond avertissement | `--color-warning-bg` | `#FFFBEB` |
| Texte avertissement | `--color-warning-text` | `#B45309` |

### Fonds spécifiques

| Usage | Couleur ou dégradé |
|---|---|
| Navbar | `rgba(255, 255, 255, 0.94)` avec `backdrop-filter: blur(10px)` |
| Hero | Dégradé blanc vers `#EFF6FF`, avec halos bleus et ambre |
| Footer | `#1F2937` |
| Bas du footer | Texte `#94A3B8`, bordure `#1E293B` |
| Conférences | Surface blanche ou fond principal selon la section |

### Couleurs des cartes de salons

| Catégorie | Dégradé |
|---|---|
| Technologie | `#1E3A8A` -> `#2563EB` -> `#60A5FA` |
| Artisanat | `#78350F` -> `#D97706` -> `#F59E0B` |
| Immo & BTP | `#1E3A8A` -> `#1D4ED8` -> `#3B82F6` |
| Emploi | `#1F2937` -> `#374151` -> `#2563EB` |
| Agroalimentaire | `#881337` -> `#E11D48` -> `#FB7185` |

## 4. Rayons, ombres et espacements

| Élément | Valeur |
|---|---|
| Rayon moyen | `--radius-md: 10px` |
| Rayon des grandes cartes | `--radius-lg: 16px` |
| Ombre légère | `--shadow-sm` |
| Ombre moyenne | `--shadow-md` |
| Ombre forte | `--shadow-lg` |
| Conteneur | largeur maximale 1200 px, padding horizontal 20 px |
| Espacement des sections | 52 px vertical |
| Espacement intérieur des cartes | 18 à 24 px |

## 5. Boutons

### Bouton principal

- Fond : `var(--color-primary)`
- Texte : blanc
- Rayon : `var(--radius-md)`
- Ombre : légère, bleue
- Au survol : fond `var(--color-primary-hover)`, déplacement vertical de 1 px

### Bouton secondaire

- Fond : blanc
- Texte : `var(--color-text-main)`
- Bordure : `var(--color-border)`
- Au survol : fond bleu très clair, bordure `#BFDBFE` et texte marine

### Bouton accent

- Fond : `var(--color-accent)`
- Texte : `#1F2937`
- Au survol : `#FBBF24`

Tous les boutons utilisent `border-radius: 10px`, `font-weight: 600`, une transition de 160 ms et une taille de padding adaptée via `btn-sm`.

## 6. Composants principaux

### 6.1 Navbar

- Position : sticky, en haut de page
- Hauteur : 70 px
- Fond : blanc semi-transparent avec effet de flou
- Bordure basse : `var(--color-border)`
- Logo : marque carrée 36 px avec dégradé bleu marine/bleu vif
- Navigation : liens espacés de 26 px
- Actions : boutons Connexion et Mon E-Badge QR
- Mobile : bouton menu 40 px avec une liste déroulée sous la navbar

Breakpoint mobile : les liens et actions sont masqués sous 640 px.

### 6.2 Hero visiteur

- Deux colonnes sur les grands écrans : `1.3fr 0.9fr`
- Fond blanc vers bleu très clair
- Pill : bleu très clair sur texte bleu principal
- H1 : police Plus Jakarta Sans, en gras
- Mot mis en valeur : bleu principal
- Barre de recherche : trois zones sur bureau, une seule colonne sur mobile
- Carte featured « Spotlight » :
  - surface blanche
  - bordure grise
  - rayon 20 px
  - en-tête bleu dégradé
  - trois statistiques miniatures

### 6.3 Filtres et catégories

Les catégories sont présentées dans une grille de cinq cartes sur bureau :

- Surface blanche
- Bordure grise
- Rayon 14 px
- Icône dans un carré de 40 px
- État actif : bordure bleue et fond bleu très clair

Les chips de filtre sont arrondis (`999px`) avec une variante active bleue.

### 6.4 Cartes de salons

Structure :

1. Image ou couverture colorée de 162 px
2. Badges en verre ou états disponibles/payants
3. Corps blanc avec métadonnées, titre, description et statistiques
4. Actions en deux colonnes

Comportement :

- 3 colonnes sur desktop
- 2 colonnes sous 1023 px
- 1 colonne sous 640 px
- Au survol : déplacement de 4 px et ombre moyenne

Badges :

- Glass : fond blanc transparent, flou 6 px
- Gratuit : vert clair sur vert foncé
- Payant : ambre clair sur ambre foncé

### 6.5 Exposants

- Grille de 4 cartes sur desktop
- 2 cartes sous 1023 px
- 1 carte sous 640 px
- Logo exposant : carré 44 px, fond bleu très clair
- Stand : police JetBrains Mono, badge bleu clair

### 6.6 Programme

- Liste en une colonne ou cartes adaptées au breakpoint
- Carte de session avec heure latérale
- Colonne temps sur fond bleu très clair
- Bouton favori en verre avec fond blanc
- État favori : fond ambre clair, bordure ambre

### 6.7 Étapes « Comment ça marche »

- Trois cartes en ligne sur desktop
- Une carte par ligne sous 1023 px
- Surface blanche
- Bordure grise
- Rayon 16 px
- Numéro : carré bleu de 36 px, texte blanc

### 6.8 Modales

#### Modal E-Badge

- Overlay fixe, fond sombre semi-transparent
- Effet de flou 4 px
- Surface blanche, rayon 20 px
- En-tête bleu dégradé
- QR : 168 px, bordure grise, fond blanc
- Code ticket : JetBrains Mono, bleu sur fond bleu clair

#### Modal Authentification

- Même overlay et conteneur que les modales
- Champs avec bordure grise et rayon 10 px
- Label en gras, taille 0.84 rem

### 6.9 Toast

- Position fixe en bas à droite
- Fond `#1F2937`
- Texte blanc
- Rayon 12 px
- Ombre forte
- Largeur maximale 360 px

### 6.10 Footer

- Fond `#1F2937`
- Texte `#D1D5DB`
- Quatre colonnes sur desktop
- Deux colonnes sous 1023 px
- Une colonne sous 640 px
- Titres blancs
- Liens secondaires gris avec survol blanc
- Bas de page séparé par une bordure

## 7. Responsive

| Breakpoint | Comportement |
|---|---|
| 1023 px et moins | Hero en une colonne, catégories 3 colonnes, salons 2 colonnes, exposants 2 colonnes, étapes en une colonne, footer 2 colonnes |
| 640 px et moins | Menu mobile, recherche en une colonne, catégories 2 colonnes, salons 1 colonne, exposants 1 colonne, footer 1 colonne |

## 8. Accessibilité visuelle

- Les états actifs utilisent une combinaison couleur + bordure ou texte.
- Les badges disponibles utilisent vert et texte vert foncé.
- Les boutons principaux contrastent le bleu avec le blanc.
- Le texte courant reste gris sur fond blanc ou gris très clair.
- Les liens du footer passent au blanc au survol.
- Les champs utilisent une bordure bleue au focus via leurs règles CSS.
- Les modales utilisent un overlay sombre et une surface clairement séparée du fond.
