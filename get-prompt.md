```
sudo mkdir -v /usr/local/etc/bash_completion.d 
sudo wget https://raw.githubusercontent.com/git/git/master/contrib/completion/git-completion.bash -O /usr/local/etc/bash_completion.d/git-completion.bash
sudo chmod 755 /usr/local/etc/bash_completion.d/git-completion.bash
sudo wget https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh -O /usr/local/etc/bash_completion.d/git-prompt.sh
sudo chmod 755 /usr/local/etc/bash_completion.d/git-prompt.sh
```


`vim ~/.bashrc`

```
# git ps1
source /usr/local/etc/bash_completion.d/git-prompt.sh
source /usr/local/etc/bash_completion.d/git-completion.bash
GIT_PS1_SHOWDIRTYSTATE=true
GIT_PS1_SHOWSTASHSTATE=true
GIT_PS1_SHOWUNTRACKEDFILES=true
GIT_PS1_SHOWUPSTREAM="auto"
GIT_PS1_SHOWCOLORHINTS=true
export PS1='[\u@\h \W$(__git_ps1 " (%s)")]\$ '
```

`source ~/.bashrc`