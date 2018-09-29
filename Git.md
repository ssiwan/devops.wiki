# ****Git****
* git clone git@github.com:vinsjlajflaj
* git init starts repository
* git status (Shows uncommitted files)
* git add (adds files eg:2.yml)
* git commit -m "yr comment" file (before you push global name has to be defined)
* git commit -m "all updates" . (commits all the files) 
* git add . (adds everything eg:2.yml)
* git commit -a "all updates"
* git add 2.yml (adds new file eg:2.yml)
* git commit -m "committed 2.yml" 2.yml then
* git push (to push to git)
* git checkout -b branch_test (create new branch)
* git push origin branch_test (to merge any branch first checkout the main branch(master branch"git checkout master"),then do "git merge branch_test")

Note: Generate a key pair and copy the public key to Setting|ssh and gpg keys|

Create branch
git checkout -b branchtest

# Dealing with changes after clone by team member:
If someone pushed new commits between your last git fetch and git push. In this case you need to repeat your steps and rebase my_feature_branch one more time.

* git fetch
* git rebase origin/cocina-training
* git push origin cocina-training

 


In your local clone of your forked repository, you can add the original GitHub repository as a "remote". ("Remotes" are like nicknames for the URLs of repositories - origin is one, for example.) Then you can fetch all the branches from that upstream repository, and rebase your work to continue working on the upstream version. In terms of commands that might look like:
Add the remote, call it "upstream":

git remote add upstream https://github.com/whoever/whatever.git

Fetch all the branches of that remote into remote-tracking branches,
such as upstream/master:

git fetch upstream

 Make sure that you're on your master branch:

git checkout master

 Rewrite your master branch so that any commits of yours that# aren't already in upstream/master are replayed on top of that
other branch:

git rebase upstream/master
If you don't want to rewrite the history of your master branch, (for example because other people may have cloned it) then you should replace the last command with git merge upstream/master. However, for making further pull requests that are as clean as possible, it's probably better to rebase.

If you've rebased your branch onto upstream/master you may need to force the push in order to push it to your own forked repository on GitHub. You'd do that with:

git push -f origin master
You only need to use the -f the first time after you've rebased.



## **Keeping forked repo up-to-date**
**1. Clone your fork:**
* git clone git@github.com:YOUR-USERNAME/YOUR-FORKED-REPO.git
**2. Add remote from original repository in your forked repository:**
* cd into/cloned/fork-repo
* git remote add upstream git://github.com/ORIGINAL-DEV-USERNAME/REPO-YOU-FORKED-FROM.git
* git fetch upstream
**3. Updating your fork from original repo to keep up with their changes:**
* git pull upstream master


## **Keeping your fork up-to-date**
In your local clone of your forked repository, you can add the original GitHub repository as a "remote". ("Remotes" are like nicknames for the URLs of repositories - origin is one, for example.) Then you can fetch all the branches from that upstream repository, and rebase your work to continue working on the upstream version. In terms of commands that might look like:

Add the remote, call it "upstream":

**git remote add upstream https://github.com/whoever/whatever.git**

Fetch all the branches of that remote into remote-tracking branches, such as upstream/master:

**git fetch upstream**

Make sure that you're on your master branch:

**git checkout master**

Rewrite your master branch so that any commits of yours that
aren't already in upstream/master are replayed on top of that
other branch:

**git rebase upstream/master**
If you don't want to rewrite the history of your master branch, (for example because other people may have cloned it) then you should replace the last command with git merge upstream/master. However, for making further pull requests that are as clean as possible, it's probably better to rebase.

If you've rebased your branch onto upstream/master you may need to force the push in order to push it to your own forked repository on GitHub. You'd do that with:

**git push -f origin master**
You only need to use the -f the first time after you've rebased.



## Gage
git remote -v
git remote remove origin
git add git remote add origin git@github.com:CA-CODE-Works/odiopenshift.git






#### Syncing a fork
###The Setup
Before you can sync, you need to add a remote that points to the upstream repository. You may have done this when you originally forked.

Tip: Syncing your fork only updates your local copy of the repository; it does not update your repository on GitHub.

$ git remote -v
# List the current remotes
origin  https://github.com/user/repo.git (fetch)
origin  https://github.com/user/repo.git (push)

$ git remote add upstream https://github.com/otheruser/repo.git
# Set a new remote

$ git remote -v
# Verify new remote
origin    https://github.com/user/repo.git (fetch)
origin    https://github.com/user/repo.git (push)
upstream  https://github.com/otheruser/repo.git (fetch)
upstream  https://github.com/otheruser/repo.git (push)
Syncing
There are two steps required to sync your repository with the upstream: first you must fetch from the remote, then you must merge the desired branch into your local branch.

##Fetching
Fetching from the remote repository will bring in its branches and their respective commits. These are stored in your local repository under special branches.

$ git fetch upstream
# Grab the upstream remote's branches
remote: Counting objects: 75, done.
remote: Compressing objects: 100% (53/53), done.
remote: Total 62 (delta 27), reused 44 (delta 9)
Unpacking objects: 100% (62/62), done.
From https://github.com/otheruser/repo
 * [new branch]      master     -> upstream/master
We now have the upstream's master branch stored in a local branch, upstream/master

$ git branch -va
# List all local and remote-tracking branches
* master                  a422352 My local commit
  remotes/origin/HEAD     -> origin/master
  remotes/origin/master   a422352 My local commit
  remotes/upstream/master 5fdff0f Some upstream commit
## Merging
Now that we have fetched the upstream repository, we want to merge its changes into our local branch. This will bring that branch into sync with the upstream, without losing our local changes.

$ git checkout master
# Check out our local master branch
Switched to branch 'master'

$ git merge upstream/master
# Merge upstream's master into our own
Updating a422352..5fdff0f
Fast-forward
 README                    |    9 -------
 README.md                 |    7 ++++++
 2 files changed, 7 insertions(+), 9 deletions(-)
 delete mode 100644 README
 create mode 100644 README.md
If your local branch didn't have any unique commits, git will instead perform a "fast-forward":

$ git merge upstream/master
Updating 34e91da..16c56ad
Fast-forward
 README.md                 |    5 +++--
 1 file changed, 3 insertions(+), 2 deletions(-)
Tip: If you want to update your repository on GitHub, follow the instructions here
