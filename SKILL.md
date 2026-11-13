---
name: synapse-skill
description: Conçoit des maquettes Figma et crée ou modifie des interfaces Vue.js avec Synapse. À utiliser pour choisir des composants Synapse, respecter ses règles de conception ou vérifier ses API avec le MCP Storybook.
compatibility: Fonctionne avec Claude Code et GitHub Copilot dans VS Code via le format Agent Skills. L’accès réseau et le serveur MCP Storybook Synapse sont nécessaires pour consulter la documentation à jour.
metadata:
  author: assurance-maladie-digital
  version: "1.0.0"
---

# Concevoir et développer avec Synapse

Ce skill couvre deux usages distincts : la conception de maquettes dans Figma et le développement d’interfaces Vue. Pour le code, utilise en priorité les composants documentés de `@cnamts/synapse` et vérifie leurs API dans le MCP Storybook puis dans la version installée. Pour Figma, suis les références de conception dédiées ci-dessous. Ne transpose pas directement les noms de composants ou propriétés Figma dans le code.

## Développer une interface Vue

1. **Comprendre le projet avant de coder.** Repère les versions de Vue, de `@cnamts/synapse` et, si nécessaire, de Vuetify dans les manifestes et fichiers de verrouillage. Observe aussi l’organisation du code, les conventions TypeScript, les styles, le routage et les tests. Ne modifie pas les dépendances sans nécessité.
2. **Partir du besoin UI.** Identifie les éléments nécessaires (structure, navigation, formulaire, données, filtres ou feedback) et leurs contraintes avant de chercher des composants. Recherche dans le MCP Storybook Synapse les candidats correspondant à ces besoins.
3. **Consulter le MCP Storybook Synapse.** Avant de choisir un composant ou d’écrire son usage, lis la documentation et les exemples pertinents, notamment les props, slots, événements, variantes et contraintes d’accessibilité. Les noms des outils peuvent varier selon le client : découvre ceux qui sont exposés au lieu d’en supposer un.
4. **Choisir une solution compatible.** Privilégie un composant Synapse dont la documentation couvre clairement le besoin. Si aucun ne convient, considère Vuetify seulement si son usage est compatible avec les dépendances et conventions du projet. Vérifie sa documentation avec Context7 si disponible, puis confirme les exports et types dans la version installée avant de l’utiliser. Le fait que Synapse s’appuie sur Vuetify ne garantit pas qu’une API Vuetify soit directement disponible dans le projet.
5. **Implémenter selon les conventions existantes.** Respecte la composition des composants, les règles de style et les conventions d’import déjà utilisées. N’ajoute pas de dépendance pour utiliser Vuetify sans nécessité et sans validation explicite.
6. **Valider le résultat.** Exécute les tests et vérifications ciblés disponibles (tests, lint, type-check, build). Corrige les régressions introduites et rapporte clairement les vérifications impossibles à exécuter.

## Règles pour le code

- Ne devine jamais le nom d’un composant, une prop, un slot, un événement, une valeur d’enum ou un chemin d’import. Vérifie-le dans le MCP, puis dans la version installée.
- Réutilise les exemples du Storybook comme référence, sans recopier aveuglément leur contexte ou leur code de démonstration.
- Si plusieurs composants semblent adaptés, compare leurs cas d’usage documentés et choisis le plus simple qui satisfait le besoin.
- N’utilise Vuetify qu’en solution de repli, après avoir établi qu’aucun composant Synapse documenté ne répond au besoin. Vérifie la disponibilité et la version de Vuetify dans le projet ainsi que l’API utilisée ; si elles ne peuvent pas être confirmées, demande un arbitrage au lieu de présenter le choix comme certain.
- Ne remplace pas un composant Synapse approprié par du HTML ou du CSS maison. Ajoute du style spécifique uniquement lorsque le besoin le justifie et que les conventions du projet le permettent.
- Respecte les propriétés et comportements d’accessibilité documentés : libellés, descriptions, erreurs, navigation clavier, focus et sémantique.
- Préserve les comportements existants de l’interface et limite les modifications au périmètre demandé.
- Évite les casts de types non justifiés, les contournements du système de types et les abstractions sans besoin démontré.

## Concevoir une maquette Figma

Consulte les documents de [référence Figma](references/design-guidelines/README.md) uniquement pour une tâche de conception ou de modification d’une maquette Figma.

- N’effectue des modifications dans Figma que si des outils Figma sont disponibles dans la session ; sinon, fournis des consignes de maquette sans prétendre avoir modifié le fichier.
- Suis l’ordre de lecture indiqué dans le guide : commence par les fondations et le thème, puis consulte les règles du composant concerné. N’explore les exemples et anti-patterns que pour éclairer la composition demandée.
- Utilise les composants principaux de la bibliothèque et leurs propriétés Figma documentées. Ne crée pas de substitut maison, ne détache pas une instance et ne modifie pas les composants principaux.
- Les noms de variantes et propriétés, y compris leurs éventuelles fautes de frappe, sont spécifiques à Figma : ne les corrige pas dans une maquette et ne les utilise jamais comme preuve d’une API Vue.
- Les références indiquent Synapse v1.2.1 et signalent certains composants en cours, incomplets ou à reprendre. En cas d’information absente, d’incertitude ou de thème non précisé, demande un arbitrage au lieu d’inventer.
- Les principes de conception (accessibilité, contenu, responsive, feedback et tokens) peuvent guider le code, mais vérifie toujours leur traduction dans le Storybook MCP et la version installée.

## Si le MCP n’est pas disponible

Vérifie si le serveur `synapse-storybook` est configuré et démarré. S’il manque ou si ses outils échouent, indique-le explicitement et donne les instructions de configuration du [README](README.md). Ne prétends pas avoir consulté la documentation.

Tu peux continuer à partir des API vérifiables dans la version locale installée (exports, types, exemples du dépôt), en distinguant clairement ces informations de la documentation MCP. Si l’API ne peut pas être vérifiée, demande les précisions nécessaires ou suspends cette partie de l’implémentation au lieu d’inventer une solution.

## Informations MCP Synapse

- Serveur distant : `https://66ab962f47d1fd65c7852d10-phmncxkker.chromatic.com/mcp`
- Endpoint local du Storybook, si le dépôt Synapse est lancé avec `pnpm storybook` : `http://localhost:6006/mcp`
- Le MCP expose la documentation et les exemples du Storybook ; il n’installe pas la dépendance dans le projet.

Configuration propre à VS Code et Claude Code : voir [README.md](README.md). Le guide de référence est le [guide Synapse sur le MCP](https://deploy-preview-2755--synapse-dev.netlify.app/?path=/docs/guide-du-dev-assistants-ia-utiliser-synapse-avec-le-mcp--docs), introduit dans le [PR 2755](https://github.com/assurance-maladie-digital/design-system-v3/pull/2755).
