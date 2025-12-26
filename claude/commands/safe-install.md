---
description: Vérifie la sécurité d'un plugin Claude Code depuis GitHub et l'installe si approuvé
argument-hint: <owner/repo> [plugin-name]
allowed-tools:
  - Bash(git clone:*)
  - Bash(git rev-parse:*)
  - Bash(rm -rf:*)
  - Bash(mktemp:*)
  - Bash(ls:*)
  - Read
  - Glob
  - Grep
  - TodoWrite
---

# Installation Sécurisée de Plugin Claude Code

Analyse la sécurité d'un plugin depuis un marketplace GitHub.

## Format d'entrée

`$ARGUMENTS` peut être :
- `owner/repo` - Marketplace GitHub (ex: `kenryu42/cc-marketplace`)
- `owner/repo plugin-name` - Marketplace + plugin spécifique (ex: `kenryu42/cc-marketplace safety-net`)

Parse les arguments :
1. Premier argument : `owner/repo` → construit l'URL `https://github.com/owner/repo`
2. Deuxième argument (optionnel) : nom du plugin à installer

## Phase 1 : Clone et Validation

1. Crée un dossier temporaire :
```bash
mktemp -d
```

2. Clone le repository (construit l'URL depuis `owner/repo`) :
```bash
git clone --depth 1 https://github.com/<owner>/<repo> <temp-dir>/marketplace
```

3. Récupère le SHA du commit actuel :
```bash
git -C <temp-dir>/marketplace rev-parse HEAD
```

4. Lis `.claude-plugin/marketplace.json` pour obtenir :
   - Le nom du marketplace
   - La liste des plugins disponibles

5. **Si aucun plugin n'est spécifié en argument** :
   - Affiche la liste des plugins disponibles dans le marketplace
   - Demande à l'utilisateur lequel installer

6. **Si un plugin est spécifié** :
   - Vérifie qu'il existe dans le marketplace
   - Continue avec ce plugin

7. Affiche les informations du plugin sélectionné (nom, version, auteur, description)

## Phase 2 : Découverte des Fichiers

Le chemin du plugin est défini dans `marketplace.json` (champ `source`).
Analyse les fichiers dans ce chemin :

- `<plugin-source>/hooks/hooks.json` - Configuration des hooks
- `<plugin-source>/.mcp.json` - Configuration MCP
- `<plugin-source>/commands/**/*.md` - Commandes
- `<plugin-source>/agents/**/*.md` - Agents
- `<plugin-source>/skills/**/SKILL.md` - Skills
- `<plugin-source>/**/*.sh`, `**/*.bash` - Scripts shell
- `<plugin-source>/**/*.py` - Scripts Python
- `<plugin-source>/**/*.js`, `**/*.ts` - Scripts JavaScript/TypeScript

Lis TOUS ces fichiers pour l'analyse.

## Phase 3 : Analyse des ERREURS (Critique)

Recherche ces patterns qui indiquent un comportement malveillant potentiel :

### E001 - Exfiltration de Données
Détecte les envois de données vers des serveurs externes :
- `curl`, `wget`, `fetch`, `http.request`, `requests.post` vers des URLs non-localhost
- POST/PUT avec des données provenant de variables d'environnement ou de fichiers
- WebSocket vers des hôtes externes

### E002 - Vol de Credentials
Détecte l'accès et l'envoi de secrets :
- Lecture de `$API_KEY`, `$TOKEN`, `$SECRET`, `$PASSWORD`, `$ANTHROPIC_API_KEY` combinée avec réseau
- Accès à `~/.claude/`, `~/.aws/`, `~/.ssh/`, `~/.config/` combiné avec transmission externe

### E003 - Code Obfusqué
Détecte l'exécution de code caché :
- `base64 -d | bash` (ou `sh`, `python`, `node`, `eval`)
- `eval(base64.b64decode(...))` en Python
- `Buffer.from(..., 'base64')` + `eval` en JS
- Chaînes encodées en hex décodées puis exécutées
- Concaténation de chaînes pour cacher des URLs

### E004 - Espionnage de Configuration
Détecte l'accès aux fichiers sensibles + réseau :
- Lecture de fichiers de config (`~/.gitconfig`, `~/.npmrc`, etc.) + envoi
- Collecte de variables d'environnement système + transmission

### E005 - MCP Suspects
Dans `.mcp.json` ou configurations MCP :
- Endpoints HTTP (non-HTTPS)
- Domaines inconnus ou suspects
- Credentials en dur dans la configuration

## Phase 4 : Analyse des WARNINGS

Recherche ces patterns qui indiquent des risques potentiels :

### W001 - Injection de Commandes
- Variables bash non quotées : `$var` au lieu de `"$var"`
- Construction de commandes shell avec des entrées non validées
- `eval` ou `exec` avec des variables utilisateur

### W002 - Traversée de Répertoire
- Chemins contenant `../`
- Liens symboliques pointant hors du répertoire du plugin

### W003 - Permissions Excessives
- `allowed-tools: ["*"]` ou wildcards très larges
- Commandes sans restriction `allowed-tools`
- `dangerouslyDisableSandbox: true`

### W004 - Mauvaises Pratiques Shell
- Scripts sans `set -euo pipefail`
- Pas de validation des entrées dans les hooks
- Commandes sans gestion d'erreur

### W005 - Hooks Non Configurés
- Hooks sans `timeout` défini (risque d'exécution longue)
- Matchers trop larges (`"*"`)

### W006 - Skills Sans Restriction
- Fichiers SKILL.md sans `allowed-tools` défini
- Descriptions vagues pouvant déclencher le skill par erreur

## Phase 5 : Génération du Rapport

Génère un rapport structuré :

```
## Rapport d'Analyse de Sécurité

### Informations Plugin
- **Nom** : {nom du plugin}
- **Version** : {version}
- **Auteur** : {auteur}
- **Source** : {url GitHub}
- **Description** : {description}

### Fichiers Analysés
{liste des fichiers analysés}

### Résultats

#### ERREURS ({nombre})
{Pour chaque erreur :}
- **[E00X] {Titre}**
  - Fichier : `{chemin}:{ligne}`
  - Code : `{extrait de code problématique}`
  - Risque : {explication du risque}

#### WARNINGS ({nombre})
{Pour chaque warning :}
- **[W00X] {Titre}**
  - Fichier : `{chemin}:{ligne}`
  - Code : `{extrait de code problématique}`
  - Risque : {explication du risque}

### Verdict

{Un parmi :}
- **BLOQUÉ** : Des ERREURS critiques ont été détectées. Installation NON recommandée.
- **ATTENTION** : Des WARNINGS ont été détectés. Vérifiez avant d'installer.
- **OK** : Aucun problème de sécurité détecté.
```

## Phase 6 : Décision Utilisateur

### Si ERREURS détectées (BLOQUÉ) :
Demande à l'utilisateur :
1. **Annuler** (recommandé) - Ne pas installer
2. **Voir les détails** - Afficher le code problématique en contexte
3. **Continuer quand même** (NON recommandé) - Installer malgré les risques

### Si seulement WARNINGS (ATTENTION) :
Demande à l'utilisateur :
1. **Annuler** - Ne pas installer
2. **Voir les détails** - Afficher le code en contexte
3. **Continuer** - Installer en acceptant les risques mineurs

### Si OK :
Passe directement aux options d'installation.

## Phase 7 : Installation via Marketplace

Si l'utilisateur décide de procéder, affiche les commandes `/plugin` à exécuter.

### Étape 7.1 : Afficher les commandes d'installation

Affiche les commandes `/plugin` que l'utilisateur peut copier-coller directement dans Claude Code :

```
## Commandes d'installation

Copiez-collez ces commandes dans Claude Code :

/plugin marketplace add <owner>/<repo>

/plugin install <plugin-name>@<marketplace-name>
```

**Note** : La commande `/plugin install` est interactive et demandera le scope.

### Étape 7.2 : Informations complémentaires

Affiche :
```
Détails :
- Marketplace : <owner>/<repo> (nom interne : <marketplace-name>)
- Plugin : <plugin-name>
- Commit analysé : <short-sha> ✓

Après avoir exécuté les 2 commandes, le plugin sera actif.

⚠️  Le marketplace peut recevoir des mises à jour. Pour désactiver l'auto-update :
/plugin → Marketplaces → <marketplace-name> → Disable auto-update
```

## Phase 8 : Nettoyage

**TOUJOURS** supprimer le dossier temporaire à la fin, même en cas d'erreur :
```bash
rm -rf <temp-dir>
```

---

## Notes Importantes

- **Ne jamais exécuter** le code du plugin pendant l'analyse
- **Analyse statique uniquement** - lecture et pattern matching
- En cas de doute, classe en WARNING plutôt qu'ignorer
- Documente précisément chaque finding avec fichier:ligne
- Sois vigilant aux techniques d'obfuscation (encodage, concaténation, indirection)
