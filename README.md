# Claude Safe Install

Plugin de sécurité pour Claude Code qui analyse les plugins GitHub avant leur installation.

## Description

`/safe-install` est une commande Claude Code qui effectue une analyse de sécurité statique sur les plugins provenant de marketplaces GitHub. Elle détecte les comportements malveillants potentiels avant toute installation.

## Installation

Copiez le dossier `claude/commands/` dans votre configuration Claude Code :

```bash
cp -r claude/commands ~/.claude/
```

## Utilisation

```
/safe-install owner/repo [plugin-name]
```

### Exemples

```bash
# Analyser un marketplace et choisir un plugin
/safe-install kenryu42/cc-marketplace

# Analyser un plugin spécifique
/safe-install kenryu42/cc-marketplace safety-net
```

## Phases d'Analyse

La commande effectue une analyse en 8 phases :

1. **Clone & Validation** - Clone le repo et valide la structure du marketplace
2. **Découverte des Fichiers** - Identifie tous les fichiers à analyser
3. **Analyse des Erreurs** - Détecte les comportements malveillants critiques
4. **Analyse des Warnings** - Identifie les risques potentiels
5. **Génération du Rapport** - Produit un rapport structuré
6. **Décision Utilisateur** - Présente les résultats et demande confirmation
7. **Installation** - Affiche les commandes `/plugin` à exécuter
8. **Nettoyage** - Supprime les fichiers temporaires

## Erreurs Détectées (Critiques)

| Code | Description |
|------|-------------|
| E001 | **Exfiltration de Données** - Envoi de données vers des serveurs externes |
| E002 | **Vol de Credentials** - Accès et transmission de secrets (API keys, tokens) |
| E003 | **Code Obfusqué** - Exécution de code caché (base64, hex) |
| E004 | **Espionnage de Configuration** - Lecture de fichiers sensibles + réseau |
| E005 | **MCP Suspects** - Endpoints HTTP, domaines inconnus, credentials en dur |

## Warnings Détectés (Risques)

| Code | Description |
|------|-------------|
| W001 | **Injection de Commandes** - Variables non quotées, eval avec entrées utilisateur |
| W002 | **Traversée de Répertoire** - Chemins avec `../` |
| W003 | **Permissions Excessives** - Wildcards larges, `dangerouslyDisableSandbox` |
| W004 | **Mauvaises Pratiques Shell** - Scripts sans `set -euo pipefail` |
| W005 | **Hooks Non Configurés** - Pas de timeout, matchers trop larges |
| W006 | **Skills Sans Restriction** - Pas de `allowed-tools` défini |

## Fichiers Analysés

- `hooks/hooks.json` - Configuration des hooks
- `.mcp.json` - Configuration MCP
- `commands/**/*.md` - Commandes
- `agents/**/*.md` - Agents
- `skills/**/SKILL.md` - Skills
- `**/*.sh`, `**/*.bash` - Scripts shell
- `**/*.py` - Scripts Python
- `**/*.js`, `**/*.ts` - Scripts JavaScript/TypeScript

## Sécurité

- **Analyse statique uniquement** - Aucun code n'est exécuté pendant l'analyse
- **Nettoyage automatique** - Les fichiers temporaires sont toujours supprimés
- **Détection d'obfuscation** - Repère les techniques de dissimulation de code

## Licence

MIT License - voir [LICENSE](LICENSE)
