# Useful Extentions
- **Prettier**
- **ESlint**
- **Highlight Matching Tag**
- **Auto Rename Tag**
- **Code Spell Checker** 
- **French - Code Spell Checker**
- **Git Graph**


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
  "editor.stickyScroll.enabled": false,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,

  "workbench.colorCustomizations": { "tab.activeBackground": "#3f0064" },
  "workbench.tree.indent": 16,
  "workbench.editor.enablePreview": false,

  "terminal.integrated.enablePersistentSessions": false,
  "terminal.integrated.cwd": "${workspaceFolder}",
 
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
  "gitlens.views.showRelativeDateMarkers": false,

  "cSpell.language": "en,fr",
  "cSpell.userWords": ["jallegre"],
}

```