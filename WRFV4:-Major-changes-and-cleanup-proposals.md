# WRF
- Ditch old configure system
- Ditch MPIV1 support (20 years old!)
- Make OpenMPI work by default
- Ditch old compiler back-compatibility (Fortran 2003 compatibility checks, for example)
- pgf90/gcc combo. Combining two different compiler types is asking for trouble.
   - Perhaps ditch/combine some other config options as well? Linux options are out of control still
- Rename top-level directory to "WRF". Will need corresponding change in WPS for default WRF directory name.
- Allow native support of separate netcdf C and Fortran library locations
- Add an identifying flag value to output files: e.g. wrfout, wrfinput, restart, etc. (see [PR #269](https://github.com/wrf-model/WRF/pull/269))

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