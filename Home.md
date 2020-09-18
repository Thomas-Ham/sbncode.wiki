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