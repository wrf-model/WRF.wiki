### Overview

The WRF repository is linked to a [Jenkins](https://jenkins.io/) server that runs on [AWS](https://aws.amazon.com/). Whenever a pull request (PR) is made or when a commit to an existing PR is made, a suite of tests are conducted. Those tests take less than an hour to complete. The purpose of this page is to fully describe the tests that are conducted and to assist the user in interpreting the test results.

The Jenkins server was developed and is maintained by [ScalaComputing](https://corp.scalacomputing.com/).

### Description of Tests

The automated tests are referred to as _regression_ tests. A successful completion of the testing indicates that the source code modification has no side effects that break other WRF options. The testing _does not_ specifically verify the proposed modification.