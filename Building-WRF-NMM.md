**This is a page to describe how to compile WRF-NMM** 

* Set the following environment variable:
```
In C-Shell, use the commands: 
setenv WRF_NMM_CORE 1
setenv WRF_NMM_NEST 1
setenv WRFIO_NCD_LARGE_FILE_SUPPORT 1

In Bash Shell, use the commands:
export WRF_NMM_CORE=1
export WRF_NMM_NEST=1
export WRFIO_NCD_LARGE_FILE_SUPPORT=1
```
* In the top of the WRF directory, type
```
./clean -a
```
This command performs a complete clean that removes all built files. It is strongly recommended if the compilation failed, the Registry has been changed, or the configuration file is changed

Then type:
```
./configure
```
A list of build choices will be presented, which include multiple compilers and parallelism options.

* Enter the command:

```
./compile
```
the following choices will be presented:
```
compile em_b_wave
compile em_esmf_exp
compile em_grav2d_x
compile em_heldsuarez_x
compile em_hill2d_x
compile em_lesbr> compile em_quarter_ss
compile em_real
compile em_seabreeze2d_x
compile em_squall2d_x
compile em_squall2d_y
compile exp_real
compile nmm_real
```
one can choose the case and compile the codes. For example, to compile real-data case, type the command (in C-Shell):

```
./compile nmm_real >& compile_nmm.log &
```

* Check the compile_nmm.log file for possible errors. If the compilations is successful, the following executables will be created in the main/ directory:
```
main/real_nmm.exe 
main/wrf.exe
```


  