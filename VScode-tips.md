# Useful settings

### Bracket colorisation
Search for "bracket pairs" and set "bracket pairs" to active "bracket pairs horizontal" to active

# Useful Extentions
- **Highlight Matching Tag**: Highlights matching closing and opening tags
- **Code Spell Checker** + **French - Code Spell Checker**: Spelling checker for source code

# User Snippets

```json
	"log": {
		"scope": "javascript,typescript,typescriptreact,javascriptreact",
		"prefix": "!log",
		"body": "console.log('$TM_FILENAME:$TM_LINE_NUMBER/FUNC | $1');",
		
	}
```
# Usefull settings

```json
{
  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": "active",
  "workbench.colorCustomizations": { "tab.activeBackground": "#3f0064" },
  "workbench.tree.indent": 16,
  "workbench.editor.enablePreview": false,
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.enablePersistentSessions": false,
  "gitlens.views.commits.avatars": false,
  "gitlens.views.commits.showBranchComparison": false,
  "gitlens.views.commits.pullRequests.showForBranches": false,
  "gitlens.views.commits.pullRequests.enabled": false,
  "gitlens.views.showRelativeDateMarkers": false,
  "git.inputValidationSubjectLength": 200,
  "git.inputValidationLength": 200,
  "files.eol": "\n",
  "window.title": "${folderName}",
  "git.mergeEditor": false,
  "[yaml]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[javascript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "diffEditor.ignoreTrimWhitespace": false,
  "[css]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[json]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "git.autofetch": true,
  "security.allowedUNCHosts": ["wsl.localhost"],
  "typescript.updateImportsOnFileMove.enabled": "always",
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "editor.formatOnSave": true,
  "[typescriptreact]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "git.confirmSync": false

}
```