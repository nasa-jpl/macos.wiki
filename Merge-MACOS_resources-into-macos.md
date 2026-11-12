## 1. Archive macos and MACOS_resources repos:

**macos**:
```
git clone --mirror https://github.com/nasa-jpl/macos.git
git -C macos.git bundle create macos.bundle --all
cd macos.git
git bundle verify macos.bundle
```

**MACOS_resources**:
```
git clone --mirror https://github.com/nasa-jpl/MACOS_resources.git
git -C MACOS_resources.git bundle create MACOS_resources.bundle --all
cd MACOS_resources.git
git bundle verify MACOS_resources.bundle
```

Move these directories to an archival location.

## 2. Rewrite history

**macos**

Here we need to remove npsol files that were hiding in a different location in the repo that weren't removed the last time this operation was performed. We've also elected to remove all pgplot files as part of this operation.
```
git clone --mirror https://github.com/nasa-jpl/macos.git
cd macos.git
git log --all --diff-filter=A --name-only --format= | grep -i 'npsol\|pgplot' | sort -u > ../macos-remove.txt
git log --all --diff-filter=A --name-only --format= | grep -i 'optiix\|iris' | sort -u >> ../macos-remove.txt
```
Note that giza includes some files that have pgplot in the name. Presumably these should remain, so they need to be removed from the macos-remove.txt file. The files that were excluded from this operation are

```
macos_f90/giza/doc/cpgplot_status.pl
macos_f90/giza/doc/pgplot_status.pl
macos_f90/giza/docs/documentation/cpgplot-status.html
macos_f90/giza/docs/documentation/pgplot-status.html
macos_f90/giza/docs/documentation/pgplot.shtml
macos_f90/giza/src/cpgplot.h
macos_f90/giza/src/cpgplot.pc.in
macos_f90/giza/src/giza-cpgplot.c
macos_f90/giza/src/giza-pgplot.f90
macos_f90/giza/src/pgplot.pc.in
BRIEF_ccmac_iris_save_crash.md
REPORT_iris_save_crash.md
```

Now we can rewrite the history and verify the operation completed successfully:

```
git filter-repo --invert-paths --paths-from-file ../macos-remove.txt --force
# verify
git log --all --diff-filter=A --name-only --format= | grep -i 'npsol\|pgplot' | sort -u
git log --all --diff-filter=A --name-only --format= | grep -i 'optiix\|iris' | sort -u
# Remove unreachable commits and objects
git reflog expire --expire=now --all && git gc --prune=now --aggressive
```

Finally, we can force push the rewritten repos, but first we need to add a remote:

```
git remote add origin https://github.com/nasa-jpl/macos.git
git push --mirror --force
```

Verify this worked by cloning the repo and running the following command:

```
git log --all --no-renames --name-only --format= | grep -i 'npsol\|pgplot\|optiix\|iris' | sort -u
```

**MACOS_resources**

Here we're removing IRIS and OPTiiX sensitivities, plus a bunch of artifacts that shouldn't have been committed

```
git clone --mirror https://github.com/nasa-jpl/MACOS_resources.git
cd MACOS_resources.git
git log --all --diff-filter=A --name-only --format= | grep -i 'optiix\|iris' | sort -u > ../resources-remove.txt
git ls-tree -r --name-only dev-candidate | grep -E '\.(mat|png|log|pptx)$' | grep -v '^pymacos/tests/\|^mmacos/tests/' >> ../resources-remove.txt
sort -u -o ../resources-remove.txt ../resources-remove.txt
```

Now we can rewrite the history and verify the operation completed successfully:

```
git filter-repo --invert-paths --paths-from-file ../resources-remove.txt --force
# verify
git log --all --diff-filter=A --name-only --format= | grep -i 'optiix\|iris' | sort -u
# Remove unreachable commits and objects
git reflog expire --expire=now --all && git gc --prune=now --aggressive
```

Finally, we can force push the rewritten repos:

```
git remote add origin https://github.com/nasa-jpl/MACOS_resources.git
git push --mirror --force
```

Verify this worked by cloning the repo and running the following command:

```
git log --all --no-renames --name-only --format= | grep -i 'npsol\|pgplot\|optiix\|iris' | sort -u
```

## 3. Merge dev-candidate into dev

First, complete a review on GitHub. Then,

```
git pull origin dev
git checkout dev
git merge --ff-only dev-candidate
git push -u origin dev
git branch -d dev-candidate
```

END OF WORK PERFORMED 11/11/2026
***

I'm now stuck. History is rewritten and verified clean. dev-candidate has been merged into dev on both macos and MACOS_resources. We need to merge dev into main on MACOS_resources but there are merge conflicts I don't know how to resolve. Dave - I think you need to have Claude help you here unless you know what to do yourself. 

Once everything is good to go on MACOS_resources/main, I'll make an mr_merge branch off of macos/dev and migrate the contents of MACOS_resources/main to macos/mr_merge. Then we can archive MACOS_resources and focus on getting the whole suite running on macos/mr_merge, which will eventually be merged into macos/dev, and finally to macos/main with an extra commit to remove the collection of files identified in release-exclude.txt.
