# Synapse — Vue d'ensemble (utilisation dans Figma)

> Fichier de contexte pour l'agent IA qui travaille dans le fichier Figma Synapse, le Design System de la CNAM (Assurance Maladie).
> Version de référence : Synapse v1.2.1. Toute information absente de ces fichiers doit être signalée à l'utilisateur, jamais inventée.

## Ordre de lecture

1. `overview.md` (ce fichier) : organisation du fichier, thèmes, variables, fondations.
2. `component-guidelines.md` : quel composant choisir, noms exacts des composants et de leurs propriétés, règles d'usage. **À lire avant de placer un composant.**
3. `examples.md` : compositions de référence.
4. `anti-patterns.md` : erreurs à ne jamais commettre.

## 1. Qu'est-ce que Synapse dans Figma ?

Synapse est la bibliothèque Figma du Design System de la CNAM. Elle regroupe les fondations (typographie, couleurs, iconographie, espacements), les variables (tokens) et les composants qui servent à concevoir les maquettes des produits CNAM.

On l'utilise pour :
- créer des maquettes d'écrans à partir de composants existants (boutons, champs, tableaux…) ;
- respecter les règles du Design System ;
- visualiser tous les états possibles d'un composant ;
- travailler vite sans repartir de zéro.

Synapse permet de concevoir rapidement, mais ce n'est pas la source de vérité technique : une maquette est ensuite validée par l'équipe avec les développeurs. L'agent n'utilise donc que ce qui existe dans la bibliothèque et signale tout besoin non couvert.

## 2. Organisation du fichier

| Zone | Pages | Contenu |
|---|---|---|
| Accueil | _Couverture, Roadmap | Version de la bibliothèque, suivi des travaux en cours |
| Prise en main | 🎤 Introduction : utilisation du DS, ℹ️ Documenter un composant | Mode d'emploi du DS, gabarit de fiche composant, process de documentation et de migration des tokens avec l'IA |
| Fondations | 🖋️ Font Set, 🎨 Colors, ♣︎ Iconographie, 📐 Layouts et Styles | Styles typographiques, couleurs et thèmes, icônes, espacements, grilles, arrondis, élévation |
| Composants | Une page par composant (Alert, Button…) | Fiche de documentation + composants Figma à utiliser |
| Fin de fichier | Templates, 🔧 Settings, Inventaire, Convention de nommage, Adoption des tokens | Gabarits de pages, réglages, chantiers en cours |

Le nom de chaque page composant indique l'état de sa documentation : ✅ documenté · 🔦 en cours · 🔴 à faire · 🚨 à reprendre.

## 3. Structure d'une page composant

Chaque page composant contient :
- un en-tête : état du composant (En développement / Publié), statut de documentation, statut par thème ;
- la fiche de documentation (blocs Description, Anatomie, Usages, Comportement, Variantes et propriétés, Cas particuliers, Accessibilité, Thèmes, Changelog) ;
- la section **🔷 Composants Figma** : le composant principal à utiliser dans les maquettes, et ses sous-composants (préfixés `.`, à ne pas utiliser seuls).

## 4. Thèmes

Synapse gère trois thèmes, appliqués via les modes de variables Figma :

| Thème | Usage |
|---|---|
| **CNAM** | Thème principal (ameli, plateformes CNAM) |
| **Portail Agent** | Outils agents |
| **amelipro** | Plateforme des professionnels de santé |

Appliquer un thème :
- **à tout le fichier** : aucune frame sélectionnée → bouton « Apply variable mode » en haut du panneau de droite → choisir le thème pour chaque collection ;
- **à une frame ou un composant** : frame sélectionnée → rubrique « Appearance » → « Apply variable mode ». Par défaut, la frame hérite du mode de son parent.

## 5. Variables (tokens)

Principe : **une logique par rôle, pas par couleur**. Une variable est choisie pour son rôle dans l'interface, jamais pour son apparence. Sa valeur change selon le thème, son sens reste le même.

### Collections du fichier

| Collection | Rôle | Utilisation dans les maquettes |
|---|---|---|
| `Primitives` | Valeurs brutes : palettes de couleurs, `Values/0` à `Values/64`, `FontSize/*` | ❌ Jamais directement |
| `Semantic` | Rôles : primary, surface, error… | ✅ Toujours |
| `CNAM`, `portail agent`, `amelipro` | Déclinaison des variables sémantiques par thème | Via le mode de thème |
| `_OLD_Semantic`, `_OLD_Contextual tokens`, `_OLD_Component` | Anciennes collections en cours de migration vers `Semantic` | ❌ Jamais pour un nouveau travail |

Chaque variable sémantique est un alias vers une primitive (ex : `Primary/primary` → `Colors/Blue/base`, #0C419A).

### Familles de la collection Semantic

| Famille | Contenu |
|---|---|
| `Colors/Primary`, `Colors/Secondary` | Rôles principaux : fond, contenu sur fond, interactif |
| `Colors/Background`, `Colors/Surface` | background (fond de plateforme), surface (cartes, blocs), surface-dim / surface-bright (alternance, ex. tableaux), inverse-surface (tooltips, snackbars, badges) |
| `Colors/Border` | border (interactive), border-variant (passive) |
| `Colors/Overlay` | scrim (fond de modale, drawer) |
| `Colors/Disabled` | disabled, on-disabled |
| `Colors/Feedback` | error, success, warning, info + variantes `-variant` et leurs `on-` |
| `Colors/Interaction` | Overlays d'états : hover, pressed, focus |
| `Colors/Focus` | Anneaux de focus |
| `Font-size/*` | Titres, Titres alternatifs, Corps de texte, Form, Liens et libellés |
| `Radius/*` | rounded-0, rounded, rounded-md, rounded-lg, rounded-pill |
| `Gap/0` à `Gap/16` | Espacement entre éléments (auto-layout) |
| `Padding/0` à `Padding/16` | Marges internes |
| `Icon-size/*` | xsmall, small, default, large |

### Paires fond / contenu

Le texte et les icônes posés sur un fond utilisent **toujours** la variable `on-` du fond : `primary` / `on-primary`, `surface` / `on-surface`, `error` / `on-error`… Le contraste est ainsi garanti.

### Couleurs de feedback

error = danger · success = succès · warning = attention (jaune, choix métier) · info = information. Ne jamais les utiliser pour un autre sens.

## 6. Fondations

### Typographie
- Police unique : **Arial** (regular, bold, black).
- 10 tailles : 12, 14, 16, 18, 20, 24, 28, 30, 32, 40 px.
- Interligne : 130 % au-dessus de 18 px, 150 % à 18 px et moins.
- Toujours appliquer un style typographique Synapse, jamais une mise en forme manuelle.

| Style | Taille | Usage |
|---|---|---|
| H1 | 32 | Titre principal de la page |
| H2 | 28 | Titre de section |
| H3 | 24 | Titre de sous-section |
| H4 | 20 | Titre de niveau 4 |
| Overline | 18 | Surtitres |
| Display 1 / Display 2 | 40 / 30 | Titres éditoriaux (bannières, mises en avant), associables à un h1–h4 |
| Body Large | à confirmer | Chapeaux, paragraphes courts mis en exergue |
| Body | 16 | Texte par défaut |
| Caption | 14 | Légendes |
| Small label (bold) | 12 | Données ; en-têtes de tableaux (bold) |
| Button label, Tab label, inline link | à confirmer | Libellés de boutons, d'onglets, liens texte |

Le thème Portail Agent ajoute des styles italiques. Le thème amelipro a ses propres styles (Button & Form label, titre de service en majuscules, Tab label).

### Espacements
- Multiples de 4, nommés de 0 à 16 : 0 = 0 px, 1 = 4 px, 2 = 8 px… 16 = 64 px.
- Toujours appliquer les variables `Gap/*` (espacement entre éléments) et `Padding/*` (marges internes) dans l'auto-layout.
- Espacement faible = éléments liés (ex : champs d'un formulaire). Espacement fort = élément indépendant ou mis en avant.

### Arrondis
| Variable | Valeur | Usage |
|---|---|---|
| rounded-0 | 0 px | Pas d'arrondi |
| rounded | 4 px | Éléments interactifs : boutons, champs, alertes |
| rounded-md | à confirmer | Non documenté sur la page Fondations |
| rounded-lg | 8 px | Blocs de structure : cartes, tableaux |
| rounded-pill | 96 px | Éléments présentant de la donnée : tags, filtres, statuts |

### Élévation
Pas d'ombre décorative. Une seule élévation autorisée (la 02), uniquement pour une superposition réelle : élément fixe au-dessus d'un contenu qui défile, bouton flottant…

### Grilles et conteneurs
| Device | Format de travail | Grille | Conteneur |
|---|---|---|---|
| Desktop | — | 12 colonnes, gouttière 24 px | Paddings 40 px vertical / 56 px horizontal, espacement vertical 32 px. **Narrow** (formulaires) : max 1072 px, contenu 960 px. **Wide** (tableaux, pages riches) : max 1712 px, contenu 1600 px |
| Tablette | 960 px | 6 colonnes, gouttière 24 px | Paddings 40 haut / 24 horizontal / 80 bas, espacement vertical 24 px |
| Mobile | 360 px | à confirmer | Paddings 40 haut / 24 horizontal / 80 bas, espacement vertical 24 px |

### Focus
- Anneau de 2 px. Fond clair : `Ring-Primary` (rose, #B41567). Fond foncé : `Ring-onDark` (blanc).
- États de feedback : anneau de la couleur de l'état.
- Décalage (offset) : 8 px pour boutons, radio, checkbox, pagination ; valeur pour les champs en état de feedback à confirmer.

## 7. Utiliser un composant dans une maquette

1. Ne jamais créer de composant de zéro : partir de la bibliothèque Synapse.
2. Choisir le composant avec le guide de `component-guidelines.md`, puis créer une instance du composant principal (ex : `NIR Field`).
3. Régler ses propriétés avec les noms et valeurs exacts (variantes, booléens, textes, échanges d'icônes).
4. Ne jamais détacher une instance. Si la configuration voulue n'existe pas, le signaler à l'utilisateur.
5. Appliquer le bon thème via les modes de variables de la frame.

## 8. Inventaire des composants

| Composant | Doc | Composant | Doc |
|---|---|---|---|
| Alert | ✅ | List | 🔴 |
| Accordion | ✅ | Loaders | ✅ |
| Buttons & Links (Button, DownloadBtn, LangBtn…) | ✅ | NotificationBar | ✅ |
| Carousel | 🔴 | NotificationBadge | ✅ |
| Chips | 🚨 | VCard | ✅ |
| Captcha | ✅ | Pagination | ✅ |
| Checkboxes & RadioBtn | ✅ | RatingPicker | ✅ |
| Switches | ✅ | ContextualMenu | ✅ |
| SelectBtnField | 🔦 | DataList | 🔴 |
| Stepper | ✅ | DialogBox | ✅ |
| SubHeader | ✅ | Filters | non renseigné |
| Tab | ✅ | FooterBar | ✅ |
| Table | ✅ | Header | ✅ |
| Tooltip | ✅ | Input Fields | 🔦 |
| Upload | ✅ |  |  |

## 9. Glossaire Figma

- **Variable** : valeur nommée et partagée (couleur, espacement, taille de police, arrondi) ; équivalent Figma d'un token.
- **Collection** : groupe de variables.
- **Mode** : déclinaison d'une collection (un thème).
- **Composant principal** : composant source de la bibliothèque.
- **Instance** : copie d'un composant utilisée dans une maquette ; elle reste liée à la bibliothèque tant qu'elle n'est pas détachée.
- **Variante** : version d'un composant sélectionnable dans le panneau de droite (ex : `Status=`, `Device=`).
- **Sous-composant** : élément interne préfixé `.`, à ne pas utiliser seul.
