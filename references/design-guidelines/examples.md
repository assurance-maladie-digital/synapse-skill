# Synapse — Exemples de référence (agent IA Figma)

> Fichier de contexte pour l'agent IA qui travaille dans le fichier Figma Synapse.
> Compositions de référence construites avec les composants Synapse. Les noms de composants, propriétés et valeurs sont exacts : les reprendre à l'identique.
> Règles : `component-guidelines.md`. Erreurs à éviter : `anti-patterns.md`.

## 1. Paramétrer une instance

Format utilisé dans ce fichier : `Composant` → `Propriété=Valeur`, `Propriété=Valeur` · texte « … ».

**Bouton principal d'un formulaire**
```
Button → Hierarchy=Primary, State=Default, Intent=Neutral, Size=Regular, Negative=False,
         Show left icon=false, Show right icon=false
         Button label « Valider la demande »
```

**Bouton de progression dans un parcours**
```
Button → Hierarchy=Primary, Size=Regular, Show right icon=true
         Button label « Continuer »
```

**Suppression définitive**
```
Button → Hierarchy=Primary, Intent=Destructive · Button label « Supprimer le dossier »
puis DialogBox → Type=Delete, Show divider=false
         contenu « La suppression de ce dossier sera définitive. Confirmez-vous ce choix ? »
```

**Alerte dans une section de formulaire**
```
Alerts → Statut=Warning, Style=Tonal, Device=Desktop, Show icon=true, Show Title=false,
         Show Link=false, Dismissible=false
         Message « Votre dossier est incomplet. Vous pouvez poursuivre, mais il ne pourra pas être traité avant l'ajout du justificatif. »
```

**Confirmation après une action**
```
NotificationBar → Notification=Success, Device=Desktop, Show slot=false
         Message « Votre attestation a été téléchargée. »
```

**Téléchargement d'un document**
```
DownloadBtn → Model=Button, Loading=False · libellé « Télécharger l'attestation (.pdf, 40 Mo) »
```

**Champ en erreur**
```
Text field → State=Error, Filled=True, Hover=False
         message d'erreur « Le numéro saisi doit comporter 10 chiffres. »
```

## 2. Compositions d'écrans

### Formulaire simple (desktop, thème CNAM)
```
Frame desktop, conteneur Narrow (contenu max 960 px), grille 12 colonnes
├─ Headerbar → Model=CNAM with menu, Device=Desktop
├─ Subheader → Title « Déclarer un changement de situation », Show Back button=true, Device=Desktop
├─ Stepper-Header → Steps=3
├─ VCard → Type=Outlined, Show CardTitle=true, Show Actions=false
│   ├─ Alerts → Statut=Info (information sur la section, placée avant les champs)
│   ├─ NIR Field → Clé=true, State NIR=Default, State Clé=Default, Device=Desktop
│   ├─ Text field → State=Enabled, Filled=False
│   └─ syRadioGroup → State=Default, has hint=false
├─ Barre d'action : Button Tertiary « Abandonner » à gauche ;
│   Button Secondary « Précédent » + Button Primary « Suivant » centrés, 16 px entre eux
└─ Footer → Minimized footer=Yes, Device=Desktop
Espacements : Gap/4 (16 px) entre champs liés, Gap/8 (32 px) entre blocs
```

### Même formulaire en mobile
```
Frame 360 px
├─ Headerbar → Model=CNAM with burger menu, Device=Mobile
├─ Subheader → Device=Mobile
├─ Champs avec Device=Mobile quand la propriété existe
├─ Boutons empilés : Primary au-dessus, Secondary en dessous, 8 px entre eux
└─ Footer → Minimized footer=Yes, Device=Mobile
```

### Page de liste avec tableau
```
Frame desktop, conteneur Wide (contenu max 1600 px)
├─ Headerbar → Model=CNAM with menu, Device=Desktop
├─ Subheader → Title « Mes dossiers »
├─ syTable → Show TableToolbar=true, Show SyTable - Pagination=true
│   ├─ TableToolbar → Device=Desktop, Show search bar=true, Show add button=true,
│   │                 Show filter slot=true, Show secondary action=false
│   │                 recherche « Rechercher un dossier », bouton d'ajout « Ajouter un dossier »
│   ├─ syTable - Head → Sort=Default
│   └─ Cell_Options → Type=Texte / Chips Multiple / Actions selon la colonne
└─ Footer → Minimized footer=No
```
Plus de 3 filtres à croiser : ajouter `FilterSideBarBtn` dans la toolbar et `FilterSideBar` à droite, sur un overlay `scrim`.

### Fiche d'informations d'un assuré
```
VCard → Type=Outlined, Show CardTitle=true · titre « Informations personnelles »
└─ DataList → Show Data list title=true, Negative=False
    ├─ DataListItem → Alignment=Inline, Editable=false (nom, prénom)
    └─ DataListItem → Alignment=Column, Editable=true (adresse, modifiable)
```

### Dépôt de justificatifs
```
UploadWorkflow → Device=Desktop
├─ FileList « Carte d'identité » → State=Enabled
├─ FileList « RIB » → State=Success
├─ FileList « Facture de soin (facultatif) » → State=Enabled, Show additional information=true
└─ FileUpload → State=Default (formats acceptés et taille maximale indiqués)
```

### Page longue avec sommaire
```
Contextual menu → Item #1 à Item #5 = true, éléments dans l'ordre réel des sections
Sections titrées en H2, contenus complémentaires dans Accordion List → Compact=Standad
```

## 3. Groupes de boutons

| Cas | Composition |
|---|---|
| Horizontal | Secondary puis Primary, Primary à droite, 16 px (`Gap/4`) entre eux |
| Vertical | Primary en premier, puis Secondary, largeur fixe commune, 8 px (`Gap/2`) |
| Mobile | Primary au-dessus, Secondary en dessous |
| Barre d'action de parcours | Tertiary « Abandonner » à gauche ; actions principales centrées |
| Plus de 3 actions | Une action principale + un menu d'actions (`SyBtnMenu`) |

## 4. Libellés

| ✅ Correct | ❌ Incorrect |
|---|---|
| « Valider la demande » | « Cliquez ici pour transmettre votre demande à l'Assurance Maladie » |
| « Envoyer » | « Plus », « En savoir plus » |
| « Rechercher un dossier » | « Rechercher » |
| « Horaires d'ouverture » (accordéon) | « Voir plus », « Détails » |
| « Français » (LangBtn) | « FR » |
| « Aller au contenu principal » (SkipLink) | « Skip » |

## 5. Variables autour des composants

| Besoin | ✅ Variable | ❌ À éviter |
|---|---|---|
| Fond de page | `background` | `#FFFFFF` |
| Fond d'un bloc | `surface` | Primitive `Colors/White/…` |
| Texte sur ce bloc | `on-surface` | Noir choisi à l'œil |
| Fond d'action principale | `primary` + texte `on-primary` | `Colors/Blue/base`, `#0C419A` |
| Message d'attention | `warning` / `on-warning` | Orange quelconque |
| Overlay de modale | `scrim` | Noir à 50 % ajouté à la main |
| Espacement entre champs | `Gap/4` (16 px) | 15 px |
| Marge interne d'un bloc | `Padding/6` (24 px) | 25 px |
| Arrondi d'un bloc | `Radius/rounded-lg` (8 px) | 10 px |
| Arrondi d'un tag | `Radius/rounded-pill` | Arrondi au hasard |

## 6. Interpréter une demande

| Demande | Bonne réponse de l'agent |
|---|---|
| « Ajoute un message d'erreur sur le formulaire » | `Alerts → Statut=Error` dans la section concernée, message qui explique quoi corriger |
| « Préviens que l'enregistrement a réussi » | `NotificationBar → Notification=Success` |
| « Demande confirmation avant suppression » | `DialogBox → Type=Delete` déclenchée par un `Button Intent=Destructive` |
| « Ajoute une aide sur ce champ » | `Tooltip module` + `Tooltip message`, texte court et non indispensable |
| « Fais la version mobile » | Mêmes composants avec `Device=Mobile`, frame 360 px, boutons empilés |
| « Mets-le en thème amelipro » | Appliquer le mode de variables amelipro à la frame, sans modifier les instances |
| « Ajoute un bouton vert » | Demander l'intention : il n'existe pas de bouton vert ; proposer la hiérarchie adaptée |
| « Il me faut un composant de note avec des curseurs » | Signaler qu'il n'existe pas dans Synapse ; proposer `Rating picker` ou `Slider` si l'un convient |
