WRF Model Version 4.1-alpha (pre-release): UPDATES

The WRF Model has been updated to Version 4.1-alpha on February 15, 2019. This is a pre-release version for testing purposes in preparation for the final V4.1 release and should not be used for actual research/forecasting applications. We encourage users to participate in testing out various applications and to provide feedback here:
https://github.com/wrf-model/WRF/issues/783

The WRF Pre-Processing System (WPS) has been updated to Version 4.1-alpha.

Acknowledgements: We would like to thank A.-J. Deng (Penn State U.), John Henderson and Mike Iacono (AER Inc.), Patrick Hawbecker (National Renewable Energy Laboratory), HWRF team at (NCEP-EMC), Xiaoyu Xu (Inst. Of Urban Meteorology, China), Patrick Campbell, Jonathan Pleim, Limei Ran, and Robert Gilliam (US Environmental Protection Agency), Toshi Matsui and Carlos Cruz (NASA-GSFC), Jeremiah Johnson and Bart Brashers (Ramboll), Yuanbing Wang (Nanjing U. of Information Science & Technology, China), Tanya Smirnova (NOAA-ESRL-GSD), Kevin Thomas (U. of Oklahoma-CAPS), Siou-Ying Jiang (Central Weather Bureau, Taiwan), Hamada S. Bad (Johns Hopkins U.), and Anders Jensen, Michael Barlage, and Jamie Bresch (NCAR) for their contributions to this release.

# New in Version 4.1:

## Physics
### Microphysics
* The newly added Jensen Ice-Spheroids Habit Model with Aspect-ratio Evolution (ISHMAEL) microphysics (mp_physics = 55). Jensen, A.A., J.Y. Harrington, H. Morrison, and J.A. Milbrandt, 2017: Predicting Ice Shape Evolution in a Bulk Microphysics Model. J. Atmos. Sci., 74, 2081–2104,https://doi.org/10.1175/JAS-D-16-0350.1 
* This is a new double-moment microphysics with hail as a new prognostic variable. The added hail category helps to reduce the widespread light precipitation (by reducing the formation of graupel) and enhance the heavy precipitation. Both aspects are viewed as improvement over the WDM6 scheme. (Thanks to Sooya Bae and Songyou Hong of KIAPS, Korea.).
* This is a new microphysics with hail as a new prognostic variable. The added hail category helps to reduce the light precipitation (by reducing the amount of graupel) in the stratiform region, and enhance the heavy precipitation in the leading edge of a simulated 3D idealized squall line as well as a real-data case. Both aspects are viewed as improvement over the WSM6 scheme. (Thanks to Sooya Bae and Songyou Hong of KIAPS, Korea).

### Cumulus
* New Deng et al. (2003) shallow convection option (shcu_physics=5) from WRF-Solar suite.

### Radiation
* The default Goddard Radiation and Goddard Microphysics schemes have been updated to utilize a 4-ice class.

## WRFDA
* New capability for Himawari-8 AHI radiance data assimilation.
Wang, Y., Z. Liu, S. Yang, J. Min, L. Chen, Y. Chen, and T. Zhang, 2018: Added value of assimilating Himawari-8 AHI water vapor radiances on analyses and forecasts for "7.19" severe storm over north China. J. Geophys. Res. Atmos., 123, https://doi.org/10.1002/2017JD027697.


# Improvements and Bug Fixes

## Physics

### Land Surface Model
* Update WRF/Noah-MP with code modifications that are present in WRF-Hydro/Noah-MP. Non-answer changing: parameters data structure expanded, read/write statement formatting; Answer changing: remove normalized LAI, snowpack heat conservation, increase maximum SWE limit.
* The new option (pxlsm_modis_veg = 1) was added in the physics section of the namelist file. When activated, this option uses the time-varying VEGFRA and LAI from the wrflowinp_d01 file instead of the look-up values in the PX data table. Users are encouraged to use this option if they are using WPS4+ that has the higher resolution MODIS greenfrac dataset. Also, the soil calculation in the PX LSM were modified to use analytical functions from Noilhan and Mahfouf (1996) for field capacity, saturation and wilting point based on fractional soil data. Soil categories were updated in PX to 16 class consistant with the WRF system and other LSMs.
* Flag_sm_adj is added to turn on/off soil moisture adjustment for RUC LSM. This flag should be turned on when RUC soil moisture is initialized from the Noah soil moisture, and turned off if it is initialized from other than Noah LSM. The default value is 0 => do not do soil moisture adjustment.

### Cumulus
* Set a hard limit for the convective time-scale to not go beyond 24 hours in the multi-scale KF scheme. This helps with some occasional model blowups.

### PBL
* Although the set of changes is large, for most variables/metrics, the improvement is small. The biggest improvement is the reduction in the downward shortwave radiation bias. (in reference to MYNN - note needs modification)

###  Urban
* Currently, the BEM model applies air conditioning to all floors of all buildings on a model grid. Two additional urban parameter table options are added to prescribe the fraction of building (BLDAC_FRC) and fraction of floors in a building (COOLED_FRC) that have air conditioning. This reduced the air conditioning energy load and compares better with observations.
* Multi-layer urban models pack 4D, 5D, and 6D arrays into 3D. The original code used one dimension (num_urban_layers) which depends on the largest 6D array. With no answer changes, the new code creates separate mapping for the different urban arrays so that the arrays are maximally filled for each urban array. Compared to the original code, the memory cost (relative to a non-urban run) of using UCM is reduced from 31% to 5%, BEP from 31% to 15% and BEM from 707% to 274%, equivalent to a 20%, 45% and 64% reduction in memory used, respectively. When users run BEP or BEM, new namelist values for the urban dimensions must be set (num_urban_ndm, num_urban_ng, num_urban_nwr, num_urban_ngb, num_urban_nf, num_urban_nz, num_urban_nbui) and equal the values in the BEP and BEM modules (see README.namelist).

## WRFDA
* 3DVAR and hybrid-3D/4DEnVar now work with moist potential temperature.
* Enhance the gts_omb_oma diagnostics by appending time slot information after the level information.
* The CRTM coefficient files are binary and cannot be tracked by git.  They are placed on the WRFDA website for download (http://www2.mmm.ucar.edu/wrf/users/wrfda/download/crtm_coeffs.html) starting from the WRFDA release v4.0. For external users, replace the link ‘var/run/crtm_coeffs’ with the directory contained in the appropriate tar file. A copy is also available under ~wrfhelp on the NCAR cheyenne supercomputer (for internal use).
* Allow pseudo ob at not-first time slot for 4DVAR.
* New WRFDA namelist options for specifying errors for radar rhv(rrn/rsn/rgr)
* New WRFDA namelist options for turning on/off some diagnostic output.
* The code-base of CRTM carried with WRFDA is updated from v2.2.3 to v2.3.0.
* Update WRFDA to handle RTTOV v12.1.  New emissivity formulations are enabled as well as HDF-only emissivity atlas files.  Compiling WRFDA for RTTOV now requires an HDF5 library.

## WRF-Chem
* Correction to the mapping of MEGAN emissions of A-PINENE and B-PINENE for the CRIv2R5 gas-phase chemical scheme (those constituents were swapped).
* It was found that the dust (and sea salt) mass balance is violated in routine _settling_ (module module_gocart_settling.F). In particular, the total mass of the dust (and sea salt) is increasing, when the dust (and sea salt) settles from the upper to the lower layers. In the code the dust (and sea salt) mixing ratios are transferred between the layers, which is not correct, since the air density is changing. The discretization scheme was replaced to the one, which accounts for air density change and allows to conserve the dust (and sea salt) total mass.
* Added CH4 and CO2 initialization to RACM_SOA_VBS_KPP (chem_opt=108) and RACM_SOA_VBS_KPP_AQCHEM (chem_opt=109). Added NH3 and CH4 to plumerise transport for biomass_burn_opt=1. Updated CO2 to 400 ppm.
* The sub-grid cloud effect to the optical depth in radiation (cu_rad_feedback = .true.) requires setting additional time-averaged variables for cumulus physics (cu_diag = 1). This option now works with the Grell-Devenyi (GD) cumulus scheme, joining Grell-Freitas (GF), Grell 3D (G3), and Kain–Fritsch Cumulus Potential (KF-CuP). These changes only impact WRF-Chem runs.

## HWRF
* Operational 2018 HWRF updates to the WRF model, including:
    (i) RRTMG cloud overlap options
    (ii) Ensemble perturbations to PBL scheme (GFSEDMF)
* * Note: The active HWRF developers are using a fork in the NCAR organization (gitHub.com/NCAR/HWRFdev). Anyone interested in HWRF development should contact hwrf-help at ucar dot edu.

## WRF-Hydro
* Updated WRF-Hydro code to v5.0.3 - associated WRF-Hydro release notes can be found here:https://github.com/NCAR/wrf_hydro_nwm_public/blob/bugfix-5.0.x/NEWS.md

## Others
* The time-series output option has been modified to now allow output at i,j  coordinate locations. One must specify i/j coordinates in the tslist and change the column headers to i/j (instead of lat/lon). Both real and ideal cases are capable of outputting all variables (including U/V) at the cell centers by setting the namelist option tslist_unstagger_winds = .true. Additionally, time series output now includes variable W.
* When nwp_diagnostics = 1, the max radar reflectivity output is not the maximum value between history output, because it is only computed once at the history output time. This change fixes it and will also turn on radar reflectivity calculation (do_radar_ref) if it isn't turned on.
* In V3.8, we changed default surface_input_source option value from 1 to 3, which uses the dominant categories computed in geogrid. But we neglected that when dominant categories for land and soil are recomputed in real, it also does mismatch checks, making sure the lower resolution isltyp matches with landmask data. This has two two effects: one is the actual isltyp, ivgtyp and xland can be different from that from surface_input_source = 1 (a check later in real program effectively matched ivgtyp based on isltyp); and the other effect is that for certain cases, the real program would stop due to un-matched isltyp and ivgtyp. This change fixes this problem, and isltyp, ivgtyp, and xland are now identical to those coming from surface_input_source = 1.
* A new soil parameter table is added. The new table is based on paper by Kishne et al. (2017). The new values reduce dry soil moisture threshold, porosity, and field capacity for some categories, and increases wilting point for all categories. In general it favors more evaporation from the soil (more to come from monthly tests). To test the model using this table, copy this table to the default name SOILPARM.TBL.
* For version 4.0*, when the option use_theta_m=1 (the default) was activated, a number of diagnostic utilities in the WRF model incorrectly used a moist potential temperature (when a dry potential temperature was required). These include: DFI, nest adjustment for T and Qv, time series (the *.TH file), the p- and z-level vertically interpolated diagnostics (impact T and Qv), and the RASM mean_output_calc and diurnalcycle_output_calc utilities. In areas of tropical moisture, the temperature errors could be in excess of 8 K (while winter-time Canadian shield errors are less than 0.5 K).
* Since the height level interpolation routine was introduced in v3.8, it has used an incorrect formulation for the AGL computations.The AGL computation of the height-based diagnostics instead computed a height above mean sea level. In areas of high terrain, even with a 6.5 K/km lapse rate, large errors near the intended surface would have occurred. 