Welcome to the git-rebase-presentation wiki!

### Handy tools
Add this to your ~/.gitconfig
```ini
[alias]
        lg = log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit --date=relative
```

### Experiment with Merge
```bash
cd ~/bpg-1-rebase/merge
# Checkout how the history looks.
git lg
```