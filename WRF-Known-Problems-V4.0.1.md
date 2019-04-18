# Bug in RRTMG with o3input=2 option

### Problem
When RRTMG is turned on with CAM ozone as input (o3input=2), the variable ozmixm has 13 elements in time dimension, and monthly ozone data is stored in the 2nd to 13th elements, corresponding to 1-12 month. In the subroutine "ozn_time_int", however, the time dimension for "ozmixm" is not specified accordingly. This causes the interpolation to be off by 1 month, giving an incorrect zero-value.

### Solution
The above problem is corrected in the phys/module_radiation_driver.F file. See [this PR#776](https://github.com/wrf-model/WRF/pull/776) for additional details and specific code modifications. You can also download the corrected file here:[Modified module_radiation_driver.F](http://www2.mmm.ucar.edu/wrf/src/fix/module_radiation_driver_fix_pr776.F.tar)<br>
You will need to place the modified file in your phys/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>

# mismatch_landmask_ivgtyp Error

### Problem
When running real.exe with some datasets (seen often with ERA-interim, but has also been seen with CFSR and GFS), along with the default namelist.input option "surface_input_source = 3", users see the fatal error:<br>
`-------------- FATAL CALLED ---------------`<br>
`FATAL CALLED FROM FILE: LINE: 2963`<br>
`mismatch_landmask_ivgtyp`<br>
`-------------------------------------------`

### Solution
This was a problem that began in V3.8 when the default for surface_input_source was changed from 1 to 3. The file dyn_em/module_initialize_real.F was modified to fix the problem. For detailed information on the problem, fix, and for the specifics of the modified code, see the [GitHub commit here](https://github.com/wrf-model/WRF/commit/b1b0a7e7d36be799781e183f6536021a1f955892). Users can download the corrected file here:[Modified module_initialize_real.F](http://www2.mmm.ucar.edu/wrf/src/fix/module_initialize_real_fix_pr746.F.tar)<br>
You will need to place the modified file in your dyn_em/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>