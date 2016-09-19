If at any point you become confused as to what the heck I'm talking about with repositories and clones and branches and forks and merges and commits and pulls and pushes, here's an easy guide to remember what all the Git and Github terms mean, and how they're all related. For information on the technicalities *HOW* to do these things, see this page: https://wiki.ucar.edu/display/~kavulich/SVN+to+Git+guide+for+WRF+developers

**Git** is version control software which allows us to track and make changes to the WRF model code.

**Github** is a website which allows us to store our Git repository online, and gives us a number of helpful ways to use Git features via a web interface (https://github.com), in addition

https://github.com/wrf-model/WRF <-- This is the main repository for WRF

Within the main repository there are <a name=branch>**branches**. Unlike with Subversion software, there is no special "trunk" code, technically all branches are equal. The main "branch" (analogous to the trunk) is the **master**.

A <a name=clone>**clone** of the code is a full copy of the repository: all branches, all tags, everything. To do most things with Git you must have a clone of the repository on your local machine: it is just a regular copy of the WRF code


Github gives us the ability to create <a name=fork>**forks**: a fork is a copy of the repository