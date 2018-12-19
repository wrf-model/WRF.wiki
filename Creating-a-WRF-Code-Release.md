# These are the specific instructions for WRF repository administrators to conduct a WRF release.

There are 2 types of releases:
1) Major release (e.g. V4.0, V4.1): These releases include all new/approved development, along with bug fixes.
2) Minor release (e.g., V4.0.1, V4.0.2): These releases ONLY include bug fixes.


## Creating the release

When all testing is complete and the release committee agrees, the release can be finalized.
1. Create a pull request to update the top-level README file, and the inc/version_decl file with the correct version and release date. If no one is around to approve this quickly, you will need to modify permissions for the release branch on GitHub. To do so, follow these steps:
a) go to [GitHub.com/wrf-model/WRF](https://github.com/wrf-model/WRF)<br>
b) click on settings -> branches -> 'edit' release-v4*<br>
c) remove protections from all checked boxes<br>
d) save<br>

Double-check your modified files, and then you can approve and squash/merge your modifications.

2. Go back to your terminal window and clone the main wrf-model/WRF repository as a new directory.
* `git clone git@github.com:wrf-model/WRF.git WRF_RELEASE_PREP`

Ensure that origin points to the main wrf-model/WRF repository:
* `git remote -v`

You should see (**This is important, or below commands will not work**): 
* `origin   git@github.com:wrf-model/WRF.git (fetch)`
* `origin   git@github.com:wrf-model/WRF.git (push)`

2. Locally merge the release branch into master (fetch to ensure your local repository is up to date).
* `git checkout master`
* `git merge --no-ff origin/release-v4.1`

3. Tag the release on master as an annotated tag
* `git tag -a v4.1`<br>
The tag annotation should be in the below format (optionally, you can add release notes to the annotation):<br>

    `Finalize WRFV4.1 by merging bug fixes from release-v4.1 branch onto master.`<br>
    `See the annotation of the v4.1 tag for full release notes (git show v4.1).`<br>

4. Carefully inspect `git log` to make sure the history is as expected. The following example shows that the last release was the v4.0.1 bug fix release:<br>
`commit f729619f0dac9312d4853b8cc56817c75ad49eba (HEAD -> master, tag: v4.0.1, upstream/release-v4.0.2, upstream/master, release-v4.0.2)`<br>
`Merge: a41f34e4 07f50a40`<br>
`Author: Kelly Werner <kkeene@ucar.edu>`<br>
`Date:   Tue Oct 2 16:17:21 2018 -0600`<br>
<br>` Merge pull request #651 from wrf-model/release-v4.0.1`<br>
    <br>` Finalize WRFV4.0.1 by merging bug fixes from release-v4.0.1 branch onto master. See the annotation of the v4.0.1 tag for full release notes (git show v4.0.1).`<br>

5. Push master (which includes the release tag) to wrf-model/WRF. You will need to modify permissions for the master branch on GitHub. To do so, follow these steps:
a) go to [GitHub.com/wrf-model/WRF](https://github.com/wrf-model/WRF)<br>
b) click on settings -> branches -> 'edit' master<br>
c) remove protections from all checked boxes<br>
d) save<br>
* `git push origin master v4.1`

7. Merge master into develop. You will need to modify permissions for the develop branch on GitHub. To do so, follow these steps:<br>
* go to [GitHub.com/wrf-model/WRF](https://github.com/wrf-model/WRF)<br>
* click on settings -> branches -> 'edit' develop<br>
* remove protections from all checked boxes<br>
* save<br>
* `git checkout develop`
* `git merge --no-ff origin/master`
* `git push origin develop`

8. Draft and save the release description at: <a href="https://github.com/wrf-model/WRF/releases" target="_blank">https://github.com/wrf-model/WRF/releases</a>.

9. Change permissions back to 'protected' for master and develop.
* go to [GitHub.com/wrf-model/WRF](https://github.com/wrf-model/WRF)<br>
* click on settings -> branches -> 'edit' develop<br>
* Click (to turn on) the following boxes:<br>
* * Require pull request reviews before merging
* * Include administrators
* * Restrict who can push to matching branches<br>
* save

## Creating a release branch

1. Clone the main wrf-model/WRF repository. Even if you already have a clone of this, for the purpose of cleanliness, consistency, and completeness, re-clone it to a new directory (you can delete after the release is finalized). Here we have named our new directory 'WRF_RELEASE_BRANCH' but you can name this whatever you'd like.
*  `git clone git@github.com:wrf-model/WRF.git WRF_RELEASE_BRANCH`

<strong>NOTE:</strong>If you don't have your ssh keys set up for GitHub, you will need to use this syntax:
*  `git clone https://github.com:/wrf-model/WRF.git WRF_RELEASE_BRANCH`

Inside your new clone, origin should point to the wrf-model/WRF top-level repository, but check just to make sure:
* `git remote -v`

You should see: 
* `origin   git@github.com:wrf-model/WRF.git (fetch)`
* `origin   git@github.com:wrf-model/WRF.git (push)`

2. Create the release branch locally from the correct branch.<br><br>
**Major Release**<br>
The release branch should be branched off of the 'develop' branch and named appropriately (e.g., release-v4.1). Ensure that you are starting from the develop branch and that the develop branch is updated to contain the state of the code intended for release.   <br>
* Locally, create a release branch from the develop branch:
* `git checkout develop`
* `git checkout -b release-v4.1`<br><br>
**Minor Release**<br>
The release branch should be branched off of the most recent (or relevant) 'master' branch (which should only contain released/tagged code), and named appropriately (e.g., release-v4.0.1). Ensure that the last update to the master branch was the previous (or relevant) release. <br>
* Locally, you should already be on the master branch (use `git branch` to determine). If not, check out the master branch and ensure that the state of the code is from that of the intended tag, and then create a release branch from the master branch:
* `git checkout master`
* `git checkout -b release-v4.0.1`<br>

3. Update the WRF version number in the inc/version_decl file, and in the top-level README file. Commit these changes as the first commit on the release branch.

4. Push the release branch to wrf-model/WRF.

Once the release branch is created, the only modifications should be bug fixes. Core maintainers can merge approved pull requests to the release branch while the branch is still active.

