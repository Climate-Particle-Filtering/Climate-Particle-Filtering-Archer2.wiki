As described on the home page of the wiki a base suite is cloned for each member of the model ensemble that is required by Particle filtering.
An example of a base suite is https://github.com/Climate-Particle-Filtering/Climate-Particle-Filtering-Archer2/tree/main/pf_suites/base_cy933.

It is derived from an existing, tested suite - in this case, u-cy933. 

The amendments made to suite.rc for a base suite are:
- on initialisation, the first cycle "R1" of the Rose/Cylc suite additionally runs:
    -  a “reuse” task copies already built executables and drivers 
    - A pre-model task sets the state of the run to RUNNING, by making a flag file associated with the model instance in the interface directory.
    -The post-model task generates a goodness of fit, comparing the current state to the historical record and resets the flag file to state DONE.
- on subsequent runs (after restarts) runs the pre and post-model tasks.

The precise format and style of a UKESM suite varies, as do the locations and filenames for executables and output files.

The base suite's rose-suite.conf also includes:
| addition | purpose | comment |
| -------- | ------- | ------- |
| PF_ENS_DIR='xxENSDIRxx' | On cloning, the scripts modify the cloned suite to set the top directory of the ensemble | So include this exactly as written here |
| PF_RUNDIR='xxRUNDIRxx' | Similarly this becomes the "interface directory" name such as zd001 |  So include this exactly as written here |
| PF_REUSE_BUILD=true | So executables and drivers are reused | |
| PF_REUSE_SHARE=/work/n02/n02/mjmn02/cylc-run/build-cy933/share"| filepath to the executables and drivers to be reused | This path and the base suite are based upon a previous run of an unmodified suite |
| PF_POSTRUN | filepath of script that generates the goodness of fit for a run, taking the interface directory as argument e.g. "<$PF_POSTRUN script> zd001"  Returns 0 if the data seem ok (right amount of data for example) | called in the base suite's  pf_postrun task in suite.rc  |
| BUILD_DRIVERS=false | Because executables are reused from the PF_REUSE_SHARE directory | |
| BUILD_OCEAN=false | | |
| BUILD_UM=false |  | |

