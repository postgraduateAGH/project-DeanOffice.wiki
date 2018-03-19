# Workflow
### Notes:
* We agreed to use the baseLogic branch for the initial version of the application. Commit your changes to that branch for all current tasks.

## Preparing the Environment
1. Fork this repo to your own github. <br>(Go to [https://github.com/MWO-team2/Dziekanat](https://github.com/MWO-team2/Dziekanat) and in the upper-right corner click *Fork*.)
2. Clone your fork to your own computer and start git bash in the repo's location.
3. Add the main repo as upstream by entering the command: 
`git remote add upstream https://github.com/MWO-team2/Dziekanat.git`

## Working on a task
### Prerequisites:
* You should have a task assigned to you on Trello (or, if not, assign one to yourself). Move the task to the *Ongoing* column.
<br>Trello board: https://trello.com/b/FZpmv75L/group2
* Create an issue for your task on Github.<br>
Go to [https://github.com/MWO-team2/Dziekanat/issues](https://github.com/MWO-team2/Dziekanat/issues, and click *New issue*. Use the *baseFeature* label.

### Procedure:
1. On your disk, in your local fork's clone directory, open the git bash console.
2. Switch to the *baseLogic* branch, and perform a git pull to ensure you have the most current version of the code. Enter the following commands:<br>
* `git checkout baseLogic`
* `git pull upstream`
3. Create a local branch to work on your issue. <br>Enter `git branch *branch name here*`, for example `git branch -d tempBranch`
4. Create the necessary Java code.
5. Commit your work to the branch you created.
6. Rebase your branch with the *baseLogic* branch to prevent merge conflicts. Enter: `git pull --rebase upstream *your-branch-name-here*`, for example `git pull --rebase upstream tempBranch`
7. Commit everything again.
8. Push the commit to your fork.
9. Create a pull request to include your changes into the *baseLogic* branch in the main repo:<br>
&nbsp;&nbsp;&nbsp;&nbsp; 1. Go to your fork's Github, click *Pull requests* -> *Create pull request*.<br>
&nbsp;&nbsp;&nbsp;&nbsp; 2. Link the issue for that task in the description. Add the whole team as reviewers. <br>Example:
![](https://i.imgur.com/5rQPpp7.png)
