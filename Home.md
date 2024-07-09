Welcome to the Climate-Particle-Filtering-Archer2 wiki!!

Particle Filtering (PF) entails the following:
 - an ensemble of perturbed models is run for a short period, then filtered by comparing against a historical record. 
 - The runs most aligned are used with small perturbations as initial conditions for the next period, with runs inconsistent with the past data stopped
The perturbations are applied to the “dump files” which are used by climate models to hold state and allow restarts.

The following figure shows a schematic and an illustration of the PF: 

![image](https://user-images.githubusercontent.com/12187463/214046093-3c12561e-07f5-48a7-bca4-41b8b8926354.png)
(The right hand figure is from https://doi.org/10.5194/cp-2022-55, A Schurer et al.)



The PF software was developed to run on ARCHER2 using the UKESM model
UKESM is supported for the UK academic community by the National Centre for Atmospheric Science (NCAS). A Rose/Cylc workflow suite manages, builds and runs these models on ARCHER2, from NCAS’ server PUMATEST 

The outline is as follows.  Software is run from Rose/cylc suites, of two sorts:
1. UKESM models - these are clones of a "base model", run for a short period, then restarted to continue runs after dumps have been modified in the filtering step.
2. A coordinating script that causes the cloning and restarts, and also the filtering. This polls periodically.

From PUMATEST start a coordinating suite (an example in pf_suite/pf-t1 in this repository, and a later example in pf_coord1 with a better management of filtering) that:
- Starts the required number of model suites, to run a model for one time interval (e.g. 1 year). 
    - a "base run" is specified : this has pre and post tasks inserted in the workflow.  The pre-run task copies previously built executables, and both generate "flag files" that hold the state of the ensemble member
- Periodically
   - runs task sendreq on ARCHER2
        - Checks the status of model runs. When all runs are DONE the filtering is run to reset the dumps of the ensemble members (pf_reset_dumps.py) and described further in  [Filtering runs and modifying dumps](https://github.com/Climate-Particle-Filtering/Climate-Particle-Filtering-Archer2/wiki/Filtering-runs-and-modifying-dumps)
        - Messages are written to GeosMeta when models are ready to be restarted (pf_request_crun.py)
   - run task  getreq on PUMA
        -  checks GeosMeta for messages that request a restart for a model (gm_restarts.py, calling  gm_pf_accept_crunlist.py)
        -  updates the end-of-run time to add the required length of this run (incrementRuntime.py)
        - restarts a model

The coordinating suite has the following user-defined configuration, set in rose-suite.conf:
| configuration parameter | purpose |
| ----------------------- | ------- |
| GM_PUMA_APP | location of code  on PUMA that is not in the suite/app/*/bin. Locating it here facilitates unit testing.|
| GM_A2_APP | location of code  on ARCHER2 that is not in the suite/app/*/bin.  This is the path to the pf_a2 directory checked out from this repository |
| PF_ENS_SIZE | number of members in the ensemble |
| PF_RUNLEN_END | The final end of the ensemble runs |
| PF_RUNLEN_STEP | The length of each short run between filtering |
| PF_BASE_SUITE | The name of the base suite to be cloned at startup (See child page about this) |


The requirements of the base suite are described in https://github.com/Climate-Particle-Filtering/Climate-Particle-Filtering-Archer2/wiki/Creating-the-%22base-suite%22

The goodness of fit, and the algorithm for filtering dumps is specific to the researcher’s goals, so has to be developed to a straightforward interface provided by the PF software. https://github.com/Climate-Particle-Filtering/Climate-Particle-Filtering-Archer2/wiki/Filtering-runs-and-modifying-dumps

The following figure illustrates the processing, and the use of the "interface directories", in  this example named zd001,2,...  to hold the state of a model.
![image](https://user-images.githubusercontent.com/12187463/214049729-fe34d0e6-c693-4114-bad8-9abb47c28f40.png)




