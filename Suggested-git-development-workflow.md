# **Summary steps:**

**1\. Sync to the main branch**

**2\. Create a dedicated feature branch**

**3\. Develop and commit changes**

-   Make as many commits as you like
-   Remember to squash commits in your pull request later

**4\. Keep the feature branch updated**

**5\. Push and open a Pull Request**

-   Remember to "squash and merge"
-   This prevents our internal incremental work from filling up the public facing repo

**6\. Review the changes with the team**

**7\. Merge and Clean Up**


# **Detailed steps**

**1\. Sync to the main branch**

Always start by pulling the latest changes from the shared repository to prevent stale baselines.

> git checkout main

> git pull origin main

**2\. Create a dedicated feature branch**

Initiate a short-lived branch using a clear, descriptive naming convention. (e.g. feature/, bugfix/, or issue_XXX/ followed by a ticket number or brief description

> git checkout -b feature

**3\. Develop and commit changes**

Work on your code inside this isolated sandbox. Make small, logical commits with clear messages. Make as many as you like for your own benefit.  (The commit changes will be squashed when merged)

> git add .

> git commit -m "Insert descriptive message of changes"

**4\. Keep the feature branch updated**

If your teammates merge other code into main while you work, pull those updates into your branch to catch integration bugs early. 

> git fetch origin

> git rebase origin/main

**5\. Push and open a Pull Request**

Push your branch to the remote server to share your progress and initiate a peer review. 

> git push origin feature

Open [GitHub/macos](https://github.com/nasa-jpl/macos) to create a Pull Request. 

Key:  Select **"Squash and merge"**.  **Type a clean, consolidated commit message.  **Click **"Confirm squash and merge"**

**6\. Review the changes with the team**

Setup a code review.

-   If it is a big feature developed, schedule a quick team meeting for a code review. 
-   If it is smaller or a bug fix, email the team and assign someone on the team to approve the code change

**7\. Merge and Clean Up**

Once code reviews pass and automated checks succeed, merge the branch into main. Delete the local and remote feature branch immediately after to avoid clutter.

> git checkout main

> git pull origin main

> git branch -d feature