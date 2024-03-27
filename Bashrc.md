```sh

export GIT_PS1_SHOWDIRTYSTATE=1
export GIT_PS1_SHOWSTASHSTATE=1
export GIT_PS1_SHOWUNTRACKEDFILES=1
export GIT_PS1_SHOWUPSTREAM=verbose
export GIT_PS1_DESCRIBE_STYLE=branch
export PS1='\e[0;32m\w\e[m\e[33m$(__git_ps1)\e[m\e[0;32m \$\e[m '

alias ll='ls -AlF --group-directories-first'

alias gl='git log -50 --pretty=format:"%Cgreen%h%Creset %s [%an] %Cred%d%Creset"'
alias pull="git pull"
alias push="git push"
alias pul="git pull"
alias pus="git push"
alias gs="git status"
alias gc="git checkout"
alias gb="git branch -a"
alias cle="git clean -ffxd"

BROWSER=/mnt/c/PROGRA~1/Google/Chrome/Application/Chrome.exe
```