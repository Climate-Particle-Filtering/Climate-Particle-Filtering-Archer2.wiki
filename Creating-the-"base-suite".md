As described on the home page of the wiki a base suite is cloned for each member of the model ensemble that is required by Particle filtering.
An example of a base suite is https://github.com/Climate-Particle-Filtering/Climate-Particle-Filtering-Archer2/tree/main/pf_suites/pf_base1.

It is derived from an existing, tested suite - in this case, u-ck651. The executables of this suite are reused by the base suite.

The amendments made to suite.rc for a base suite are:
- on initialisation, the first cycle "R1" of the Rose/Cylc suite additionally runs:
    -  a “reuse” task copies already built executables and drivers (e.g. from u-ck651 in the test example)
    - A pre-model task sets the state of the run to RUNNING, by making a flag file associated with the model instance int eh interface directory.
    -The post-model task generates a goodness of fit, comparing the current state to the historical record and resets the flag file to state DONE.
- on subsequent runs (after restarts) runs the pre and post-model tasks.

The precise format and style of a UKESM suite varies, as do the locations and filenames for executables and output files.

The base suite's rose-suite.conf also includes:
| addition | purpose | comment |
| -------- | ------- | ------- |
| PF_ENS_DIR='xxENSDIRxx' | On cloning the scripts modify the cloned suite to set the top directory of the ensemble | So include this exactly as written here |
| PF_RUNDIR='xxRUNDIRxx' | Similarly this becomes the "interface directory" name such as zd001 |  So include this exactly as written here |
| PF_REUSE_BUILD=true | So executables and drivers are reused | |
| PF_REUSE_SHARE="/work/n02/n02/..../cylc-run/ptst1/share" | replace this filepath with that to the executables to be reused | This path and the base suite are based upon a previous run of an unmodified suite |
| BUILD_DRIVERS=false | Because executables are reused from the PF_REUSE_SHARE directory | |
| BUILD_OCEAN=false | |
| BUILD_UM=false |  | |

