This page is a rough sketch for users not familiar with [Git](https://git-scm.com/) to guide them through the steps required to propose new changes. If you use Windows, you can use [Sourcetree](https://www.sourcetreeapp.com/) to make it easier to create and manage changes through an intuitive UI.

To push new changes, you will need to sign into your GitHub account and fork the `Worldshifters.Open` repository:
![](https://i.ibb.co/4KgQpC3/Capture.png)

## Creating a pull request

After forking and cloning your forked `Worldshifters.Open` repository with `git clone https://github.com/MyGithubAccountName/Worldshifters.Open.git` or your favourite Git client, create and push your changes.

### Using a Git Client (Sourcetree)

Check the detailed [step-by-step](https://confluence.atlassian.com/get-started-with-sourcetree/commit-and-push-a-change-git-847359114.html) Sourcetree instructions.

### The "hard way": Git CLI 

After making your changes in a branch named `MyBranchWithMyChanges`, add your changes with `git add -u` and create a new commit with `git commit`.
In order to create a new pull request with your changes, you will first need to push your changes in your remote repository. Let's say you forked `Worldshifters.Open` in a remote repository named `MyRemoteRepositoryName`. To push the changes, run the command `git push MyRemoteRepositoryName MyBranchWithMyChanges`.

Then navigate to `https://github.com/MyGithubAccountName/Worldshifters.Open/pulls` to create a new pull request with the change you just pushed:
![](https://i.ibb.co/KL23bbZ/Capture.png)
On the left side, the source `Worldshifters.Open` repository. Pull requests must be pushed against the `master` branch. On the right side, make sure to select the branch `MyBranchWithMyChanges` from your forked repository, and click on the "Create pull request" button. After reviewing the changes, if the repository owners are happy with them, they will be merged and integrated in the production build. That's it!

## Users with multiple accounts

If you use multiple accounts on same computer and need to switch to a different account — so that your changes are attributed to the correct account, it is easier to reset your credentials with the git command `git config --local credential.helper ""`.
After doing so, update your git config settings to sign your changes with your account credentials:
```
git config user.name MyGithubAccountName
git config user.email my-github-email@domain.extension
```
The following command allows you to update the author and committer name
git commit --amend --reset-author

## Other useful links

https://help.github.com/en/articles/creating-a-pull-request

https://help.github.com/en/articles/creating-a-pull-request-from-a-fork