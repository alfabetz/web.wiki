# Git Cheat Sheet
## Git: configurations
```
git config --global user.name "FirstName LastName"
git config --global user.email "your-email@mail-provider.com"
git config --global color.ui true
git config --list
```

## Git: starting a repository
```
git init
git status
```

## Git: staging files
```
git add <filename>
git add <filename> <another-filename> <yet-another-filename>
git add .
git add --all
git add -A
git rm --cached <filename>
git reset <filename>
```

## Git: committing to a repository
```
git commit -m "Add three files"
git reset --soft Head^
git commit --amend -m <enter your message>
```

## Git: pulling and pushing from and to repositories
```
git remote add origin <link>
git push -u origin master
git clone <clone>
git pull
```