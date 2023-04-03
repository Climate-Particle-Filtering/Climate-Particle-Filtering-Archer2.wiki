# On PUMA
The researcher needs to:
- install the pf_puma and pf_suites directories of this repository
- set up a base suite: the model suite that is to be cloned for each ensemble member
     - see page 'installing base suite'
- copy pf_coord1 (cp -RL .... )to make a coordinating suite in ~/roses, setting the environment variables tabulated on the home page of this wiki
- define ARCHER2 budget in
      - coordinating suite:
              - budget account:  for the batch jobs submitted by it
      - base suite: can set 
              - ARCHER2_GROUP - budget
              - ARCHER2_QUEUE - short (or low priority) for test jobs - https://docs.archer2.ac.uk/user-guide/scheduler/
- at present, while GeosMeta is needed for communication before new PUMA is deployed close to ARCHER2:
     - install GeosMeta client
     - configure geosmeta.cfg in ~/.geosmeta

# On ARCHER2
The researcher needs to:
- be able to run a rose/cylc suite from PUMA (with keys etc as needed for running the UKESM in a normal fashion)
- install pf_a2 directory from this repository
- create a top directory for the suite in a group workspace
- within it, create an interface directory for each ensemble member e.g.
    - in each of these interface directories set up a start directory
    - in the start directory hold the start dumps for each ensemble member (In general the researcher will apply a perturbation tot he start dumps so they vary between members.)
    - for example
```
mkdir new_top_directory
cd new_top_directory

ENS=$(basename ${PWD})
ENS_PREFIX=${ENS:0:2}
ENS_SIZE=$1

echo "argument 1  is the number of runs to set up"

i=1
while [ $i -le  "${ENS_SIZE}" ]  
do
  echo $i;
  pfrun=${ENS_PREFIX}$(printf "%03d" $i)
  rundir=${PWD}/${pfrun}
  mkdir -p $rundir/start
  i=$[$i+1]
done
```
- at present, while GeosMeta is needed for communication:
     - install GeosMeta client
     - configure geosmeta.cfg in _the ensemble top directory_ 
     - run a test of geosmeta

For an explanation of GeosMeta see the related wiki for OptClim software, https://github.com/optclim/ModelOptimisation/wiki/The-role-of-GeosMeta-with-OptClim2-for-UKESM.

To run the coordinating suite and start the ensemble, optionally overriding default values in the coordinating suite config file:
```
cd into the coordinating suite rose directory
rose suite-run --define-suite="PF_ENS_DIR='/work/n02/shared/you/top/directory/with/interfacedirs/setup/already'" --define-suite="PF_ENS_SIZE='2'"

```