# WRF
- ~~Remove NUP utility~~ [Done](https://github.com/wrf-model/WRF/pull/309)
- ~~Ditch old configure system~~ [Done](https://github.com/wrf-model/WRF/pull/308)
- ~~Ditch MPIV1 support (20 years old!)~~ [Done](https://github.com/wrf-model/WRF/pull/311)
- Ditch old compiler back-compatibility (Fortran 2003 compatibility checks, for example)
   - Perhaps make settable by an environment variable? We want to discourage use of older compilers.
- pgf90/gcc combo. Combining two different compiler types is asking for trouble.
   - Perhaps ditch/combine some other config options as well? Linux options are out of control still
   - Any other ideas? 
     - Pathscale, SGI-MPT
- Remove architecture-specific configure logic
- Allow configure to accept command line arguments and/or environment variables
- DON'T TRY TO FIX PEOPLE'S MISTAKES -Mike
   - For example, do not attempt to find NETCDF if it is not specified; fail instead
- Rename top-level directory to "WRF". Will need corresponding change in WPS for default WRF directory name.
- Allow native support of separate netcdf C and Fortran library locations
- Add an identifying flag value to output files: e.g. wrfout, wrfinput, restart, etc. (see [PR #269](https://github.com/wrf-model/WRF/pull/269))
   - Maybe just restart and boundary files?
- Remove extra time level from restart files (unless NMM needs it? For leapfrog time integration?)

# WRF/WRFDA
- Move update_bc to WRF instead of WRFDA

# WRFDA
- Rename AO, OI to OMA, OMB appropriately
- Make analysis_type = “3D-VAR” into "ASSIMILATION" or something similar...currently you need to use analysis_type = “3D-VAR” even for 4DVAR and hybrid.
- Add headers to columns in statistics and diagnostics files
- Change CV3 scaling factors in namelist to be consistent with other BE options?
- Change "global" and "local" observation categories to less confusing names?
- Rename "parame.in" to "namelist.updatebc"
## Less urgent updates, but still desired:
- Change namelist sections to be descriptive? Would be easy to make a script to convert old namelists too.
- Change OBSPROC's IPROJ to be consistent with WPS