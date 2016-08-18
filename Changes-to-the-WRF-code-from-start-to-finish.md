In my opinion, the easiest way to learn something is just to see it done in the real world. This page will host some neat workflow examples from real-life changes to the code.

# Making a change on a fresh repository clone

Right after the transition over to Github, initial testing indicated that there was a problem with WRF-CHEM KPP builds. This is the full account of me making and committing a change to the code to solve that problem.

## Phase 1: Clone the repository, create a branch

The first thing I did was get a fresh copy of the repository with "git clone":

    > git clone https://mkavulich@github.com/wrf-model/WRF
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

## Phase 2: Make changes, test changes, commit changes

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

## Phase 3: Push changes back to the main repository on Github

Since the problem was solved, there was no need for more commits, and so I pushed my new branch back to the main repository:

    > git push -u origin KPP_github_fix
    Password:                                                   
    Counting objects: 9, done.                                  
    Delta compression using up to 32 threads.                   
    Compressing objects: 100% (5/5), done.                      
    Writing objects: 100% (5/5), 560 bytes, done.               
    Total 5 (delta 4), reused 0 (delta 0)                       
    remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
    To https://mkavulich@github.com/wrf-model/WRF                        
     * [new branch]      KPP_github_fix -> KPP_github_fix                
    Branch KPP_github_fix set up to track remote branch KPP_github_fix from origin.


