### The updated YSU orographical gravity wave drag issue
* If one didn't use updated gwdo input from WPS 4.7, then the gwdo stresses are zero. See this PR
  (https://github.com/NCAR/MMM-physics/pull/20) for a fix. However it is recommended to update
  input fields through updated WPS 4.7.
* The updated scheme has an option to turn on non-hydrostatic effect (gwd_if_nonhyd in &dynamics)
  and this code has a bug. So if using this scheme, please set gwd_if_nonhyd = .false. for now.

### The updated ShinHong PBL scheme
* The updated ShinHong PBL scheme combines YSU and ShinHong PBLs into one. The ysu_topdown_pblmix is
  now shinhong_scu_mixing in this version. This option works with the YSU, or shinhong_nonlocal_flux = .false.,
  but not with ShinHong, or shinhong_nonlocal_flux = .true. which is the default in 4.8.

### NoahMP opt_runsrf = 5 option
* When using NoahMP and opt_runsrf = 5, the model will not restart correctly. An abort is likely.
