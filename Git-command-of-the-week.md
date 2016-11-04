This is a page to keep a list of helpful git commands. Every week that there is a developers meeting, for as long as is sustainable, I'll add another command to this list

# Table of Contents
* **[git commit --amend](#git-commit---amend)**
 * To easily make a change to the last commit
* **[git diff --name-status](#git-diff---name-status)**
 * To see an SVN-style list of changed files
* **[git var -l](#git-var--l)**
 * To see information about the current repository and git settings


## git commit --amend

A common problem in version control is realizing you made a mistake in the last commit. For example, let's say I make a commit to add some new options in var/README.namelist. To do so, I make the changes, use `git add` to stage them, and commit them.

    > vi var/README.namelist
    > git add var/README.namelist
    > git commit
![Editing the commit message in vim](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/commit_message_example.png)

    > git commit
    [fix-some-stuff 53cbf76] Added a few lines for new WRFDA options in var/README.namelist (ep_para_read and rden_bin)
     1 file changed, 2 insertions(+), 2 deletions(-)

However, after I made the commit, I realized I forgot one of the new options. Luckily, with the `git commit --amend` option, there's no need for me to have two commits for the same change! I just edit the file again, stage it again (with `git add`), and use the magic of `git commit --amend` to "amend" my new changes to the previous commit.

    > vi var/README.namelist
    > git add var/README.namelist
    > git commit --amend

By default your original message will appear, but you can edit it! In this case, I'm going to add mention of the new variable that I forgot.

![Editing the original commit message in vim to update it](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/commit_message_amend_example.png)

    > git commit --amend 
    [fix-some-stuff bc35534] Added a few lines for new WRFDA options in var/README.namelist (ep_para_read, rden_bin, and use_4denvar)
     Date: Thu Oct 27 21:12:18 2016 -0600
     1 file changed, 3 insertions(+), 3 deletions(-)

After I save and quit, I will see the updated log message on the screen. When I do a git log, I will see a single commit with both sets of changes I made!

    > git log
    commit bc3553488d0021117f2d1414feafd4ef0529caee
    Author: Michael Kavulich <kavulich@ucar.edu>
    Date:   Thu Oct 27 21:12:18 2016 -0600

        Added a few lines for new WRFDA options in var/README.namelist (ep_para_read, rden_bin, and use_4denvar)

    commit 25c8d802fb7c0d7945aa34c6b56dc72ef290ec24
    Author: smileMchen <chenming@ucar.edu>
    Date:   Fri Oct 21 11:04:33 2016 -0600

        FLG radiation scheme 320 -> 345 K fix (#21)

        Type: Bug fix

        Keywords: FLG radiation scheme

    . . .

This process can also be used to correct a wide variety of other mistakes in your commit! Whether you made an error in the commit message, forgot to add a file, accidentally included changes that shouldn't have been included, committed as the wrong user, etc.: all of these situations can be fixed with `git commit --amend`. And you can amend a commit as many times as you want, so long as you don't make a new, different commit after the old one you want to correct.



## git var -l

List all the git "variables", including information about where your repository came from (origin), who created the clone, what your default editor is, etc.

    > git var -l
    core.trustctime=false
    credential.helper=osxkeychain
    user.name=Michael Kavulich
    user.email=kavulich@ucar.edu
    push.default=simple
    core.repositoryformatversion=0
    core.filemode=true
    core.bare=false
    core.logallrefupdates=true
    core.ignorecase=true
    core.precomposeunicode=true
    remote.origin.url=https://github.com/wrf-model/WRF
    remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
    branch.master.remote=origin
    branch.master.merge=refs/heads/master
    branch.AER-radiation.remote=origin
    branch.AER-radiation.merge=refs/heads/AER-radiation
    GIT_COMMITTER_IDENT=Michael Kavulich <kavulich@ucar.edu> 1476414213 -0600
    GIT_AUTHOR_IDENT=Michael Kavulich <kavulich@ucar.edu> 1476414213 -0600
    GIT_EDITOR=vim
    GIT_PAGER=less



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

