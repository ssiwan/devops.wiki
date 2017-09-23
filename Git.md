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

 


# Add the remote, call it "upstream":

git remote add upstream https://github.com/whoever/whatever.git

# Fetch all the branches of that remote into remote-tracking branches,
# such as upstream/master:

git fetch upstream

# Make sure that you're on your master branch:

git checkout master

# Rewrite your master branch so that any commits of yours that
# aren't already in upstream/master are replayed on top of that
# other branch:

git rebase upstream/master