# Synapse — Anti-patterns (agent IA Figma)

> Fichier de contexte pour l'agent IA qui travaille dans le fichier Figma Synapse.
> Erreurs à ne **jamais** commettre, chacune avec la bonne pratique correspondante.
> Règles : `component-guidelines.md`. Exemples corrects : `examples.md`.

## 1. Comportement de l'agent

| ❌ Ne jamais | ✅ À la place |
|---|---|
| Redessiner un composant avec des frames, rectangles et textes | Créer une instance du composant Synapse |
| Détacher une instance pour obtenir une configuration | Régler les propriétés ; si la configuration n'existe pas, le signaler |
| Inventer une propriété, une valeur, une variante ou un composant | Utiliser uniquement ceux listés dans `component-guidelines.md` |
| Corriger l'orthographe d'un nom de propriété ou de valeur (`Standad`, `Unwraped`…) | Reprendre les noms exactement comme dans Figma |
| Utiliser seul un sous-composant (préfixé `.` ou `_`) | Utiliser le composant principal |
| Modifier un composant principal de la bibliothèque | Modifier uniquement les instances dans la maquette |
| Utiliser `modular-slot` (déprécié) ou `ScrollBar` dans une maquette produit | Slots natifs Figma ; scrollbars natives |
| Laisser du lorem ipsum ou des libellés génériques | Contenu réaliste et en français |
| Choisir un thème au hasard | Demander le thème (CNAM, Portail Agent, amelipro) |
| Deviner quand la demande est ambiguë | Poser une question courte |
| Combler un manque de la bibliothèque par une création maison | Signaler le besoin non couvert à l'utilisateur |

## 2. Variables et fondations

| ❌ Ne jamais | ✅ À la place |
|---|---|
| Utiliser une valeur brute (hex, rgba, px arbitraires) | Lier une variable `Semantic` |
| Utiliser une primitive (`Colors/Blue/base`, `Values/16`) | Utiliser la variable sémantique (`primary`, `Gap/4`) |
| Utiliser les collections `_OLD_Semantic`, `_OLD_Contextual tokens`, `_OLD_Component` | Utiliser `Semantic` |
| Choisir une couleur de texte indépendamment de son fond | Utiliser la variable `on-` du fond |
| Choisir une couleur « parce qu'elle rend bien » | Choisir selon le rôle (primary, surface, error…) |
| Utiliser une couleur de feedback hors de son sens | error = danger, success = succès, warning = attention, info = information |
| Utiliser une autre police qu'Arial ou une mise en forme manuelle | Styles typographiques Synapse |
| Utiliser un espacement qui n'est pas un multiple de 4 | Variables `Gap/*` et `Padding/*` |
| Ajouter des ombres décoratives | Élévation 02 uniquement, pour une superposition réelle |
| Arrondis au hasard | `rounded` (interactif), `rounded-lg` (blocs), `rounded-pill` (données) |
| Changer les couleurs d'une instance pour changer de thème | Appliquer le mode de variables du thème à la frame |

## 3. Choix et paramétrage des composants

| ❌ Ne jamais | ✅ À la place |
|---|---|
| Deux `Hierarchy=Primary` dans la même zone de décision | Un Primary + Secondary / Tertiary |
| Plus de 3 boutons alignés | Une action principale + menu d'actions |
| `State=Disabled` sur un bouton parce que le formulaire est incomplet | Bouton actif ; Disabled seulement si l'action est réellement indisponible |
| Icône à droite sans notion de progression | Icône à droite pour « Continuer », « Suivant » uniquement |
| Action destructive définitive sans confirmation | `Intent=Destructive` + `DialogBox Type=Delete` |
| `Button` pour une simple navigation | `Inline link` |
| `IconBtn` sans nom accessible prévu | Annoter le nom accessible |
| `Statut=Error` pour attirer l'attention | Statut qui traduit la situation |
| Alerte en haut de page pour une section située plus bas | Alerte dans la section concernée, avant l'action |
| Message réduit à un constat (« Dossier incomplet. ») | Conséquence + marche à suivre |
| `DialogBox` pour un contenu secondaire ou long | Contenu dans la page, `Accordion` ou page dédiée |
| `NotificationBar` pour un message lié à une section | `Alerts` dans la section |
| Information essentielle dans un `Tooltip`, un `Accordion` ou un `Carrousel` | Information visible dans la page |
| `Switches` pour une réponse Oui / Non de formulaire | `syRadioGroup` |
| Plus de 7 options dans `syCheckboxGroup` | `Select` |
| `OTP Input` pour un mot de passe ou une donnée longue | `Text field` |
| `Captcha` sur un formulaire d'utilisateur connecté | Pas de Captcha |
| « Télécharger » sans format ni poids | « Télécharger le document (.pdf, 40 Mo) » |
| Plusieurs `DownloadBtn Model=Button` identiques | `Model=File` (nom + extension) |
| `LangBtn` avec « FR » ou icône seule, ou dans un contenu scrollable | Nom complet de la langue, dans le header |
| `Headerbar Model=CNAM with menu` sur un portail assuré, ou `Model=Ameli` sur une application agent | Modèle adapté au contexte |
| Navigation horizontale du header sur mobile | `Model=CNAM with burger menu, Device=Mobile` |
| Connexion et profil connecté affichés en même temps | Slot droit selon l'état de l'utilisateur |
| Formulaire ou tableau dans un `Subheader` | Le cœur de la page sous le Subheader |
| Footer complet dans un tunnel ou un formulaire | `Minimized footer=Yes` |
| Actions sans lien avec les données dans `TableToolbar` | Actions sur les données du tableau uniquement |
| `TableToolbar` ailleurs qu'en tête du tableau | Toujours en premier élément |
| `Editable` sur une donnée non modifiable (`DataListItem`) | `Editable` uniquement si modifiable |
| Plusieurs `Tab` avec `Is selected=Yes` | Un seul onglet sélectionné par groupe |
| `Stepper-Header` pour naviguer entre sections indépendantes | `SyTabs` ou `Contextual menu` |
| Pagination avec ellipses pour peu de pages | `hasManypages=False`, toutes les pages visibles |
| Chip rouge hors erreur, chip vert hors succès | Couleur selon son sens, libellé explicite |
| `NotificationBadge` sur un élément non interactif | Sur une icône ou un bouton |
| `FilterSideBar` pour moins de 3 filtres | `FilterInline` |
| Une seule instance `TextLoading` surdimensionnée | Une instance par ligne de texte |
| `Device=Desktop` dans une frame mobile | `Device=Mobile` |

## 4. Libellés et contenus

| ❌ Ne jamais | ✅ À la place |
|---|---|
| « Cliquez ici », « En savoir plus », « Plus », « Voir plus », « Détails » | Libellé qui dit l'action ou le contenu |
| Libellé de bouton transformé en phrase | Verbe d'action, court |
| Libellé formulé négativement (« Je refuse de… ») | Formulation positive (« J'accepte de… ») |
| Icône seule à la place d'un libellé | Libellé visible ; l'icône complète |
| Information portée uniquement par la couleur | Texte explicite en plus de la couleur |
