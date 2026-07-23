This page is an attempt to capture the steps that will be taken to bring this repository back to a public repo. I will delete this page once I've made the repo public again.


Plan:
1. Create a mirror clone of this repo with ``git clone --mirror https://github.com/nasa-jpl/macos.git``
    - Maybe also make a duplicate repo just in case
2. Create ``test`` branch from ``main``
3. Test merging ``sls-dev`` into ``test`` - this will verify we can cleanly merge ``sls-dev`` with main
4. Debug if needed. If no issue, delete ``test`` branch
5. Merge ``sls-dev`` into ``main``
6. Run ``git-filter-repo`` to remove the offending files from the commit history: https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository
    - The bulk of the files that need to be filtered are in https://github.com/nasa-jpl/macos/commit/7bd73835eeb15aa6e0b7c6465a00b0b46defa8b5
    - SAB will provide a list of additional files to filter via email
7. Force push the resulting repository back to GitHub
8. Tag https://github.com/nasa-jpl/macos/commit/1a2e723de917431cbc8f555b7175c16eea3e7547 as 3.38.0 and add note to tag that the change in https://github.com/nasa-jpl/macos/commit/708460f669d6739ca3c2d843ec7d411e6e63a68c was technically done in 3.38.0 but couldn't be included here because of merge semantics
9. Tag ``main`` as 4.0.0? (AK note: I think we should wait to tag 4.0.0 until MACOS_resources is merged in)
10. Delete all other branches, leaving only `main`
11. Make new `dev` branch (from `main`)
12. Split out developer files (yes on `dev`, remove from `main`). See DCR 7/22 email or https://github.com/nasa-jpl/macos/blob/sls-dev/DEV_FILES.md
13. Set up branch protection rules so that only project maintainers can merge into `dev` and `main`
14. Make repo public