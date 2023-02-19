# Notes on reviewing commits for a release

### Getting the list of commits:

```
# add --reverse to get the commits in chronological order
git rev-list --reverse OLD_SHA..NEW_SHA 
```

### Show all commit messages between hashes
```
# add --reverse to get the commits in chronological order
git log --reverse OLD_SHA..NEW_SHA 
```

Get a full diff between revisions and check for changes to "pub things".

```
git diff OLD_SHA..NEW_SHA | rg pub
```

```
for rev in $(git rev-list --reverse OLD_SHA..NEW_SHA); do echo $rev && gitk $rev; done
```