# Skill Synapse pour Figma et Vue.js

Skill au format [Agent Skills](https://agentskills.io/specification) pour concevoir des maquettes Figma et créer ou modifier des interfaces Vue.js avec `@cnamts/synapse`. Le même contenu `SKILL.md` est utilisable avec Claude Code et GitHub Copilot dans VS Code.

Pour le code, le skill privilégie Synapse. Vuetify, sur lequel Synapse s’appuie, n’est qu’un fallback si aucun composant Synapse ne convient et si l’API Vuetify correspond aux dépendances réellement disponibles dans le projet. Context7 peut aider à consulter sa documentation lorsqu’il est disponible, mais n’est pas requis.

Pour Figma, les références de conception sont dans `references/design-guidelines/`. Elles décrivent Synapse v1.2.1 et ne remplacent pas la documentation MCP ni les types du package pour le développement Vue.

## Installation du skill

Copiez le dossier de ce skill sous le répertoire de skills du client :

- **GitHub Copilot dans VS Code** : `.agents/skills/synapse-skill/`
- **Claude Code** : `.claude/skills/synapse-skill/`

Le dossier installé doit contenir `SKILL.md` et, pour les tâches Figma, le dossier `references/design-guidelines/`. Dans VS Code, vous pouvez ensuite vérifier sa découverte avec `/skills`. Claude Code charge les skills de projet depuis `.claude/skills/`.

## Connexion au MCP Storybook Synapse

Le skill attend un serveur MCP nommé `synapse-storybook`. L’endpoint distant de production documenté par le projet est :

`https://66ab962f47d1fd65c7852d10-phmncxkker.chromatic.com/mcp`

### VS Code avec GitHub Copilot

Ajoutez cette entrée à `.vscode/mcp.json` (ou fusionnez-la avec la configuration existante) :

```json
{
  "servers": {
    "synapse-storybook": {
      "type": "http",
      "url": "https://66ab962f47d1fd65c7852d10-phmncxkker.chromatic.com/mcp"
    }
  }
}
```

Enregistrez le fichier, démarrez le serveur MCP si VS Code le demande, puis autorisez ses outils dans la conversation Copilot.

### Claude Code

Depuis la racine du projet, exécutez :

```sh
claude mcp add --transport http --scope project synapse-storybook https://66ab962f47d1fd65c7852d10-phmncxkker.chromatic.com/mcp
```

### Storybook local

Si le dépôt Synapse tourne localement via `pnpm storybook`, le MCP est disponible par défaut sur `http://localhost:6006/mcp`. Configurez cette URL comme serveur `synapse-storybook` dans le client concerné à la place de l’endpoint distant.

## Références de conception Figma

Les guides de `references/design-guidelines/` documentent l’usage de la bibliothèque Figma Synapse : fondations, choix de composants, exemples et anti-patterns. Ils sont à consulter pour les maquettes, pas comme référence d’API pour le code Vue. Les propriétés Figma ne sont pas nécessairement les props des composants `@cnamts/synapse`.

## Références

- [Guide Synapse : utiliser le MCP](https://deploy-preview-2755--synapse-dev.netlify.app/?path=/docs/guide-du-dev-assistants-ia-utiliser-synapse-avec-le-mcp--docs)
- [PR 2755 : ajout du serveur MCP à la documentation Storybook](https://github.com/assurance-maladie-digital/design-system-v3/pull/2755)
- [Agent Skills : spécification](https://agentskills.io/specification)
