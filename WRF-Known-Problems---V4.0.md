# Newer GNU Internal Compiler Error with Bounds Checking 
(Posted June 8, 2018)

### Problem
Starting with GNU/6.4.0 and continuing through (at least) GNU/7.2.0, the fast RRTMG scheme is not able to compile when using the "-D" option on the configure command. 

`./configure -D `

Below is the message users will see after the build:

`module_ra_rrtmg_swf.f90:5612:0:`<br>
<br>
      `use rrsw_kg21_f, only : kao, kbo, selfrefo, forrefo, sfluxrefo, &`<br>
<br>
`internal compiler error: in gfc_trans_use_stmts, at fortran/trans-decl.c:4920`<br>
<br>
`module_ra_rrtmg_swf.f90:5612:0: internal compiler error: Abort trap: 6 gfortran: internal compiler error: Abort trap: 6 (program f951)`

### Solution
Currently, the solution is to remove the offending code (RRTMG fast for longwave and shortwave). After the user constructs the configure.wrf file (after the configure step, and before the compile step), the configure.wrf file is edited. Remove this line:

`-DBUILD_RRTMG_FAST=1 \ `

Then the code may be built as usual. Note that in this condition, the WRF code may not be used to run either of the fast RRTMG schemes.
<br><br><br>

# Incorrect Pressure with use_theta_m = 1 
(Posted Aug 14, 2018)

### Problem
There is a known error in the wrf.exe program, noticeable in the pressure field, related to the usage of the moist potential temperature option (use_theta_m=1). In the WRF/dyn_em/start_em.F file, near line 782, the original code ALWAYS includes the scale factor of 1+Rv/Rd*Qv for the potential temperature. In the case that the incoming potential temperature variable is already moist theta (i.e., the user has set use_theta_m=1, which is now the default), then this is a repeated scaling.

### Solution
Download this [modified start_em.F](http://www2.mmm.ucar.edu/wrf/src/fix/start_em.F_theta_m_pressure_fix.tar) file. Unpack it in the WRF/dyn_em/ directory and then recompile the code. Since there is no change to the registry, it is not necessary to clean or reconfigure. Simply recompile.


# Problem with half versus full 1d coefficients for hybrid vertical coordinate
(Posted April 17, 2019)

### Problem
Beginning with the original implementation of the hybrid vertical coordinate (v3.9), there are several locations in the small_step routine where the "mu" array with the "t_2" field was incorrectly assigned to full levels.
The differences one may see are typical of a small perturbation in an initial condition. The differences do not look unphysical.

### Solution
In three statements where the half-level t_2 array is used, the half-level c1h and c2h 1d arrays replace the incorrect full-level 1d arrays c1f and c2f to correct the problem. See the [GitHub commit here](https://github.com/wrf-model/WRF/commit/50722a68ec989321d6aee1e419c0cb1678faa565) for more explanation, and specifics of the file modifications. You can also download the modified file here: [Modified module_small_step_em.F](http://www2.mmm.ucar.edu/wrf/src/fix/module_small_step_em_fix_pr620.F.tar)<br>
You will need to place the modified file in your dyn_em/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>
This same functionality of modification for v4.0 would need to go into v3.9, v3.9.1, and
v3.9.1.1. 

# Problem with pressure field when 'use_theta_m' is turned on (set to 1, which is the default)

### Problem
Upon initialization of WRF, there is an initial error in pressure that is introduced - 3000 Pa. The imbalance quickly decays, but the perturbations are enough to change the larger scale solution, which leads to pressure differences around 3000 Pa.

### Solution
An if-test is introduced in the dyn_em/start_em.F file. The if-test is based on the namelist option use_theta_m, and tests whether or not to assign the factor qvf as either 1 or ( 1 + Rv/Rd Qv ). For more explicit details and specifics of the code modifications, see the [GitHub commit here](https://github.com/wrf-model/WRF/commit/4ce90fc5589dc8832644677de9e25ac82a93e2b2). You can also download the modified file here: [Modified start_em.F](http://www2.mmm.ucar.edu/wrf/src/fix/start_em_fix_pr621.F.tar)<br>
You will need to place the modified file in your dyn_em/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>

# Bug in RRTMG with o3input=2 option

### Problem
When RRTMG is turned on with CAM ozone as input (o3input=2), the variable ozmixm has 13 elements in time dimension, and monthly ozone data is stored in the 2nd to 13th elements, corresponding to 1-12 month. In the subroutine "ozn_time_int", however, the time dimension for "ozmixm" is not specified accordingly. This causes the interpolation to be off by 1 month, giving an incorrect zero-value.

### Solution
The above problem is corrected in the phys/module_radiation_driver.F file. See the [GitHub commit here](https://github.com/wrf-model/WRF/commit/214e3606bacf61e59245e469c9e83efcfff3ef11) for additional details and specific code modifications. You can also download the corrected file here: [Modified module_radiation_driver.F](http://www2.mmm.ucar.edu/wrf/src/fix/module_radiation_driver_fix_pr776.F.tar)<br>
You will need to place the modified file in your phys/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>

# mismatch_landmask_ivgtyp Error

### Problem
When running real.exe with some datasets (seen often with ERA-interim, but has also been seen with CFSR and GFS), along with the default namelist.input option "surface_input_source = 3", users see the fatal error:<br>
`-------------- FATAL CALLED ---------------`<br>
`FATAL CALLED FROM FILE: LINE: 2963`<br>
`mismatch_landmask_ivgtyp`<br>
`-------------------------------------------`

### Solution
This was a problem that began in V3.8 when the default for surface_input_source was changed from 1 to 3. The file dyn_em/module_initialize_real.F was modified to fix the problem. For detailed information on the problem, fix, and for the specifics of the modified code, see the [GitHub commit here](https://github.com/wrf-model/WRF/commit/b1b0a7e7d36be799781e183f6536021a1f955892). Users can download the corrected file here: [Modified module_initialize_real.F](http://www2.mmm.ucar.edu/wrf/src/fix/module_initialize_real_fix_pr746.tar)<br>
You will need to place the modified file in your dyn_em/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>

# Problem with Noah-MP with no urban option turned on
  
### Problem
When running Noah-MP with no urban scheme (bulk method), the roughness length in urban areas
used a bare soil value. This resulted in a high temperature, high wind speed, and low sensible heat
flux over cities.

### Solution
A correction is made to the phys/module_sf_noahmplsm.F file to use z0 from the Noah-MP look-up table. See the [GitHub commit here](https://github.com/wrf-model/WRF/commit/1336d1d57e3e3f55664ea6f2eabeb7639a5fb231) for additional details and specifics on the code modification. Users can download the corrected file here:[Modified module_sf_noahmplsm.F](http://www2.mmm.ucar.edu/wrf/src/fix/module_sf_noahmplsm_fix_v40_pr827.tar)<br>
You will need to place the modified file in your dyn_em/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>

# "Ran out of valid boundary conditions in file wrfbdy_d01" infinite loop

### Problem
If a user tried to start a simulation after the last LBC valid period, the WRF model would get into an infinite loop and print out repeated statements:<br>
`THIS TIME 2000-01-24_18:00:00, NEXT TIME 2000-01-25_00:00:00`<br>
`d01 2000-01-25_06:00:00  Input data is acceptable to use: wrfbdy_d01`<br>
           `2  input_wrf: wrf_get_next_time current_date: 2000-01-24_18:00:00 Status =           -4`<br>
`d01 2000-01-25_06:00:00  ---- ERROR: Ran out of valid boundary conditions in file wrfbdy_d01`<br>

### Solution
The file share/input_wrf.F has been modified to resolve the problem.  See the [GitHub PR](https://github.com/wrf-model/WRF/pull/875) for additional details and specifics on the code modification. Users can download the corrected file here:[Modified input_wrf.F](http://www2.mmm.ucar.edu/wrf/src/fix/input_wrf_fix_v40_pr875.tar)<br>
You will need to place the modified file in your share/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>