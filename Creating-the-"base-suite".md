The base suite is cloned for each instance of the model in the ensemble that is required by Particle filtering, as described ion the home page of the wiki.
An example is https://github.com/Climate-Particle-Filtering/Climate-Particle-Filtering-Archer2/tree/main/pf_suites/pf_base1

The amendments made are so that on initialisation, the first cycle "R1" of the Rose/Cylc suite additionally runs:
  -  a “reuse” task copies already built executables and drivers
  - A pre-model task sets the state of the run to RUNNING, by making a flag file associated with the model instance.
   -The post-model task generates a goodness of fit, comparing the current state to the historical record and resets the flag file to state DONE.
and on subsequent runs (after restarts) runs the pre and post-model tasks.

The precise format and style os a UKESM suite varies, but in this example we insert them
...

The base suite's rose-suite.conf also includes:
| addition | purpose | comment |
| -------- | ------- | ------- |
| PF_ENS_DIR='xxENSDIRxx' | On cloning the scripts modify the cloned suite to set the top directory of the ensemble |
| PF_RUNDIR='xxRUNDIRxx' | Simnilarly this becomes the "interface directory" name such as zd001 |

