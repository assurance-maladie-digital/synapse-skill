---
name: synapse-skill
description: Crée et modifie des interfaces Vue.js avec les composants @cnamts/synapse. À utiliser pour intégrer Synapse, choisir un composant, implémenter ses props, slots ou événements, ou adapter une interface Vue existante au Design System. Consulte le MCP Storybook Synapse avant de proposer une API.
compatibility: Fonctionne avec Claude Code et GitHub Copilot dans VS Code via le format Agent Skills. L’accès réseau et le serveur MCP Storybook Synapse sont nécessaires pour consulter la documentation à jour.
metadata:
  author: assurance-maladie-digital
  version: "1.0.0"
---

# Développer une interface Vue avec Synapse

Utilise les composants documentés de `@cnamts/synapse` pour construire ou faire évoluer des interfaces Vue. Respecte les conventions du projet et vérifie les API dans la documentation MCP et dans la version de Synapse réellement installée.

## Procédure

1. **Comprendre le projet avant de coder.** Repère la version de Vue et de `@cnamts/synapse` dans les manifestes et fichiers de verrouillage, ainsi que l’organisation des composants, les conventions TypeScript, les styles, le routage et les tests. Ne modifie pas les dépendances sans nécessité.
2. **Consulter le MCP Storybook Synapse.** Avant de choisir un composant ou d’écrire son usage, recherche sa documentation avec les outils MCP Synapse disponibles dans la session. Lis la documentation et les exemples pertinents, notamment les props, slots, événements, variantes et contraintes d’accessibilité. Les noms des outils peuvent varier selon le client : découvre ceux qui sont exposés au lieu d’en supposer un.
3. **Vérifier la compatibilité avec le projet.** Le Storybook distant peut documenter une version différente de celle installée. Confirme les exports et types disponibles dans le projet (package, déclarations de types ou source locale) avant d’utiliser une API.
4. **Implémenter selon les conventions existantes.** Privilégie le composant Synapse approprié plutôt qu’une réimplémentation locale. Respecte la composition des composants, les règles de style et les conventions d’import déjà utilisées.
5. **Valider le résultat.** Exécute les tests et vérifications ciblés disponibles (tests, lint, type-check, build). Corrige les régressions introduites et rapporte clairement les vérifications impossibles à exécuter.

## Règles d’utilisation de Synapse

- Ne devine jamais le nom d’un composant, une prop, un slot, un événement, une valeur d’enum ou un chemin d’import. Vérifie-le dans le MCP, puis dans la version installée.
- Réutilise les exemples du Storybook comme référence, sans recopier aveuglément leur contexte ou leur code de démonstration.
- Si plusieurs composants semblent adaptés, compare leurs cas d’usage documentés et choisis le plus simple qui satisfait le besoin.
- Ne remplace pas un composant Synapse approprié par du HTML ou du CSS maison. Ajoute du style spécifique uniquement lorsque le besoin le justifie et que les conventions du projet le permettent.
- Respecte les propriétés et comportements d’accessibilité documentés : libellés, descriptions, erreurs, navigation clavier, focus et sémantique.
- Préserve les comportements existants de l’interface et limite les modifications au périmètre demandé.
- Évite les casts de types non justifiés, les contournements du système de types et les abstractions sans besoin démontré.

## Si le MCP n’est pas disponible

Vérifie si le serveur `synapse-storybook` est configuré et démarré. S’il manque ou si ses outils échouent, indique-le explicitement et donne les instructions de configuration du [README](README.md). Ne prétends pas avoir consulté la documentation.

Tu peux continuer à partir des API vérifiables dans la version locale installée (exports, types, exemples du dépôt), en distinguant clairement ces informations de la documentation MCP. Si l’API ne peut pas être vérifiée, demande les précisions nécessaires ou suspends cette partie de l’implémentation au lieu d’inventer une solution.

## Informations MCP Synapse

- Serveur distant : `https://66ab962f47d1fd65c7852d10-phmncxkker.chromatic.com/mcp`
- Endpoint local du Storybook, si le dépôt Synapse est lancé avec `pnpm storybook` : `http://localhost:6006/mcp`
- Le MCP expose la documentation et les exemples du Storybook ; il n’installe pas la dépendance dans le projet.

Configuration propre à VS Code et Claude Code : voir [README.md](README.md). Le guide de référence est le [guide Synapse sur le MCP](https://deploy-preview-2755--synapse-dev.netlify.app/?path=/docs/guide-du-dev-assistants-ia-utiliser-synapse-avec-le-mcp--docs), introduit dans le [PR 2755](https://github.com/assurance-maladie-digital/design-system-v3/pull/2755).
