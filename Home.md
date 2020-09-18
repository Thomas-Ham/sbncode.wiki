## Running a nue production (hat tip to Dom)..

### Four main Stages
- [Generation](#Gen-Stage)
- [G4](#G4-Stage)
- [Event Reweight](#Event-Reweight)
- [Selection](#Selection) 

#### Gen Stage
- Run the appropriate fcl files. 
- At time of writing files can be found here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/fcl/gen/genie
- Files where adapted from Gray's files for the numu production. i.e. Copy Gray's files and add appropriate lines to set the GenFlavour etc.
- Once files are ready, check they run locally with the sbncode branch you wish to use
  i.e run `lar -c the_fcl_you_want_to_run.fcl`

Once files are confirmed to be working, we can now think about running many events on the grid.. (see [here](#Running-on-the-grid))

#### Running on the grid
- We will be using `project.py` to submit jobs to the grid. 
- We also need the contents of sbnutil which are here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/sbnutil
- Update `setup_sbncode_grid.sh` to match your version of sbncode
- Add the `python` directory to your PYTHONPATH (which is the list of paths where the code will look for python scripts). `echo $PYTHONPATH` shows your current PYTHONPATH. Do `PYTHONPATH=/your/path/to/sbnutil/python:$PYTHONPATH`which will add the directory to your current path. Your PYTHONPATH should be something like `your/path/to/sbnutil/python` plus a load of cvmfs stuff (if you've setup sbncode).