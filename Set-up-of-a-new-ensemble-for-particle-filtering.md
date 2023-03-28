# On PUMA
- set up base suite: the model suite that is cloned for each ensemble member
     - see page 'installing base suite'
- set up coordinating suite with the environment variables tabulated on the home page
- at present while GeosMeta is needed for communication:
     - install GeosMeta client
     - configure geosmeta.cfg in ~/.geosmeta

# On ARCHER2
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
     - configure geosmeta.cfg in the ensemble top directory 
     - run a test of geosmeta

For an explanation of GeosMeta see the related wiki for OptClim software, https://github.com/optclim/ModelOptimisation/wiki/The-role-of-GeosMeta-with-OptClim2-for-UKESM.
