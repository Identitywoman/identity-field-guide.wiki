Welcome to the identity-field-guide wiki!

before working on stuff
```
g checkout -b sometask
```

do work locally, after making some edits
```
git add .
git status
git commit -m "something about what I did"
```

when back online, check if someone else made changes
```
git checkout master 
git pull origin master 
```

if no changes:
```
git merge sometask
git push origin master
```

if changes...
```
 git checkout stuff 
git rebase master 
git checkout master 
git push origin master 
```