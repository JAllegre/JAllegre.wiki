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
  "window.title": "${folderName}",
  "files.eol": "\n",

  "editor.bracketPairColorization.enabled": true,
  "editor.guides.bracketPairs": "active",
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,

  "workbench.colorCustomizations": { "tab.activeBackground": "#3f0064" },
  "workbench.tree.indent": 16,
  "workbench.editor.enablePreview": false,

  "terminal.integrated.enablePersistentSessions": false,

  "git.autofetch": true,
  "git.inputValidationSubjectLength": 250,
  "git.inputValidationLength": 250,
  "git.mergeEditor": false,

  "diffEditor.ignoreTrimWhitespace": false,

  "typescript.updateImportsOnFileMove.enabled": "always",
  "javascript.updateImportsOnFileMove.enabled": "always",

  "gitlens.views.commits.avatars": false,
  "gitlens.views.commits.showBranchComparison": false,
  "gitlens.views.commits.pullRequests.showForBranches": false,
  "gitlens.views.commits.pullRequests.enabled": false,
  "gitlens.views.showRelativeDateMarkers": false
}

```