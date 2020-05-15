Contributors can propose modifications to the WRF repository at any time. Note that the proposed codes must adhere to WRF coding standards described below.  

   * Use a single Fortran file, preferably as a single module; multiple modules, however, are acceptable.
   * Use standard Fortran free format (“!” for comments, “&” at the end fcontinuation lines).
   * Indent code, and do not exceed line lengths of 132 characters.
   * If modifying an existing module, follow its code style.
   * In the top-level physics routine of a new module: (i) list each variable and (ii) provide a brief description of the variable, with its units shown.
   * Where possible, include publication references for scientific formulae and process formulations taken from others.
   * Place comments around all non-trivial blocks of code.
   * Use IMPLICIT NONE and declare all variables.
   * Use INTENT IN/OUT/INOUT, at least at the top level.  While these statements are not always heeded by compilers, they provide valuable information for other researchers.
   * Do not include any PRINT statements or diagnostic WRITE statements: instead, use “call wrf_message”.  Debugging statements that are contained within special IF tests are acceptable.
   * Do not include READ statements after model initialization.  However, the inputting of look-up table values on a single processor that are then broadcast is acceptable.  Initializations such as these should not be handled when the scheme is called from WRF’s solve subroutine.
   * Do not use STOP or PAUSE statements: instead, use “call wrf_error_fatal”.
   * It is preferred that no EQUIVALENCE statements be used, although there are large existing packages which use them extensively.  There are issues with optimization and parallelism that the user has to consider when using EQUIVALENCE statements. 
   * Do not use COMMON blocks that are outside of a self-contained module: that is, no COMMON blocks should appear above the CONTAINS statement.  It is recommended that no COMMON blocks be used within a module.
   * Do not use MPI calls or do communication within the physics layer.  In initialization, however, it is acceptable to include the WRF version of MPI broadcast calls to send out such information as look-up table data to all of the other processes in the communicator. 
   * Do not introduce OpenMP directives in physics schemes. 
   * Use the top of a module for module-wide parameters (e.g., for look-up table values and flags set at initialization).
   * Do not include computations that involve horizontal differencing in physics routines, as the assumption for all physics modules is that the computations are in the vertical direction only.  
   * When adding a new physics package or adding new state variables to an existing package, use the “package” option in the Registry files.
   * Any known restrictions to a physics package (e.g., grid distance assumptions, mandatory microphysics variables, model top limit) should be explicitly coded into the namelist tests (i.e., share/module_check_a_mundo.F).
   * Write code modularly where possible.  Repeated loops over different variables (e.g., u, v, T, q) should be abstracted into a subroutine with repeated calls. 
   * For the interface layer between the physics drivers and the physics schemes, pass variable arrays, flags, and physical constants through argument lists, not through USE association.
   * For doing start-of-simulation initializations, include an initialization routine.  This routine should be called from the physics initialization during the model start, not from the solver and not based on a check of the time step being the first.  The latter type of logic introduces OpenMP race conditions.
   * The initialization routine is to be called from the relevant routine of physics_init(case_select).
   * The main run-time routine must be called from the relevant driver (case_select).
   * Use physical constants (e.g., gravity, etc.) that are already defined in the model, if possible.  The module share/module_model_constants.F is where to obtain existing constants or to define new ones.
   * Use the correct indexing inside of the physics routines: (i) loops should always, and only, run through the tile index bounds; (ii) 2-D/3-D arrays defined as state variables in the Registry should always, and only, be memory-dimensioned; and (iii) local arrays should be tile-dimensioned.
   * OPTIONAL data should always test with PRESENT before use.
   * Distinguish indices explicitly when passing values into the top-level physics scheme.
	   * Tile dimension— its, ite, etc: for loop limits and local array dimensions
           * Memory dimension— ims, ime, etc: for dimensions of WRF (registry) arrays

Please see the [WRF User's Page for Code Contributors](https://www2.mmm.ucar.edu/wrf/users/contrib_info.php) for the full process for getting source code into the WRF repository. 
