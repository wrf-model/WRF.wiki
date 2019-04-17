# Bug in RRTMG with o3input=2 option

### Problem
When RRTMG is turned on with CAM ozone as input (o3input=2), the variable ozmixm has 13 elements in time dimension, and monthly ozone data is stored in the 2nd to 13th elements, corresponding to 1-12 month. In the subroutine "ozn_time_int", however, the time dimension for "ozmixm" is not specified accordingly. This causes the interpolation to be off by 1 month, giving an incorrect zero-value.

### Solution
The above problem is corrected in the phys/module_radiation_driver.F file. See [this PR#776](https://github.com/wrf-model/WRF/pull/776) for additional details and specific code modifications. You can also download the corrected file here:[Modified module_radiation_driver.F](http://www2.mmm.ucar.edu/wrf/src/fix/module_radiation_driver_fix_pr776.F.tar)<br>
You will need to place the modified file in your phys/ directory and then recompile the code. There is no need to issue a 'clean -a' or to reconfigure prior to recompiling.<br>