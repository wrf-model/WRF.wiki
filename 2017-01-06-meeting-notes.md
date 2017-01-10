#Pull requests:

##Approved:
 - Moist potential temperature lateral boundary fixes: use_theta_m=1 [#53](https://github.com/wrf-model/WRF/pull/53)
 - ARW Trajectory Diagnostics [#84](https://github.com/wrf-model/WRF/pull/84)
 - WRFDA bug fix for calculating radar equivalent reflectivity factor from model hydrometeors [#95](https://github.com/wrf-model/WRF/pull/95)
 - Modifications to allow urban options to run with Noah-MP [#96](https://github.com/wrf-model/WRF/pull/96)
 - Modifications to use crop-related input data in existing Noah-MP crop module [#98](https://github.com/wrf-model/WRF/pull/98)
 - Update with the latest hydro code. [#100](https://github.com/wrf-model/WRF/pull/100)
 - Modifications to use groundwater input data in existing Noah-MP groundwater module [#101](https://github.com/wrf-model/WRF/pull/101)
 - Move physics tendency decoupling to after RK loops and before microphysics call [#103](https://github.com/wrf-model/WRF/pull/103)
 - Hybrid vertical coordinate [#104](https://github.com/wrf-model/WRF/pull/104) 🎉🎉

##Conditionally approved:
 - RASM Diagnostics [#62](https://github.com/wrf-model/WRF/pull/62)
   - Needs merge conflict resolution
   - Update commit message
   - Update README file for current namelist setup
 - HWRF surface layer and ocean coupling updates [#74](https://github.com/wrf-model/WRF/pull/74) 
    - Contingent on WTF passing
 - HWRF miscellaneous updates [#75](https://github.com/wrf-model/WRF/pull/75) 
    - Contingent on WTF passing
 - Coupled WSM6 microphysics with MOZART gas wet scavenging [#83](https://github.com/wrf-model/WRF/pull/83)
    - Remove comments around changed code
 - RUC LSM: stochastic and development for improved performance in operational RAP and HRRR [#97](https://github.com/wrf-model/WRF/pull/97)
    - Waiting on a final bug fix from Wei Wang, Joe will commit this
    - Mike Kavulich will refactor history of the branch to resolve "merge conflict"
 - GF scheme update #102
    - Need to rename "module_cugf_wrfdrv" to "module_cu_gf_wrfdrv"


#Some notes on changes before the release:

- For [PR #96](https://github.com/wrf-model/WRF/pull/96), Review README file to make sure urban section is updated for new changes.

- For [PR #97](https://github.com/wrf-model/WRF/pull/97), investigate the difference between ACRUNOFF and existing runoff variables. Also, ACRUNOFF should be put in a package.

- For [PR #98](https://github.com/wrf-model/WRF/pull/98), README for crop functionality?

- For [PR #103](https://github.com/wrf-model/WRF/pull/103), document that the output tendencies are now decoupled

- For [PR #104](https://github.com/wrf-model/WRF/pull/104): 
 - set default ETAC to "0.2" or "0.0" or something
 - fix build rules for shorter compile times
 - add metadata (HYBRID_OPT) to output

#Future notes:

We will probably meet next week to discuss one more addition and any bug fixes that result from this flurry of commits. On Friday the 13th.  🎉🎉