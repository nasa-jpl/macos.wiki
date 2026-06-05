This page is an attempt to capture the steps that will be taken to bring this repository back to a public repo. I will delete this page once I've made the repo public again.



My general approach is to test this procedure on a mirrored copy of the repo before proceeding with the real thing:
1. Merge the agreed upon ``<target>`` branch into ``main`` and delete the ``<target>`` branch
2. Merge the [rem_npsol](https://github.com/nasa-jpl/macos/tree/rem_npsol) branch into ``main`` and delete the ``rem_npsol`` branch
3. Run ``git-filter-repo`` to remove the offending files from the commit history
4. Force push the resulting repository back to GitHub

## Questions
* Do I need to do step 2 above or has the ``<target>`` branch already done this?
* Is the ``<target>`` branch ``opt-dev``?

## Procedure (in-work)
1. Locally create a mirror copy of the existing private ``macos`` repository called ``macos_tmp`` via https://docs.github.com/en/repositories/creating-and-managing-repositories/duplicating-a-repository
2. <<details of merge operation once it's decided on>>
3. Delete ``<target>`` branch
4. Remove npsol via https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
5.


## Making a copy of the source code to give to C. Roske
1. Check out opt-dev
2. Remove npsol directory
3. Remove PLAN.md, CLAUDE.md, docs/Archive, ZGD_test_files
4. Send to Roske
5. Create `roske` branch and hang on to this for debugging purposes
 


