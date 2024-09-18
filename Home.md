# Delivery System Web Application

## General Github Workflow

### Assigning Tasks

GitHub Issues will be used to track tasks between team members.
Look at the "Issues" tab or the "Pseudo-SCRUM Board" under the "Projects" tab for a list of issues.
Assign yourself to a task and mark it as "in progress" once you start working on it.
Once you're done with a task, mark it as done.

Feel free to create any issues that are missing.


## Git Workflow

### "One Branch, One Feature" Workflow

The main branch should be reserved for finished and tested code.
When assigned to a "feature" issue, create a new branch for that feature.

Once you have cloned the main branch, use the following git command from your IDE's terminal to start working on a new feature:

`git checkout main` // ensure that you are on the main branch

`git pull` // ensure that the main branch is up to date

`git checkout -b <BRANCH_NAME>` // checkout -b creates a new branch, and the branch name should match the feature. `git checkout -b navigation-bar` for example.

<br/>

**While working on your feature:**

`git add .` // adds your updated files to the staging, most IDEs do this automatically.

`git commit -m "<MESSAGE>"` // Your commit message should clearly describe the change you made. `git commit -m "Changed the navigation bar format from scroll menu to vertical sidebar"` for example.

`git push -u origin <BRANCH_NAME>` // Pushes your commit to the branch. `git push -u origin navigation-bar` for example.

Make sure to run the command `git pull origin main` frequently while working on your feature, to stay current with the main branch.


### Pull Requests

Once you have completed a feature, tested the new functionality, and are ready to merge it with the main branch:

`git pull origin main` // Pull any new code from the main branch one last time. Solve any merge conflicts that may occur.

`git add .`

`git commit -m "<FEATURE> pull request ready."`

`git push -u origin <BRANCH_NAME>`

<br/>
In GitHub, do the following steps:

1. On the main page of the main repository, go to the list of branches found above the repo's list of files/folders.

2. Begin a new pull request by clicking on the "New pull request" button next to your branch's name.

3. Include any information and tasks necessary for someone else to test your branch.

4. Assign someone, other than yourself, to review your pull request.

5. Finalize the pull request by clicking the green "Create pull request" button.


### Approve Pull Requests

If you were assigned to a pull request, do the following steps:

1. Select the pull request from the list found in the "Pull requests" tab on GitHub.

2. Check off tasks as you perform them and test the code:
   a. To test the code locally, use the following git commands in your IDE:

     `git checkout main`

     `git pull`

     `git checkout <BRANCH_NAME>`

     `git pull` // shouldn't be necessary, but doesn't hurt.

   b. Test the code.

3. Click the green "Merge pull request" once everything is tested, if this button is grayed out then there are still merge conflicts to resolve. Resolve the conflicts and commit/push the changes to the branch.

4. After the branch is merged, delete the branch.





