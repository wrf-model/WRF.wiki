# These are the specific instructions for WRF repository administrators to conduct a WRF release.

There are 2 types of releases:
1) Major release (e.g. V4.0, V4.1): These releases include all new/approved development, along with bug fixes.
2) Minor release (e.g., V4.0.1, V4.0.2): These releases ONLY include bug fixes.

## Creating a release branch

1. Create the release branch locally from the correct branch.
> **Major Release**<br>
> The release branch should be branched off of the 'develop' branch and named appropriately (e.g., release-v4.1). Ensure that the develop branch is updated to contain the state of the code intended for release.  <br>
> * Locally, create a release branch from the develop branch
> * * `git checkout -b release-v4.1 wrf-model/WRF/develop`

> **Minor Release**<br>
> The release branch should be branched off of the most recent (or relevant) 'master' branch (which should only contain released/tagged code), and named appropriately (e.g., release-v4.0.1). Ensure that the last update to the master branch was the previous (or relevant) release. <br>
> * Locally, check out the master branch and ensure that the state of the code is from that of the intended tag.
> * * `git checkout -b release-v4.0.1 wrf-model/WRF/master`

2. Update the WRF version number in the inc/version_decl file, and in the top-level README file. Commit these changes as the first commit on the release branch.

3. Push the release branch to wrf-model/WRF.

Once the release branch is created, the only modifications should be bug fixes. Core maintainers can merge approved pull requests to the release branch while the branch is still active.


## Creating the release

When all testing is complete and the release committee agrees, the release can be finalized.

1. Locally merge the release branch into master (fetch to ensure your local repository is up to date).
* * `git checkout master`
* * `git reset --hard wrf-model/WRF/master`
* * `git merge wrf-model/WRF/release-v4.1`

2. Tag the release on master as an annotated tag
* * `git tag -a v4.1`
* The tag annotation should be formatted like WRF Version 4.0.1. Optionally, you can add release notes to the annotation. 

3. Carefully inspect `git log` to make sure the history is as expected. The following example shows that the last release was the v4.0.1 bug fix release:
> `commit f729619f0dac9312d4853b8cc56817c75ad49eba (HEAD -> master, tag: v4.0.1, upstream/release-v4.0.2, upstream/master, release-v4.0.2)`<br>
>`Merge: a41f34e4 07f50a40`<br>
>`Author: Kelly Werner <kkeene@ucar.edu>`<br>
>`Date:   Tue Oct 2 16:17:21 2018 -0600`<br>
><br>
>   ` Merge pull request #651 from wrf-model/release-v4.0.1`<br>
>    <br>
>   ` Finalize WRFV4.0.1 by merging bug fixes from release-v4.0.1 branch onto master. See the annotation of the v4.0.1 tag for full release notes (git show v4.0.1).`<br>

4. Push master and the release tag to wrf-model/WRF
* * `git push wrf-model/WRF master v4.1`

5. Delete release branch
* * `git push wrf-model/WRF :release-v4.1`

6. Merge master into develop
* * `git checkout develop`
* * `git reset --hard wrf-model/WRF/develop`
* * `git merge wrf-model/WRF/master`
* * `git push wrf-model/WRF develop`

7. Draft and save the release description at: https://github.com/wrf-model/WRF/releases



