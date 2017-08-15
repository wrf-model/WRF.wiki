# Creating and maintaining release branch
## Creating
To create a release branch is simple: simply create a branch named "RELEASE_BRANCH_##", where ## is the version the branch is based off of. For example, the release branch which was eventually released as Version 3.9.1 was created this way:

`git checkout -b RELEASE_BRANCH_39`

## Maintaining

To place commits from the master onto the release branch, use the `git cherry-pick` function (https://git-scm.com/docs/git-cherry-pick). `git cherry-pick` takes a single commit from another branch and applies it to the the current branch, regardless of the shared history between the two branches. This example cherry-pick was to apply the commit [49ec556](https://github.com/wrf-model/WRF/commit/49ec556273e66577b7a1faf502f8469a175f7344) from master to the RELEASE branch:

`> git checkout RELEASE_BRANCH_39`

`> git cherry-pick -x 49ec556 ` The "-x" option appends the message "cherry picked from commit 49ec556..." to the log message when applying it to the current branch

`[RELEASE_BRANCH_39 b52d826] Fix WRFDA 4DVAR compile for PGI 15.1 #265`

` Author: Michael Kavulich <kavulich@ucar.edu>`

` Date: Fri May 26 10:31:51 2017 -0600`

` 1 file changed, 1 insertion(+)`


