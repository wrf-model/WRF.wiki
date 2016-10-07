# Agenda

WRF Dev meeting

23 September 2016

1 PM (mountain), 3 PM (eastern)

Lilly Room (FL3 3073)

Ready-talk (audio only):

call: 866 740 1260

code: 497 8915

**Google hangouts (screen-share and audio):
https://hangouts.google.com/hangouts/_/ucar.edu/wrfdev-kavulich**

A summary of this week's pull requests can be found at the end of this email. Read on for some helpful notes, or skip to the bottom for the proposed changes.

## Notes:

- A new version of WTF will be coming out shortly. When it is ready I will send out information in an email.

- Reminder: if you don't want to receive emails from github about pull requests, you can unsubscribe from automatic emails by going to https://github.com/wrf-model/WRF and clicking the "unwatch" menu in the top-right. Choose the "Unwatch" option: this will let Github only email you about your own pull requests, or if someone requests your input.

- Worried about accidentally merging something to the master that you didn't mean to? Worry no longer! Pull requests on "protected branches" (of which the master is one) now require a review from one other collaborator before the pull request can be merged! This review will be done live at our Friday meetings.

- Our Friday agendas will now include a "Git command of the week" to help everyone learn the myriad different useful functions that git offers. I'll continue this as long as is necessary, and previous weeks will be kept at https://github.com/wrf-model/WRF/wiki/Git-command-of-the-week

## Git command of the week:

git diff --name-status [hash/branch] [hash/branch]

Shows the SVN-style list of changed files between two hashes and/or branches. 
 - If given no arguments, it will return a list of changed files that have NOT been staged for commit
 - If given two arguments, it will show the difference between the FIRST branch/hash given and the second. Note that the order is important: If you do this command with two arguments, it will always compare the second argument to the first argument. So if I have a branch "new_branch" where I added a file "new_file", the command to see the difference between that branch and the master should look like this:

        >git diff --name-status master new_branch
        A       README_NEW

If I do it backwards, it gives a (perhaps) unexpected result:

        >git diff --name-status new_branch master
        D       README_NEW

This is because it always assumes that the second argument is the branch/hash that you're interested in. So compared to that other branch, README_NEW is "deleted" in the master.

- If given one argument, it works exactly like above, and git assumes the second argument is your currently-checked-out code plus all staged changes. So in the above example, if I have staged a file named "README_2" with git add, but have not yet committed it, I will see this:

        >git diff --name-status new_branch
    A       README_2
    D       README_NEW

## Pull requests:

### Kelly
Fixed restart problem for tmn_update option

https://github.com/wrf-model/WRF/pull/4 ([diffs](https://github.com/wrf-model/WRF/pull/4/files))

TYPE: bug fix

KEYWORDS: tmn_update, restart, Registry, Registry.EM_COMMON

SOURCE: Heimo Truhetz of University of Graz, Austria

DESCRIPTION OF CHANGES:

Added a "r" in the registry line for TLAG to add variable to restart files. Since TLAG was left out of the restart file, any restart using the tmn_update option started with 0 K as the lower boundary condition for the land model. This caused the soil temperature to cool gradually, eventually affecting the skin and atmospheric temperature. This change corrects the problem.

LIST OF MODIFIED FILES : Registry/Registry.EM_COMMON

TESTS CONDUCTED : Tests conducted to ensure problem is corrected. WTF passed.


Jamie

New DA capability of QC and obs error modeling for AMSR-2 cloudy radiances

https://github.com/wrf-model/WRF/pull/6 ([diffs](https://github.com/wrf-model/WRF/pull/6/files))

TYPE: new feature

KEYWORDS: WRFDA, AMSR-2, cloudy radiance

SOURCE: Original contribution from Chun Yang of Nanjing University of Information Science & Technology. Largely re-coded by Jamie Bresch of NCAR. Ref: Yang et al. 2016.

DESCRIPTION OF CHANGES:

Added proper quality check procedures and observation error modeling for AMSR-2 cloudy radiances.
The last column of gcom-w-1-amsr2.info contains additional sample obs errors for amsr-2 cloudy radiance.

LIST OF MODIFIED FILES:
    M var/da/da_define_structures/da_define_structures.f90
    M var/da/da_radiance/da_allocate_rad_iv.inc
    M var/da/da_radiance/da_deallocate_radiance.inc
    M var/da/da_radiance/da_get_innov_vector_crtm.inc
    M var/da/da_radiance/da_initialize_rad_iv.inc
    M var/da/da_radiance/da_qc_amsr2.inc
    M var/da/da_radiance/da_radiance_init.inc
    M var/da/da_radiance/module_radiance.f90
    M var/run/radiance_info/gcom-w-1-amsr2.info

TESTS CONDUCTED:
WRFDA regression tests passed.

Add a comment for CRAY ifort stanza and move Fujitsu stanza to the end

https://github.com/wrf-model/WRF/pull/7 ([diffs](https://github.com/wrf-model/WRF/pull/7/files))

TYPE: text only

KEYWORDS: configure_new.defaults

SOURCE: Thomas Schwitalla (University of Hohenheim) + internal

DESCRIPTION OF CHANGES:

(1) add a comment to suggest the inclusion of -fp-model precise for CRAY ifort compilation. By adding "-fp-model precise" to the ifort compiler flags for CRAY XC40, the WRFPLUS check_AD result is satisfactory.
    ad_check: VAL_TL: 0.28529390417423E+12
    ad_check: VAL_AD: 0.28529390417425E+12
The imprecise result is something like 
    ad_check: VAL_TL: 0.29626592914807E+12
    ad_check: VAL_AD: 0.29626592915255E+12

The "-fp-model precise" flag slows down the speed by ~2%.

(2) move the Fujitsu stanza to the end of the list and add back x86_64 to the ARCH title.

LIST OF MODIFIED FILES:

    M arch/configure_new.defaults

TESTS CONDUCTED:

WRFDA regtests passed.
Need to run WTF tests.


Mike

A few Github-specific changes to the repository which should not impact results

https://github.com/wrf-model/WRF/pull/8 ([diffs](https://github.com/wrf-model/WRF/pull/8/files))

TYPE: no impact

KEYWORDS: Github, gitignore, tools

SOURCE: internal

DESCRIPTION OF CHANGES:
Three Github-specific modifications to the repository in this change:

- Adding a top-level .gitignore file
- Adding a new perl script for updating user forks of the repository
- Updating the commit form with the new Github pull request format

LIST OF MODIFIED FILES:
A .gitignore
M tools/commit_form.txt
A tools/update_fork.pl

TESTS CONDUCTED: WTF is pending


# Minutes
**Attending: Jamie, Mike, Dave, Steve, Jimy, Wei**

Pull requests approved: #4, #6, #7, #8

## Commit order:
* Kelly: 1 https://github.com/wrf-model/WRF/pull/4
* Jamie: 2,3 https://github.com/wrf-model/WRF/pull/6 https://github.com/wrf-model/WRF/pull/7
* Mike: 4 https://github.com/wrf-model/WRF/pull/8

## Notes from meeting: 

- A new version of WTF will be coming out soon. When it is ready I will send out information in an email to wrf-developers

- If you don't want to receive emails from github about changes to other peoples' forks, go to https://github.com/settings/repositories (or click your icon in the top right of a Github page and go to "settings" --> "repositories") and click "leave" next to the forks you are not interested in. You can also go to that person's main fork page (for example, mine is https://github.com/mkavulich/WRF) and click "unwatch" in the top right part of the page.

- Learn new git commands with the Git Command of the Week!  https://github.com/wrf-model/WRF/wiki/Git-command-of-the-week
