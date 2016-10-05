This is a page to keep a list of helpful git commands. Every week that there is a developers meeting, for as long as is sustainable, I'll add another command to this list

# Table of Contents
* **[git diff --name-status](#git-diff---name-status)**
 * To see an SVN-style list of changed files


## git diff --name-status

git diff --name-status [hash/branch] [hash/branch]

Shows the SVN-style list of changed files between two hashes and/or branches.
 - *If given no arguments*, it will return a list of changed files that have NOT been staged for commit
 - *If given two arguments*, it will show the difference between the first branch/hash given and the second. Note that the order is important: If you do this command with two arguments, it will always compare the second argument to the first argument. So if I have a branch "new_branch" where I added a file "new_file", the command to see the difference between that branch and the master should look like this:





        > git diff --name-status master new_branch
        A       README_NEW

If I do it backwards, it gives a (perhaps) unexpected result:

        >git diff --name-status new_branch master
        D       README_NEW

This is because it always assumes that the second argument is the branch/hash that you're interested in. So compared to that other branch, README_NEW is "deleted" in the master.

- *If given one argument*, it works exactly like above, and git assumes the second argument is your currently-checked-out code plus all staged changes. So in the above example, if I have staged a file named "README_2" with git add, but have not yet committed it, I will see this:

        >git diff --name-status new_branch
    A       README_2
    D       README_NEW