Right after the transition over to Github, initial testing indicated that there was a problem with WRF-CHEM KPP builds. This is the full account of me making and committing a change to the code to solve that problem.

# Phase 1: Clone the repository, create a branch

The first thing I did was get a fresh copy of the repository with "git clone":

**NOTE: You should `git clone` from your individual fork, not the main repository as was originally shown here. For example, to get my fork I would use the command `git clone https://mkavulich@github.com/mkavulich/WRF`**

    > git clone https://mkavulich@github.com/mkavulich/WRF
    Initialized empty Git repository in /glade/p/work/kavulich/REGTEST/WRF/.git/
    Password:
    remote: Counting objects: 60627, done.
    remote: Compressing objects: 100% (12978/12978), done.
    remote: Total 60627 (delta 46949), reused 60624 (delta 46946), pack-reused 0
    Receiving objects: 100% (60627/60627), 194.36 MiB | 34.70 MiB/s, done.
    Resolving deltas: 100% (46949/46949), done.

I then entered the WRF directory, and created a new branch like so:

    > cd WRF
    > git checkout -b KPP_github_fix
    Switched to a new branch 'KPP_github_fix'

The "`-b`" option for `git checkout` was necessary because the branch did not exist yet. For branches which already exist, this isn't necessary. In fact, the above command is exactly equivalent to the following two commands:

`> git branch KPP_github_fix` (creates the branch)<br>
`> git checkout KPP_github_fix` (checks out the branch)

# Phase 2: Make changes, test changes, commit changes

I suspected that the problem could be fixed with a modification to the KPP build scripts. After rooting around, I made my change to chem/KPP/compile_wkc, and after checking for successful compilation, committed it to my branch

    > git status
    # On branch KPP_github_fix
    # Changed but not updated:
    #   (use "git add <file>..." to update what will be committed)
    #   (use "git checkout -- <file>..." to discard changes in working directory)
    #
    #       modified:   chem/KPP/compile_wkc
    #
    no changes added to commit (use "git add" and/or "git commit -a")

    > git add chem/KPP/compile_wkc
    > git commit -m 'Add "mkdir" command to chem/KPP/compile_wkc script, creating the "chem/KPP/kpp/kpp-2.1/bin/" directory. This should solve the KPP compilation problem on github due to the missing empty directory.'
    [KPP_github_fix dce8ec4] Add "mkdir" command to chem/KPP/compile_wkc script, creating the "chem/KPP/kpp/kpp-2.1/bin/" directory. This should solve the KPP compilation problem on github due to the missing empty directory.
     1 files changed, 1 insertions(+), 0 deletions(-)

# Phase 3: Push changes back to the main repository on Github

Since the problem was solved, there was no need for more commits, and so I pushed my new branch back to the main repository:

    > git push -u origin KPP_github_fix
    Password:                                                   
    Counting objects: 9, done.                                  
    Delta compression using up to 32 threads.                   
    Compressing objects: 100% (5/5), done.                      
    Writing objects: 100% (5/5), 560 bytes, done.               
    Total 5 (delta 4), reused 0 (delta 0)                       
    remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
    To https://mkavulich@github.com/mkavulich/WRF                        
     * [new branch]      KPP_github_fix -> KPP_github_fix                
    Branch KPP_github_fix set up to track remote branch KPP_github_fix from origin.

# Phase 4: Open a pull request!

Everything that I needed to do from the command line was now done. The changes were on a branch in the main repository, so I could now submit a "pull request", which was my official proposal to get those changes back to the master (the main WRF code). ~~I went to the main repository page (https://github.com/wrf-model/WRF) and clicked "Branch:master" just above the repository file/directory list to pull up a list of branches.~~ **For our workflow, you should be working on your fork, so you should go to https://github.com/your_username/WRF.** Using the search box, I narrowed down the selection to find my "KPP_github_fix" branch.

![Select branch from dropdown menu](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/select_branch.png)

After selecting my branch, I can see a similar screen to the main repository page, only this is the page for the branch I just created. One main difference I saw was a notice near the top that "This branch is 1 commit ahead of master." This means that I had made one commit to this branch that was not on the master.

To get this change on the master, I had to open a pull request. There is a prominent button near the branch dropdown menu labelled "New pull request", I clicked that button.

![Open a pull request](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/on_branch.png)

The new pull request page allows me to enter a title and a description. For the title, I entered the brief "Purpose" of the commit, and for the rest of the description I added the rest of the standard log message (Type, Keywords, Source, etc) as we have used in the past for Subversion commit messages.

I also noticed that at the top of the page there was a notice that "These branches can be automatically merged". This indicated that there were no conflicts between my changes and other changes to the master branch since my branch diverged from it. Since there had been no changes to the master since I created my branch, this was obviously going to be the case, but in more complicated commits over a longer period of time this check will be more important.

![Enter the pull request message](http://www2.mmm.ucar.edu/wrf/users/wrfda/images/github/pull_request.png)

Finally, satisfied that my proposal message was complete and descriptive, I clicked "Create pull request". This sent a notification to everyone watching the WRF repository that a pull request had been opened, and they can now view the changes and comment if necessary.