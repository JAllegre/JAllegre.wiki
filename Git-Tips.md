# Git config
## Set your user name

```git config --global user.name "FIRST_NAME LAST_NAME or USERNAME"```

## Set your email address:

```git config --global user.email "MY_NAME@example.com"```

## Set push to current branch as default (no more need to specify branch or origin)

```git config --global push.default current```

## Set pull to rebase by default (avoid merge commit)

```git config --global pull.rebase true```

## Get a git config value
git config --global --get credential.helper

# Git commands
## Ensure git open the VSCode/GitLens editor for interactive rebase

> git config --global sequence.editor "code --wait --reuse-window"

## Fully clean local working directory of untracked/ignored/cached files: 
???

## Clean outdated remote branch (to perform at a regular basis)
 
```git fetch --all --prune```

## Get and set a new github token 

Generate a new token (<https://github.com/settings/tokens>) then:

git config --unset-all credential.helper
git config --global --unset-all credential.helper
git config --system --unset-all credential.helper
git remote set-url origin <https://USERRNAME:NEW_TOKEN@github.com/Viabeez/backend.git/>
