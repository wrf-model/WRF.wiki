# Agenda

WRF Dev meeting

7 October 2016

**10 AM (mountain), 12 noon (eastern)**

Lilly Room (FL3 3073)


Ready-talk (audio only):

call: 866 740 1260

code: 497 8915


Google hangouts (screen-share and audio):

https://hangouts.google.com/hangouts/_/ucar.edu/wrfdev-kavulich


## Pull requests:

### Kelly

Fixed restart problem for tmn_update option

https://github.com/wrf-model/WRF/pull/4 ([diff](https://github.com/wrf-model/WRF/pull/4/files))

TYPE: bug fix

KEYWORDS: real*8, intel, aer_asy_val, aer_ssa_val, VAR_SSO, topo_wind

SOURCE: Internal

DESCRIPTION OF CHANGES: 
(Bug fix for real*8): In output_wrf.F, aer_asy_val was assigned to aer_asy_opt, and aer_ssa_val was assigned to aer_ssa_opt. Because a "val" is a real value, and an "opt" is an integer, this caused problems (NaN's) with the 64-bit tests. Made the correction.

(VAR_SSO fix): Versions of WPS prior to V3.4 did not include VAR_SSO static data. This is necessary for running the topo_wind option in WRF (also introduced in version 3.4). If someone tries to use this option with a newer version of WRF, but with older WPS files, this causes problems, and we need this to cause a fatal error. Added a state variable to Registry.EM_COMMON called 'got_var_sso' (logical). Added a check in module_initialize_real.F to determine if var_sso is zero anywhere in the domain. If so, we set it to .true. Because we need to use a function in the module_initialize_real.F check that returns an 'OR' logical when looping through multiple processors, in module_dm.F, it was necessary to create a logical function called 'wrf_dm_lor_logical' that takes the input value and gives a return value (in the meantime, went ahead and added a similar function for an 'AND' logical in case it's needed in the future). Finally, added a check in start_em.F to make sure if using the the topo wind option, VARSSO data is available. If not, it calls a fatal error and prints 'topo_wind requires VAR_SSO data'.

LIST OF MODIFIED FILES: 
M share/output_wrf.F
M Registry/Registry.EM_COMMON
M dyn_em/module_initialize_real.F
M dyn_em/start_em.F
M external/RSL_LITE/module_dm.F

TESTS CONDUCTED: Ran a simple test with a real*8 compile to verify this corrects the problem. Ran tests to verify that when using WPS data without VAR_SSO, with the topo_wind option, I get a fatal error specifying the reason. Regression test submitted, and results to come.


## Notes:

- I still expect to have a new version of WTF fairly soon. When it is ready I will send out information in an email.

## [Git command of the week](https://github.com/wrf-model/WRF/wiki/Git-command-of-the-week):

git show [hash]

Shows the log message and the text diff for a given commit.

    >git show e005cab
    commit e005cab00e829f842def74b9f8812b63809e3a02
    Author: kkeene44 <kkeene@ucar.edu>
    Date:   Fri Sep 23 14:16:39 2016 -0600

    Fixed restart problem for tmn_update option

    TYPE: bug fix - posted

    KEYWORDS: tmn_update, restart, Registry, Registry.EM_COMMON, regional climate

    SOURCE: Heimo Truhetz of University of Graz, Austria

    DESCRIPTION OF CHANGES:
    Added a "r" in the registry line for TLAG to add variable to restart files. Since TLAG was left out of the restart file, any restart using the tmn_update option started with 0 K as the lower boundary condition for the land model. When running long simulations (i.e, regional climate runs), this caused the soil temperature to cool gradually, eventually affecting the skin and atmospheric temperature. This change corrects the problem.

    This has been an issue since Version 3.7.

    LIST OF MODIFIED FILES : Registry/Registry.EM_COMMON

    TESTS CONDUCTED : Tests conducted to ensure problem is corrected. Regression test passed.

    diff --git a/Registry/Registry.EM_COMMON b/Registry/Registry.EM_COMMON
    index 1ecc596..710627c 100644
    --- a/Registry/Registry.EM_COMMON
    +++ b/Registry/Registry.EM_COMMON
    @@ -1674,7 +1674,7 @@ state    real  TMN              ij      misc        1         -     i012rhd=(int
     state    real  TYR              ij      misc        1         -     rd=(interp_mask_field:lu_index,iswater)u=(copy_fcnm)     "TYR"        "ANNUAL MEAN SFC TEMPERATURE"           "K"
     state    real  TYRA             ij      misc        1         -     rd=(interp_mask_field:lu_index,iswater)u=(copy_fcnm)     "TYRA"   "ACCUMULATED YEARLY SFC TEMPERATURE FOR CURRENT YEAR"  "K"
     state    real  TDLY             ij      misc        1         -     rd=(interp_mask_field:lu_index,iswater)u=(copy_fcnm)     "TDLY"     "ACCUMULATED DAILY SFC TEMPERATURE FOR CURRENT DAY"  "K"
    -state    real  TLAG             i&j     misc        1         -     d=(interp_mask_field:lu_index,iswater)u=(copy_fcnm)     "TLAG"         "DAILY MEAN SFC TEMPERATURE OF PRIOR DAYS"       "K"
    +state    real  TLAG             i&j     misc        1         -     rd=(interp_mask_field:lu_index,iswater)u=(copy_fcnm)     "TLAG"         "DAILY MEAN SFC TEMPERATURE OF PRIOR DAYS"       "K"
     state    integer NYEAR          -       misc        1         -     r        "NYEAR"                  "ACCUM DAYS IN A YEAR"                         ""
     state    real    NDAY           -       misc        1         -     r        "NDAY"                  "ACCUM TIMESTEPS IN A DAY"                      ""
     state    real  XLAND            ij      misc        1         -     i02rhd=(interp_fcnm_imask)u=(copy_fcnm)       "XLAND"                 "LAND MASK (1 FOR LAND, 2 FOR WATER)"          ""
