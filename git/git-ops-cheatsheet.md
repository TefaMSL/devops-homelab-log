# Git & GitOps Daily Operations Cheat Sheet

## Safe Sync & Recovery
```bash
git status -sb
git pull --rebase origin main
git log --oneline --graph --decorate -n 15
git reflog -n 10
```

## Commit Signing (SSH Key)
```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git config --global commit.gpgsign true
```
