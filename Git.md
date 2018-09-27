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



**Gage
git remote -v
git remote remove origin
git add git remote add origin git@github.com:CA-CODE-Works/odiopenshift.git

