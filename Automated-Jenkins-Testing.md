### Overview

The WRF repository is linked to a [Jenkins](https://jenkins.io/) server that runs on [AWS](https://aws.amazon.com/). Whenever a pull request (PR) is made or when a commit to an existing PR is made, a suite of tests are conducted. Those tests take less than an hour to complete. The purpose of this page is to fully describe the tests that are conducted and to assist the user in interpreting the test results.

The Jenkins server was developed and is maintained by [ScalaComputing](https://corp.scalacomputing.com/).

### Description of Tests

The automated tests are referred to as _regression_ tests. A successful completion of the testing indicates that the source code modification has no side effects that break other WRF options. The testing _does not_ specifically verify the proposed modification. The developer is responsible for demonstrating that the new code performs as expected.

The following table lists the broad test areas (currently 10), and the associated 24 parallel build types across those 10 broad test areas.

| Test Number  | Mnemonic      |  Type  |
| :----------: |:------------- | :-----:|
|       1      | em_real       | S O M  |
|       2      | nmm_real      | S - M  |
|       3      | chem          | S - M  |
|       4      | QSS           | S O M  |
|       5      | b_wave        | S O M  |
|       6      | em_real *8    | S O M  |
|       7      | QSS *8        | S O M  |
|       8      | moving nest   | - - M  |
|       9      | fire          | S O M  |
|      10      | hill2d_x      | S - -  |

Type refers to the requested parallel option:
* S = Serial
* O = OpenMP
* M = MPI

The regression tests are short. For each of the 24 builds (for example em_real using MPI), one or more simulations are performed. The simulations are approximately 10 time steps in length.

The WRF model requires both the [netCDF](https://www.unidata.ucar.edu/software/netcdf/) directory structure (lib, include, and bin), and an MPI implementation ([OpenMPI](https://www.open-mpi.org/) is selected). The compiler is [GNU](https://gcc.gnu.org/fortran/), using both gfortran and gcc. To keep a uniform environment for the testing, the WRF source code, test data, and built libraries are placed inside a [Docker](https://www.docker.com/) container (one container for each of the 24 builds).




