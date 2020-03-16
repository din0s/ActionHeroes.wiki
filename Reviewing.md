This wiki page will guide you through all steps required to review a Pull Request.

## Step 1: Save your current branch's state
When you're working on your own branch, it's possible that you might have some changes that haven't been committed yet.
This can potentially cause issues when you pull the changes from another branch so it's strongly recommended that you always either **stash** or **commit** these changes temporarily. More info on stashing and committing can be found on [this wiki guide](https://github.com/din0s/ActionHeroes/wiki/Contributing#stashingcommitting).

After you've done so, `git status` should show that there's **nothing to commit, working tree clean**.

## Step 2: Fetch the remote branch locally
First of all, you have to update your project with information about the remote branch.
```sh
$ git fetch origin remote-branch
```
This way, git knows about `remote-branch`'s existence along with all of its commits to date.

Now, you're ready to check out as that branch.
```sh
$ git checkout remote-branch
```

If you had never checked out as that branch before, you are good to go.

In any other case, you need to actually bring the remote changes to your local branch.
```
$ git pull --rebase
```
After this, you should be viewing everything according to the latest commit in `remote-branch`!

## Step 3: Review time
This is the part of the process where you actually check if the changes introduced are good to merge.

The most important requirement is to make sure that the app does start up with `npm i && npm start`.

If not, then there's no point to do any further review as something is guaranteed to be broken.

Further than that, some key points that you need to keep in mind during this step are:
1. The new changes are as described and up to your project's standards.
2. The old functionality is not broken because of the new introductions.

When reviewing, you can take notes and let the contributor know of what needs to be done differently.

Don't be afraid to seem picky if you feel that the proposed changes will lead to a better quality overall.

## Step 4: Submit your review
After going through the code and testing the new functionality, you should add your review to the PR.

If you have notices on a specific set of lines of code, you can leave a comment by clicking on the relevant line in order to start a thread with the contributor. You can ask for either changes or more clarifications if something's unclear.

After leaving these line-specific comments, you should also add a comment with a summary if you deem that significant changes need to be done before merging. This is also the time to mark the PR as "approved" or "changes required".
