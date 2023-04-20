# These are the specific instructions for WRF repository administrators to conduct a WRF release.

There are 2 types of releases:
1) Major release (e.g. V4.0, V4.1): These releases include all new/approved development, along with bug fixes.
2) Minor release (e.g., V4.0.1, V4.0.2): These releases ONLY include bug fixes.

<strong>NOTE: You must have your [SSH key set up on GitHub](https://github.com/wrf-model/WRF/wiki/Setting-up-SSH-Permissions) to be able to proceed.</strong>

## Creating the release

When all testing is complete and the release committee agrees, the release can be finalized.
<br>
<br>


**STEP 1**<br>
Create a pull request to update the top-level README file, and the inc/version_decl file with the correct version and release date. If no one is around to approve this quickly, you will need to modify permissions for the release branch on GitHub. To do so, follow these steps:
* Go to [GitHub.com/wrf-model/WRF](https://github.com/wrf-model/WRF)<br>
* Click on settings -> branches -> 'edit' release-v4*<br>
* Uncheck the box beside "Require a pull request before merging." Nothing else needs to be unchecked.<br>
* Save<br>
* Double-check your modified files, and then you can approve and squash/merge your modifications.
* Go back to [GitHub.com/wrf-model/WRF](https://github.com/wrf-model/WRF) and re-set the release branch permissions. 
* * Check - Require a pull request before merging.
* * Check - Require approvals and set Required number of approvals before merging: 2
* * Check - Dismiss stale pull request approvals when new commits are pushed
* * Save
<br>


**STEP 2**<br>
Go back to your terminal window and clone the main wrf-model/WRF repository as a new directory and then move into that directory.<br>
* `git clone --recurse-submodule https://github.com/wrf-model/WRF.git WRF_RELEASE_PREP`
* `cd WRF_RELEASE_PREP`
<br>


**STEP 3** <br>
Ensure that origin points to the main wrf-model/WRF repository:
* `git remote -v`<br>
<br>You should see (**This is important, or below commands will not work**) <br>
> > **origin   git@github.com:wrf-model/WRF.git (fetch) <br>**
> > **origin   git@github.com:wrf-model/WRF.git (push)**
<br>


**STEP 4** <br> 
Locally merge the release branch into master.
* `git checkout master`
* `git merge --no-ff origin/release-v4.X`<br>
<br>You should then have the option to add a comment, but the default is fine:
> > **Merge remote-tracking branch 'origin/release-vX.x.x**
<br>


**STEP 5** <br>
Tag the release on master as an annotated tag.
* `git tag -a v4.X`<br>
<br>The tag annotation should be in the below format.
> > **WRF Model Version 4.X Release**
<br>


**STEP 6** <br>
Check the log to make sure the history is as expected. The following example shows that the last release was the v4.2.2 bug fix release:
* `git log`
> > **<br>Merge remote-tracking branch 'origin/release-vX.x.x'**
<br>
   

**STEP 7** <br>
Push master (which includes the release tag) to wrf-model/WRF. You must modify permissions for the **master** branch on the GitHub website. To do so, follow the instructions in **step 1** for editing the **master** branch. Then from your local terminal window, issue
* `git push origin master v4.X`
<br>
**Afterward, MAKE SURE TO RESET THE PERMISSIONS, AS IS DESCRIBED IN step 1**
<br><br>


**STEP 8** <br>
Merge master into develop. You will need to modify permissions for the **develop** branch on GitHub. To do so, again follow the instructions in **step 1** for editing the **develop** branch. Then from your local terminal window, issue
* `git checkout develop`
* `git merge --no-ff origin/master`
* `git push origin develop`
<br>
**Afterward, MAKE SURE TO RESET THE PERMISSIONS, AS IS DESCRIBED IN step 1**
<br><br>


**STEP 9** <br>
Create tar files to attach to the release - for the purpose of those without access to git. 
Go up a directory and clone the new master branch to include submodules.
* `cd ..`
* `git clone --recurse-submodule https://github.com/wrf-model/WRF.git WRFVX.X`
* `cd WRFVX.X`
* `rm -rf .git`
* `cd ..`
* `tar -cf vX.X.tar WRFVX.X`
* `zip vX.X.zip vX.X.tar`
* `gzip vX.X.tar`
<br>


**STEP 10** <br>
Go to the [GitHub release page](https://github.com/wrf-model/WRF/releases) to finalize the process.
* Click "Draft a new release" (top right)
* Click "Choose a tag" and choose the tag that was just created vX.X
* For "Release title," enter "WRF Version X.X" or if it's a bug fix release, "WRF Version X.X.X (Bug-fix Release)"
* Add release notes to the "Describe this release." You may have to make formatting modifications to make it look okay - see previous releases (click edit to see how formatting was done for those). _Make sure to include a section at the bottom to tell users which files to download, since GitHub will still create their own files (that will not include NoahMP submodule). _
* Click the box that says "Attach binaries by dropping...." and choose the WRF-X.X.tar and WRF-X.X.tar.gz files (It may be necessary to upload these one at a time). It takes a few minutes to upload both. _It may say the file size is too large, but it will upload it anyway, so this can be ignored._ Note, this will not prevent GitHub from automatically creating its own files, as well. GitHub's files will be called "Source code." No worries - we have a note in the WRF downloads page to instruct users to choose the correct file(s).
* Use the "Preview" tab to ensure the release notes look okay.
* Once satisfied, click "Publish release."
<br>



## After the release is complete, create a new release branch for the next possible release version.
<br>

**STEP 1** <br>
Create the release branch locally from the correct branch.<br><br>

**Major Release**<br>
The release branch should be branched off of the 'develop' branch and named appropriately (e.g., release-v4.1).  <br>
* Locally, create a release branch from the develop branch:
* `git checkout develop`
* `git checkout -b release-v4.X`<br>

**Minor Release**<br>
The release branch should be branched off of the most recent (or relevant) 'master' branch (which should only contain released/tagged code), and named appropriately (e.g., release-v4.0.1). <br>
* Locally, create a release branch from the master branch:
* `git checkout master`<br>
* ensure that the state of the code is from that of the intended tag (e.g., the new release you just created) 
* `git checkout -b release-v4.0.X`<br>
<br>

**STEP 2** <br>
Push the release branch to origin.
* `git push origin release-v4.X`

There is no need to create a PR for the newly-created branch. Once the branch has been pushed to 'origin,' it should be ready to use. Once the release branch is created, the only modifications should be bug fixes. Core maintainers can merge approved pull requests to the release branch while the branch is still active.
<br><br>

## Non-GitHub Updates
* Compile new code on Cheyenne.
* Send a message to wrf-news about release.
* Post a message on forum in Announcement section.

