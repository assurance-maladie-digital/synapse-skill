# Synapse — Règles des composants (agent IA Figma)

> Fichier de contexte pour l'agent IA qui travaille dans le fichier Figma Synapse.
> Prérequis : `overview.md`. Exemples : `examples.md`. Erreurs à éviter : `anti-patterns.md`.
> Les noms de composants, de propriétés et de valeurs sont donnés **exactement** comme dans Figma, fautes de frappe comprises (ex : `Standad`, `Unwraped`). Ne pas les corriger : l'agent doit les reprendre à l'identique pour paramétrer une instance.

## 1. Règles générales pour l'agent

1. **Toujours partir d'un composant Synapse existant.** Chercher le composant par son nom exact (tableau section 3), créer une instance, puis régler ses propriétés. Ne jamais redessiner un composant avec des frames, rectangles ou textes.
2. **Ne jamais détacher une instance.** Si une configuration n'existe pas, le dire à l'utilisateur au lieu de contourner.
3. **Ne pas utiliser les sous-composants** (préfixés `.` ou `_`) seuls dans une maquette. Seul le composant principal est utilisé.
4. **Paramétrer par les propriétés.** Utiliser les noms de propriétés et les valeurs listés ici. Une propriété ou une valeur absente de ce fichier n'existe pas : ne pas l'inventer.
5. **Remplir les textes avec du contenu réaliste**, jamais de lorem ipsum. Libellés courts, explicites, en français.
6. **Lier toute valeur à une variable `Semantic`** (couleur, espacement, arrondi, taille de police) pour les éléments ajoutés autour des composants. Jamais de valeur brute ni de primitive.
7. **Appliquer le thème** demandé (CNAM, Portail Agent, amelipro) via le mode de variables de la frame. Sans précision, demander lequel.
8. **Adapter au device** : utiliser `Device=Mobile` dans une frame mobile (360 px) et `Device=Desktop` sur desktop, quand la propriété existe.
9. **En cas de doute** sur le choix d'un composant ou d'une variante, poser une question courte plutôt que deviner.
10. **Ne pas modifier les composants principaux** de la bibliothèque, uniquement les instances dans la maquette.

## 2. Quel composant choisir ?

### Informer l'utilisateur
| Besoin | Composant |
|---|---|
| Message lié à une section de la page, affiché dans le contenu | `Alerts` |
| Retour sur une action ou un événement système, en superposition | `NotificationBar` |
| Information qui exige une réponse ou une confirmation avant de continuer | `DialogBox` |
| Aide courte et non indispensable sur un élément précis | `Tooltip message` + `Tooltip module` |
| Compteur de notifications sur une icône ou un bouton | `NotificationBadge` (ou `IconBtnNotification`) |
| Statut, catégorie ou quantité courte | `Chip` |

### Déclencher une action
| Besoin | Composant |
|---|---|
| Action qui modifie un état, soumet ou fait avancer | `Button` |
| Navigation vers une autre page, dans un texte | `Inline link` |
| Action représentée par une seule icône | `IconBtn` (prévoir un nom accessible) |
| Télécharger un fichier | `DownloadBtn` |
| Copier une valeur | `CopyBtn` |
| Revenir à la page précédente | `BackBtn` |
| Remonter en haut de page | `BackToTopBtn` |
| Changer la langue de l'interface | `LangBtn` |
| Connexion via FranceConnect | `Bouton FranceConnect` |

### Faire un choix dans un formulaire
| Besoin | Composant |
|---|---|
| Une ou plusieurs options parmi 7 maximum | `syCheckboxGroup` |
| Une seule option parmi plusieurs, réponse Oui / Non | `syRadioGroup` |
| Activer / désactiver un réglage à effet immédiat | `Switches` |
| Peu d'options à comparer d'un coup d'œil, sous forme de boutons | `Choix multiple items texte` / `Choix multiple items texte + icônes` (SelectBtnField) |
| Liste longue ou peu prioritaire | `Select` ou `syAutocomplete` |
| Texte court / long | `Text field` / `Textarea` |
| Numéro de sécurité sociale | `NIR Field` |
| Téléphone | `Phone Field` |
| Date ou période | `Date field` (+ `Datepicker`), `MonthPicker Field` |
| Code temporaire reçu par SMS ou email | `OTP Input` |
| Valeur sur une plage | `Slider` |
| Protection anti-robot d'un formulaire public | `Captcha` |
| Ajout de pièces justificatives | `UploadWorkflow`, `FileUpload`, `FileList`, `FilePreview` |
| Évaluation de satisfaction | `Rating picker` |

### Naviguer
| Besoin | Composant |
|---|---|
| En-tête de l'application | `Headerbar` |
| Titre de page, sous-titre et retour sous l'en-tête | `Subheader` |
| Pied de page | `Footer` |
| Position dans l'arborescence | `Breadcrumb` |
| Sections de même niveau sur une même page | `SyTabs` + `Tab` |
| Sommaire d'ancres dans une page longue | `Contextual menu` |
| Parcours en étapes ordonnées | `Stepper-Header` |
| Résultats répartis sur plusieurs pages | `Pagination` |
| Accès clavier direct au contenu principal | `SkipLink` |

### Présenter du contenu
| Besoin | Composant |
|---|---|
| Bloc qui regroupe un ensemble de contenus liés | `VCard` |
| Paires libellé / valeur (infos d'un assuré, d'un praticien) | `DataList`, `DataListItem`, `DataListGroup` |
| Données tabulaires | `syTable` (+ `TableToolbar`, `syTable - Head`, `syTable - Cell`, `SyTable - Pagination`) |
| Contenu complémentaire consultable à la demande | `Accordion` / `Accordion List` |
| Série de contenus consultés un à un | `Carrousel` |
| Liste d'éléments (contenu, navigation, sélection, actions) | `List-element`, `Dropdown list` |
| Filtres simples et peu nombreux (< 3) | `FilterInline` |
| Nombreux filtres à croiser | `FilterSideBar` + `FilterSideBarBtn` |

### Signaler un chargement
| Besoin | Composant |
|---|---|
| Texte en cours de chargement | `TextLoading` (une instance par ligne) |
| Chargement indéterminé | `progress cicular indeterminate`, `Progress bar loading inderterminate` |
| Progression mesurable | `progress cicular determinate`, `Progress bar loading derterminate` |

## 3. Fiches composants

Doc : ✅ documenté · 🔦 en cours · 🔴 à faire · 🚨 à reprendre. Pour un composant 🔴 ou 🚨, appliquer les règles avec prudence et signaler les doutes.

### Alerts — Alert ✅
Propriétés : `Statut` = Error | Info | Success | Warning · `Style` = Tonal | Outlined · `Device` = Desktop | Mobile · `Show icon`, `Show Title`, `Show Link`, `Dismissible` (booléens) · `Message`, `↳ Title` (texte).
- Choisir `Statut` selon la situation : Info = renseignement neutre ; Success = action terminée ; Warning = risque ou vigilance ; Error = échec ou problème à corriger. Jamais pour la couleur.
- Placer l'alerte dans la section concernée, avant le formulaire ou l'action visée, pas en haut de page.
- Message : la situation, ce qu'elle implique, et la marche à suivre si besoin.
- Lien uniquement s'il est explicite et directement lié ; une seule action.

### NotificationBar ✅
Propriétés : `Notification` = Error | Info | Success | Warning · `Device` = Mobile | Desktop · `Message` (texte) · `Show slot` (booléen) · `Slot`.
- Message concret et compréhensible ; la nature du message doit être claire dans le texte, pas seulement par la couleur ou l'icône.
- Reste affichée jusqu'à fermeture par l'utilisateur. Plusieurs barres : empilées, la plus récente au-dessus.
- Largeur selon le contenu : min 400 px desktop (288 px mobile), max 800 px desktop.
- Slot : généralement un bouton d'action.

### DialogBox ✅
Propriétés : `Type` = Default | Delete · `Show divider` (booléen) · `Slot de contenu`.
- Pour une information ou une confirmation qui demande une réponse. Pas pour un contenu secondaire, consultatif ou long.
- `Type=Delete` pour une confirmation de suppression.
- Contenu limité au nécessaire ; hauteur max 60 % de la page, scroll interne au-delà.
- Centrée, sur un overlay (`scrim`). Fermeture toujours possible, sauf étape bloquante justifiée.

### Tooltip message / Tooltip module ✅
Propriétés : `Tooltip message` → `Content` (texte) · `Tooltip module` → `State` = Default | Hover.
- Aide courte et non indispensable sur un élément précis. Jamais d'information essentielle, d'erreur, de consigne bloquante ni d'action.

### Button — Buttons & Links ✅
Propriétés : `Hierarchy` = Primary | Secondary | Tertiary · `State` = Default | Hover | Pressed | Disabled | Loading · `Intent` = Neutral | Destructive · `Size` = Large | Regular | Small · `Negative` = False | True · `Button label` (texte) · `Show left icon`, `Show right icon` (booléens) · `↳ Select leticon`, `↳ Select right icon` (échange d'icône).
- Un seul `Hierarchy=Primary` par écran ou zone de décision. Au-delà de 3 actions : menu d'actions.
- Libellé court commençant par un verbe d'action (« Valider la demande »).
- Icône à droite seulement pour une progression (« Continuer ») ; icône à gauche pour illustrer.
- `State=Disabled` seulement si l'action est réellement indisponible ; un formulaire incomplet garde son bouton actif.
- `Intent=Destructive` pour une action destructive, accompagnée d'une `DialogBox` de confirmation si elle est définitive.
- `Negative=True` sur fond foncé. `Size=Large` (44 px) recommandé pour l'accessibilité AAA.
- Groupe horizontal : 16 px entre boutons, primaire à droite. Groupe vertical : 8 px, primaire en premier. Mobile : primaire au-dessus.
- Barre d'action de parcours : actions principales centrées, sortie à gauche en `Tertiary`.

### Inline link ✅
Propriétés : `State` = Default | Hover | Disabled · `Link label` (texte) · `Show left icon`, `Show right icon` · `↳ Select left icon`, `↳ Select right icon`.
- Pour une navigation, notamment dans un texte. Libellé explicite, jamais « Cliquez ici » ou « En savoir plus ».

### IconBtn / IconBtnNotification ✅
Propriétés `IconBtn` : `Select icon` · `State` = Default | Hover | Pressed | Disabled · `Size` = Default | Small · `Negative` = False | True · `Intent` = Default | Destructive.
Propriétés `IconBtnNotification` : `Select icon` · `NotificationBadge` (booléen) · `State` = Default | Hover | Pressed | Disabled · `Size` = Default | Small.
- Icône compréhensible ; nom accessible obligatoire (à préciser en annotation).

### DownloadBtn ✅
Propriétés : `Model` = Button | File | Slot · `Loading` = False | True.
- `Model=Button` pour un téléchargement ponctuel ; `Model=File` (nom + extension) pour une liste de fichiers ; `Model=Slot` pour un contenu libre.
- Libellé avec format et poids : « Télécharger l'attestation (.pdf, 40 Mo) ».
- Résultat du téléchargement annoncé par une `NotificationBar`.

### Autres boutons ✅
- `LangBtn` : `Unwraped` = False | True. Nom complet de la langue (« Français »), jamais « FR » ni icône seule. Dans le header ou la navigation.
- `CopyBtn` : `Triggered` = False | True.
- `BackBtn` : `Show back icon`, `On dark`, `Minimized paddding` = True | False.
- `BackToTopBtn` : `Device` = Desktop | Mobile.
- `SyBtnMenu` : `State` = Enabled | Pressed | Hover.
- `Bouton FranceConnect` : `Thème` = Clair | Sombre · `Plus` = False | True · `État` = Défaut | Survol | Cliqué | Focus. Le lien et la description sont inséparables du bouton.

### Text field / Select / Textarea / syAutocomplete — Input Fields 🔦
Propriétés communes : `State` = Enabled | Disabled | Error | Active | Readonly (ReadOnly pour Select et Textarea) | Success | Warning · `Filled` = False | True · `Hover` = False | True.
- `Filled=True` quand une valeur est saisie. `State=Error` avec un message d'erreur explicite sous le champ.

### Champs spécialisés — Input Fields 🔦
- `NIR Field` : `Clé` (booléen) · `State NIR` = Default | Error Empty | Error | Succès | Active · `State Clé` = Default | Error Empty | Error | Succès · `Device` = Desktop | Mobile. Messages via `Helper texts_NIR` (`Helper Text`, `Error Text`, `Succès text`).
- `Phone Field` : `State` = Error | Filled | Default | Success · `Indicateur` = No | Yes · `Device` = Default | Desktop | Mobile.
- `Date field` : `Type` = Date de début | Période | Date de fin. Calendrier : `Datepicker` (`State` = Default | Année | Mois).
- `MonthPicker Field` : `Type` = Date de début.
- `OTP Input` : `State` = Default | Filled. Uniquement pour un code temporaire ; autant de cases que de caractères du code.
- `Slider` : `Type` = Simple | Doble.
- `SearchListField` : `State` = Default | Searching | Active.

### syCheckboxGroup / syCheckbox — Checkboxes & RadioBtn ✅
Propriétés `syCheckboxGroup` : `State` = Default | Error | Warning | Success | Disabled · `has hint` (booléen).
Propriétés `syCheckbox` : `IsChecked` = No | Yes | Undefined · `State` = Default | Error | Success | Warning | Disabled · `hasSystemMessage` (booléen).
- 7 options maximum, sinon `Select`. Libellés formulés positivement.
- Un message de validation (erreur, avertissement, succès) remplace le texte d'aide.

### syRadioGroup / syRadiobtn — Checkboxes & RadioBtn ✅
Propriétés `syRadioGroup` : `State` = Default | Error | Warning | Success | Disabled · `has hint` (booléen).
Propriétés `syRadiobtn` : `IsSelected` = No | Yes · `State` = Default | Error | Success | Warning | Disabled · `hasSystemMessage` (booléen).
- Pour un choix exclusif, dont les réponses Oui / Non.

### Switches ✅
Propriétés : `Active` = No | Yes.
- Réglage à effet immédiat, sans validation. Toujours avec un libellé visible. Pas pour une réponse Oui / Non dans un formulaire (utiliser `syRadioGroup`).

### SelectBtnField 🔦
Composants : `Choix multiple items texte` (`State` = Enabled | Selected | Error · `Interaction` = Default | Hover) ; `Choix multiple items texte + icônes` (`State` = Default | Hover | Pressed · `Selected` = No | Yes).
- Quand les options sont peu nombreuses et doivent être lues avant de choisir. Liste longue : `Select`.

### Captcha ✅
Propriétés : `Mode` = Image | Audio · `Status` = Loading | Default | Typing | Saisi | Erreur saisie | Champs requis | Success.
- Seulement sur un formulaire exposé à des utilisateurs non authentifiés, juste avant l'action sensible. Toujours proposer le mode alternatif.

### Upload ✅
- `UploadWorkflow` : `Device` = Desktop | Mobile. Pour plusieurs pièces attendues, identifiées à l'avance.
- `FileList` : `State` = Enabled | Loading | Success | Error · `Device` = Desktop | Mobile · `Show additional information`, `Show "See Btn"` (booléens) · `↳ Additional information` (texte).
- `FileUpload` : `State` = Default | Hover. `FilePreview` : `State` = Default | Erreur de prévisualisation | Filled | ReadOnly.
- Libellés précis par pièce (« Carte d'identité », « RIB ») ; pièces facultatives signalées ; formats et taille maximale indiqués.

### Rating picker ✅
Propriétés : `Alignment` = Centered | Left-aligned · `Question ?` (texte) · `Show success message`, `Btn is active`, `Show slot` (booléens) · `Complément` (slot, sur une des versions).
- Une question précise, une seule évaluation. Question complémentaire seulement si elle sera exploitée.

### Headerbar — Header ✅
Propriétés : `Model` = Ameli | CNAM with menu | CNAM with burger menu · `Device` = Desktop | Mobile.
- `Model=Ameli` : portails publics assurés (avec `header-toolbar`). `Model=CNAM with menu` : applications internes CNAM sur desktop. `Model=CNAM with burger menu` : desktop simplifié et mobile.
- Ne pas utiliser un modèle CNAM interne sur un portail assuré, ni l'inverse. Navigation horizontale jamais sur mobile.
- Slot droit selon l'état de l'utilisateur (connexion ou profil), jamais les deux.
- Sous-composants utilisables : `header-toolbar` (`Public` = Assuré | Professionnel | Entreprise · `Device`), `burger-menu`, `UserMenuBtn` (`State` = Default | Hover | Active · `Device` · `Show Avatar`, `Show Additional information`), `UserMenuBtnList`.

### Subheader ✅
Propriétés : `Title`, `Subtitle` (texte) · `Show Back button` (booléen) · `Device` = Desktop | Mobile · `Slot`, `Slot 2`.
- Sous l'en-tête : titre de la page et contexte. Jamais le cœur de la page (formulaire, tableau).
- Sous-titre pour une information utile (numéro de dossier, statut). Slots réservés à des actions secondaires (export, filtre).

### Footer — FooterBar ✅
Propriétés : `Minimized footer` = Yes | No · `Color Theme` = Default | White · `Device` = Mobile | Desktop · `Show central slot`, `Show upper right slot`, `Show back to top button`, `Show secondary brand`, `Show bottom slot` (booléens).
- Version complète sur les pages de contenu ; `Minimized footer=Yes` dans un tunnel ou un formulaire.
- Conserver les liens attendus : plan du site, CGU, cookies, mentions légales, accessibilité. Même largeur utile que le header.

### Navigation / Links ✅
- `Breadcrumb` : `Level -3`, `Level -2`, `Level -1` (booléens) · `Device` = Desktop | Mobile.
- `Desktop main navigation` : `Modèle` = Desktop | Desktop amelipro · `Show Back button`.
- `SkipLink` : booléens `Link #1` à `Link #4`. Premier élément interactif de la page ; libellé type « Aller au contenu principal ».
- `ExternalLinks_Menu` : `State` = Close | Open.

### SyTabs / Tab ✅
Propriétés `SyTabs` : `Model` = Horizontal | Select · `On dark` = False | True · `Show prepend slot`, `Show append slot`.
Propriétés `Tab` : `Is selected` = Yes | No · `State` = Enabled | Hover | Disabled · `Alignement` = Horizontal | Vertical · `On dark` = No | Yes · `Show Icon`, `Show Label` · `Stacked elements` = False | True.
- Un seul `Is selected=Yes` par groupe. Libellé court toujours visible ; l'icône complète, ne remplace pas.

### Contextual menu ✅
Propriétés : booléens `Item #1` à `Item #8`.
- Page longue avec plusieurs sections. Éléments dans l'ordre réel des sections ; un seul actif.

### Stepper-Header ✅
Propriétés : `Steps` = 2 à 10.
- Parcours en étapes ordonnées, pas une navigation entre sections indépendantes. Au-delà de 7 étapes, vérifier que le découpage reste compréhensible.
- Statuts d'étape : Enabled, Active, Editable, Complete, Disabled, Error. Libellés courts et précis.

### Pagination ✅
Propriétés : `Model` = Default | Custom buttons · `hasManypages` = False | True · `Show Pages` (booléen).
- Peu de pages : toutes affichées (`hasManypages=False`). Beaucoup de pages : ellipses, avec page active et extrémités visibles.
- Pas pour des contenus courts ni des parcours étape par étape.

### VCard ✅
Propriétés : `Type` = Elevated | Flat | Outlined | Tonal | Text | Plain | Chargement | Desactivée | Avec image | Numbered · `Show CardTitle`, `Show CardTitle Slot`, `Show divider`, `Show Actions`, `Elevated` (booléens) · `Slot`, `Slot 2`, `Slot 3`.
- Regroupe des contenus liés (formulaire, synthèse, tableau, graphique). Titre clair si le bloc doit être repéré rapidement.
- Actions en bas de card uniquement si elles concernent son contenu.
- Pas d'élévation décorative : n'utiliser `Elevated` que pour une superposition réelle.

### DataList / DataListItem / DataListGroup 🔴
Propriétés `DataList` : `Show Data list title` (booléen) · `Negative` = False | True.
Propriétés `DataListItem` : `Alignment` = Column | Inline · `Loading` = False | True · `Ondark` = False | True · `Editable`, `Icon` (booléens) · `↳ Select icon`.
- Paires libellé / valeur ; regrouper par thème avec un titre de liste. `Alignment=Inline` pour des valeurs courtes, `Column` pour des valeurs longues.
- `Editable` seulement sur les données réellement modifiables.

### syTable — Table ✅
Propriétés `syTable` : `Show TableToolbar`, `Show SyTable - Pagination` (booléens) · `syTable - Content` (slot).
Propriétés `TableToolbar` : `Device` = Desktop | Mobile · `Show filter slot`, `Show search bar`, `Show secondary action`, `Show add button` (booléens).
Propriétés `syTable - Head` : `State` = Default | Hover · `Sort` = Default | A-Z | Z-A.
Propriétés `syTable - Cell` : `Size` = small | large. Contenu de cellule : `Cell_Options` · `Type` = Actions | Button | Checkbox | Chips Multiple | Expand_less | Expand_more | Number | IconBtn | Icone+Texte | Select | Skeleton | Slot | Text field | Textarea | Texte | Title + Subtitle | Search | Period | Notification | Link | Text + tooltip.
- `TableToolbar` toujours en premier élément du tableau. Seulement des actions sur les données du tableau ; action la plus visible = action métier principale.
- Libellé de recherche contextualisé (« Rechercher un dossier »).

### Accordion / Accordion List ✅
Propriétés `Accordion` : `State` = Wrapped | Unwrapped · `[Accordion content]` (slot).
Propriétés `Accordion List` : `Compact` = Compact | Standad.
Propriétés `Expansion Panels` : `Expanded` = True | False · `State` = Default | Hover · `Show slot`, `Show Content-slot`, `Show divider`.
- Contenu complémentaire, court ou modéré. Jamais d'information essentielle au parcours.
- Libellé précis, pas « Voir plus » ou « Détails ». Ouvert par défaut seulement si le contenu est attendu ; pas plusieurs ouverts par défaut.

### Carrousel — Carousel 🔴
Propriétés : `Show Indicator`, `Show Arrows` (booléens, affichés par défaut).
- Contenus consultés un à un. Aucune information importante uniquement dans le carrousel. Pas de défilement automatique. Hauteur stable entre les contenus.

### List-element — List 🔴
Propriétés : `Element` = List-element | "All" slot · `Selected` = True | False · `Hover` = No | Yes · `Expandable`, `Selectable`, `Show icon` (booléens).
- Listes de contenu, de navigation, de sélection ou d'actions.

### Chip — Chips 🚨
Propriétés : `Colors` = Orange | Yellow | Green | Turquoise | Blue | Cyan | Frosted blue | Parma | Mauve | Pink | Brick | Grey | White · `Contrast` = Positive | Negative.
- Respecter le sens des couleurs : rouge seulement pour une erreur, vert seulement pour un succès. Libellé toujours explicite (jamais l'information portée par la couleur seule).
- Fiche à reprendre : signaler tout doute.

### NotificationBadge ✅
Aucune propriété ; la valeur se modifie par override du texte.
- Sur un élément interactif uniquement (icône, bouton). Au-delà de 99 : « 99+ ».

### Filtres
- `FilterInline` : peu de filtres (moins de 3), visibles dans la page.
- `FilterSideBar` + `FilterSideBarBtn` (`State` = Enabled | Hover | Pressed · `Active` = True | False) : nombreux filtres à croiser, panneau à droite sur overlay.
- `Filters_Options` : `Type` = Search list | Date | Period | Select | Input.

### Loaders ✅
- `TextLoading` : `Time` = 1 | 2. Uniquement pour du texte ; une instance par ligne.
- `progress cicular indeterminate` : `Step` = #1 | #2 | #3 · `On dark` = False | True.
- `Progress bar loading inderterminate` : `Step` = 1 | 2 | 3. `Progress bar loading derterminate` : `Step` = 0 à 5.

### Structure
- `ScrollBar` : uniquement pour la représentation dans Figma.
- `modular-slot` : déprécié, remplacé progressivement par les slots natifs de Figma. Ne pas l'utiliser dans une nouvelle maquette.

## 4. Fondations à respecter autour des composants

- Espacements : multiples de 4, variables `Gap/*` et `Padding/*`. Espacement faible entre éléments liés, fort autour d'un élément mis en avant.
- Typographie : styles Synapse en Arial uniquement.
- Arrondis : `rounded` (4 px) pour les éléments interactifs, `rounded-lg` (8 px) pour les blocs, `rounded-pill` pour les éléments de donnée.
- Couleurs : variables sémantiques, contenu toujours en `on-` du fond.
- Grilles : desktop 12 colonnes (gouttière 24 px), tablette 6 colonnes ; formats de travail 960 px (tablette) et 360 px (mobile).
