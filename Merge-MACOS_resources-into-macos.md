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

***
PICKING THIS BACK UP ON 11/16/2026

Dave took care of the merge conflicts and everything is looking good on MACOS_resources:main. He also restored a couple of required files that got swept up in the history rewrite, and managed to sneak in a bit of new functionality too 8)


## 4. Merge MACOS_resources:main into macos:mr_merge. (done in 0a526602)

First, create an mr_merge branch (off of dev) on the macos repo:

```
git checkout dev
git branch mr_merge
git co mr_merge
```

Now merge MACOS_resources:main into a subdirectory on macos:mr_merge (this will preserve the history of MACOS_resources). In macos:mr_merge:

```
git remote add MACOS_resources ../MACOS_resources
git fetch MACOS_resource
git merge --allow-unrelated-histories MACOS_resources/main
git remote remove MACOS_resources
```

NOTE: the macos repo is now huge. These are the particularly large files:

```
remote: warning: See https://gh.io/lfs for more information.
remote: warning: File mmacos/design/examples/e2e/s4_jacobians.mat is 66.17 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/s4_jacobians.mat is 73.57 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/s4_jacobians.mat is 71.10 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/s4_jacobians.mat is 71.10 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/challenges/afocal4/wall/logs/wall_ctl_t-100.log is 50.52 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/challenges/afocal4/wall/logs/wall_ctl_t-90.log is 51.24 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/e2e_pie_met.mat is 60.11 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/e2e_pie_met.mat is 61.41 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/s4_jacobians.mat is 70.18 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/challenges/afocal4/wall/logs/wall_ctl_t-80.log is 51.24 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/s4_jacobians.mat is 73.64 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: File mmacos/design/examples/e2e/e2e_pie_met.mat is 61.42 MB; this is larger than GitHub's recommended maximum file size of 50.00 MB
remote: warning: GH001: Large files detected. You may want to try Git Large File Storage - https://git-lfs.github.com.
```


## 5. Rearrange macos repo (done in f60dfbb2)
Rearranging according to https://github.com/nasa-jpl/macos/wiki/Directory-structure-when-bringing-in-MACOS_resources

This work is done in a separate commit from the merge done in step 4. The table below enumerates the changes made in this commit

| Old path               |   New path              |
|------------------------|-------------------------|
| `cmake/CMakeLists.txt` | `CmakeLists.txt`        |
| `docs/Archive/`        | `doc/Archive/`          |
| `docs/macos-manual/`   | `doc/macos-manual/`     |
| `docs/mmacos-manual/`  | `doc/mmacos-manual/`    |
| `docs/macosCmdRef.pdf` | `doc/macosCmdRef.pdf`   |
| `docs/macosMan.pdf`    | `doc/macosMan.pdf`      |
| `docs/mmacosMan.pdf`   | `doc/mmacosMan.pdf`     |
| `GMI/`                 | `api/GMI/`              |
| `macos_f90/`           | `src/`                  |
| `mmacos/`              | `api/mmacos/`           |
| `optical_design/`      | `tools/optical_design/` |
| `pymacos/`             | `api/pymacos/`          |
| `rx_converter/`        | `tools/rx_converter/`   |
| `segmirmaker`          | `tools/segmirmaker/`    |

I did my best to update `.gitattributes`, `.gitignore`, `DEV_FILES.md`, and `release-exclude.txt` with these new paths.

## Postscript
This is as far as I'm going to take things. It's up to the people who actually understand what's going on in the source code to take over from here. In my mind, the next steps are:

1. Luis to get everything building via cmake
2. Consider cleaning up the repo a bit. There are a few (well, a lot) of things that seem like maybe they don't need to be in the repo. For example: `demo_session/` (many many Powerpoint presentations?) and `scratchpad/`. There may be some overlap in what is in `docs/` now too. 
3. Consider moving the "dev branch only" artifacts to a `.dev` directory. The root directory of the repo is currently really really cluttered with Claude markdown artifacts and it's a bit hard to get your bearings because of the volume of files. This could simplify the release to main too: just remove everything in the `.dev` directory once you're on main and you're good to go?