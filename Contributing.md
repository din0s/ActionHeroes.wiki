This wiki page will guide you through all steps needed to contribute to this project.

#### Notice

If you don't have write access to this repository, you will need to first fork the project.

You should use your own repository's URL instead of the one that's being used in the examples below.

Also, make sure to add this repository as a remote in order to fetch the changes and rebase on them.

# Setting up your environment
### Download the project to your computer
```sh
$ git clone https://github.com/din0s/ActionHeroes.git
Cloning into 'ActionHeroes'...
$ cd ActionHeroes/
```

### Create a branch for your feature/fix
```sh
$ git checkout -b my-branch
Switched to a new branch 'my-branch'
```

# Development
### Atomic commits
When you're adding new features, keep in mind that your commits should be as much **atomic** as possible.
This means that the changes introduced in one commit should be strictly related to what the commit message claims to be.
You should make sure that you don't add all of your functionality in one single commit but rather split it in smaller chunks of meaningful changes based on the part of the codebase that they touch.
By doing that, if a specific commit is faulty, then we can safely revert it without undoing a big portion of the unrelated changes that would wrongfully be bundled with it.
You can read more about the importance of atomic commits [here](https://www.freshconsulting.com/atomic-commits/).

### Rebasing
Apart from that, a good common practice is to **rebase** your branch often, to make sure that your changes don't go against the development of the master branch.
What rebasing does, is to apply your changes (i.e. commits) on top of the latest commit of the branch you're rebasing to.
This means that your branch, and subsequently your PR, will be able to be merged without any conflicts.
In case that a commit of yours does conflict with one on the branch you're rebasing to, then you have to resolve it by specifying which pieces of code should be kept from the upstream branch and which ones should be kept from yours.
You can only rebase when your working directory doesn't have unstaged and/or uncommitted changes. In other words, you have to either `git stash` your changes or `git commit` them.
```sh
$ git fetch origin master
$ git rebase origin/master
```

When you rebase, git will attempt to _apply your commits_ on top of each commit you've missed from the target branch.
If any conflicts emerge, you will have to manually fix them by editing the source files.
For each conflict, you will see the lines that differ between the two versions and you will have to decide which of them should come from the remote branch, which of them should come from your own branch and which ones need manual intervention, where you may need to rewrite your code to fit along with the existing one.

Once this is done, you will be prompted to stage these changes and then continue with the rebase.
```sh
$ git add .
$ git rebase --continue
```

If, during this process, something goes wrong and your project breaks for whatever reason, you can resort to using `git rebase --abort`, and everything will revert back to how they previously were on your own branch as if you never started the rebase process.

### Stashing/committing
**Stashing** takes all of your changes and *hides them*, reverting back to the state of your previous commit.
```sh
$ git stash       # This will save your current state and go back to the latest commit
$ git stash pop   # This will restore your saved state if there are no conflicts
$ git stash drop  # This will permanently DELETE your saved state
```

**Committing** is more permanent since you are adding your changes to the git history of your branch.
You can commit your changes with the command `git add` followed by the files you want to commit.
Remember that this should be done relatively often, whenever a set of changes can exist and function on its own.
```sh
$ git add .                                    # The dot indicates that we want to add all files changed
$ git status                                   # This command will show you which files are staged for commit
$ git commit -m "Short & descriptive message"  # This is the message that will be shown in the history
```

### Resetting
Should you forget to include something in your previous commit, or if you noticed that there's an issue with it, you can **reset** your git history as long as you haven't pushed it to the remote repository yet.
This way, you can go back to the state you were right before you executed the commit command.
```sh
$ git reset --soft HEAD~1 # This indicates that we want to go back 1 commit, feel free to specify any number you want
                          # If, instead, you use --hard, then the commit will be undone but the changes will be LOST!
```
# Pushing your changes to the remote repository
Since you're now ready to push your changes, you should first *make sure* your branch is up to date with the master branch.
This is done through rebasing, which has been described above, and is very important in order to merge your PR.
If your branch has diverted, which means there are differences between the files you've changed and the ones on the master, then you won't be able to merge at all and someone will have to resolve these **conflicts**!

Usually, you should try to push your commits at the end of your workday, so that everyone can see what you've worked on and, most importantly, you have them backed up online in case something goes wrong with your development machine.
On the same note, a PR should be opened within a few days of you working on a new feature, so that everyone working on the project can know what's going on and possibly give you feedback.
This applies **even if you haven't completed your work yet**!
If you are working on a change for more than a few days, you should still open one and mark it as a Work in Progress (WIP).
```sh
$ git push origin my-branch
``` 

# Opening a Pull Request
Once you've reached this step, you will have to create a **detailed description** of everything you've worked on.
The more in-depth you go, the more you'll help others understand what your changes will bring to the project.
Try to go skim through every line you've changed (GitHub's preview when opening a PR helps with that) and explain what you're trying to accomplish with these changes.

A good PR will include a short text about the **main goal** that you're after, a few **screenshots** of the changes (when applicable), any **known issues** with the implementation and **questions** about points that you may be unsure about.
Also, make sure to mention any possible Issues that the PR is related to, and use a [closing keyword](https://help.github.com/en/enterprise/2.16/user/github/managing-your-work-on-github/closing-issues-using-keywords) to automatically mark them as resolved when the PR gets merged.