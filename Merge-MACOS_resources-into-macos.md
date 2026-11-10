1. Archive macos and MACOS_resources repos:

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

2. Rewrite history

**macos**
Here we need to remove npsol files that were hiding in a different location in the repo that weren't removed the last time this operation was performed. We've also elected to remove all pgplot files as part of this operation.
```
git clone --mirror https://github.com/nasa-jpl/macos.git
cd macos.git
git log --all --diff-filter=A --name-only --format= | grep -i 'npsol\|pgplot' | sort -u > ../macos-remove.txt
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
```

Now we can rewrite the history and verify the operation completed successfully:

```
git filter-repo --invert-paths --paths-from-file ..macos-remove.txt --force
# verify: every ref reads 0 for the removed names
for ref in $(git for-each-ref --format='%(refname)'); do
    n=$(git log $ref --diff-filter=A --name-only --format= | grep -ci 'npsol\|pgplot\|optiix\|iris'); echo "$ref $n"
done | awk '$2!=0{bad=1; print} END{exit bad}' && echo "$macos: clean on every ref"
git reflog expire --expire=now --all && git gc --prune=now --aggressive && du -sh .
```

**MACOS_resources**: