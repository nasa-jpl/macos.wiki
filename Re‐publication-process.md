This page is an attempt to capture the steps that will be taken to bring this repository back to a public repo. I will delete this page once I've made the repo public again.



My general approach is to test this procedure on a mirrored copy of the repo before proceeding with the real thing:
1. Merge the agreed upon ``<target>`` branch into ``main`` and delete the ``<target>`` branch
2. Merge the [rem_npsol](https://github.com/nasa-jpl/macos/tree/rem_npsol) branch into ``main`` and delete the ``rem_npsol`` branch
3. Run ``git-filter-repo`` to remove the offending files from the commit history
4. Force push the resulting repository back to GitHub

## Questions
* Do I need to do step 2 above or has the ``<target>`` branch already done this?
``-- From Scott:  I do not think you need to do this step.  The ``<target>`` branch compiles without npsol by default.  However, the npsol source code IS in the branch under macos_f90/npsol/ and needs to be removed.  If one tells the makefile to use npsol, it will look for it there, but the user has to supply the code.  (without npsol, John Lou's prescription-line optimizer commands will not work, but Luis and Dave are actively working on a replacement for npson so the commands will work again)``
* Is the ``<target>`` branch ``opt-dev``?
``-- From Scott:  Per Luis and my perspective, yes.``
-- From Dave:  I'm OK with this [releasing opt-dev] as long as the non-release branches are non-public, sos
we can use non-public add-ons like npsol. The release-candidate does not
have mmacos, and pymacos is behind a little bit, but otherwise I've kept
up with bug fixes. It's releasable! But no problem if you all prefer
opt-dev.

Let me know and I'll stop updating release-candidate. I'll move
new-optimizer work to a new branch anyways.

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
 


