Welcome to the Climate-Particle-Filtering-Archer2 wiki!

Particle Filtering entails the following:
 - an ensemble of perturbed models is run for a short period, then filtered by comparing against a historical record. 
 - The runs most aligned are used with small perturbations as initial conditions for the next period, with runs inconsistent with the past data stopped

The perturbations are applied to the “dump files” which are used by climate models to hold state and allow restarts.

The PF outline is as follows. From PUMATEST start a particle filtering suite that:
 Starts the required number of model suites, to run a model for one time interval (e.g. 1 year). Each model suite has pre and post tasks inserted in the workflow.
o On first invocation a “reuse” task copies already built executables and drivers
o A pre-model task sets the state of the run to RUNNING, by making a flag file associated with the model instance.
o The post-model task generates a goodness of fit, comparing the current state to the historical record and resets the flag file to state DONE.
 Periodically
o Asks ARCHER2 to check the status of model runs. When all runs are DONE
 the filtering is run to reset the dumps of the ensemble members
 Messages are written to GeosMeta
o On PUMATEST , checks GeosMeta for messages that request a restart for models, updates the end-of-run time to add the required length of this run, and restarts each model