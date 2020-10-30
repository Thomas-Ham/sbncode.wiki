## Running a (nue) production [hat tip to Dom..]

~~ Using Larsoft v08_57_00 - September 2020 ~~

For the most part emulate what Gray did for the numu sample. 

Use the same Larsoft version and files where appropriate. 


### Four main Stages
- [Generation](#Gen-Stage)
- [G4](#G4-Stage)
- [Event Reweight](#Event-Reweight)
- [Selection](#Nue-Selection) 

#### Gen Stage
- Run the appropriate fcl files. 
- Int, Osc and cosmic files can be found here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/fcl/gen/genie
- Dirt files can be found here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/fcl/dirt
- For the `intrinsic_nue` and `nu_osc` files, they were adapted from the `nu_osc` files Gray used for the numu production. i.e. Copy Gray's files and add appropriate lines to set the GenFlavour etc.
- Dirt files contain a filter so only events with a shower above 10 MeV in active volume are stored. (Expect most events not to meet this criteria - keep only ~1% of events) Need showerfilter_module from https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/sbncode/NueSelection
- Since only ~1% of events are kept, run 10,000 events per job so we still end up with ~100 events per file.
- For cosmic overlays just generate BNB events with dirt. Dom's explanation why we run with dirt
> I ran with dirt because you don’t need to have the particle in the detector.

> it’s still technically wrong but less wrong to overlay with dirt

> you scale up still so you don’t “miss” the events where there is not one on the outside

> but you don’t simulate ones. If you were doing a reco selection this would then be a issue

- Once files are ready, check they run locally with the sbncode branch you wish to use
  i.e run `lar -c the_fcl_you_want_to_run.fcl`

Once files are confirmed to be working, we can now think about running many events on the grid.. (see [here](#Running-on-the-grid))

- As a rule of thumb, only run a 100 events per job, any more and for the later stages the files will become too large. Running gen jobs goes quickly so only doing a 100 events per job is very inefficient (Vito may get angry with you at this point, but needs must..). 
- Can maybe run gen and g4 stage at the same time to improve efficiency - Think you might only end up with the g4 file however. 
- Specify two input fcls (the gen and g4 you want to run). Project.py will then automatically use the output of the first fcl as the input for the 2nd fcl and so on.

- Cosmic files are huge (~5GB for a file with a 100 events) so can't store on /pnfs/persistent.. Must store on scratch :(
- Don't dilly dally when making them otherwise they'll end up being deleted before we've finished with them. The analysis files are again small so can go on /pnfs/persistent 

#### G4
- G4 files can be found here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/fcl/g4 (again these were taken from Gray)
- Pretty much the same as the Gen stage. Need to specify an input list of Gen files to run over.
- Don't forget to optimise the requested resources again.

#### Event Reweight
- Files to run are here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/fcl/eventweight
- Need to run both 'A' and 'B' versions. 

- Gray's explanation on why there are parts 'A' and 'B' - ask him for specific details

> Gray Putnam  12:01 AM
> So
> 12:01
> It’s a story
> 12:01
> But

> Gray Putnam  12:06 AM
> Eventweight uses a lot of memory. And the memory usage is proportional to the number of universes
> 12:07
> When I first ran this stuff, I wanted 1000 universes. That’s too many for the memory usage
> 12:07
> So I split it into two stages of 500 (A/B)
> 12:07
> Now though A runs 100 and B runs 400 (for the latest production)
> 12:07
> So it’s w/e. I’d just run as many universes as you want to> 

If you encounter an error message something along the lines of 
```
1601299443 INFO GENIEReweight : [n] </scratch/workspace/build-nulite/BUILDTYPE/prof/QUAL/s97-e19/label1/swarm/label2/SLF7/build/nugen/v1_10_09-buildFW/src/nugen/NuReweight/GENIEReweight.cxx::ConfigureQEMA (768)> : Adding CCQE axial FF weight calculator 
1601299443 ERROR AlgConfigPool : [s] <LoadRegistries (292)> : The XML doc doesn't exist! (filename : ModelConfiguration.xml)
1601299443 ERROR AlgConfigPool : [n] <AlgConfigPool.cxx::AlgConfigPool (70)> : Could not load XML config file
 *** Break *** segmentation violation
    __boot()
    import os
```
this is because there's a bug in the `EventWeight_module.cc` in Larsim. Need to add the following line in the constructor `evgb::SetEventGeneratorListAndTune();` and add `#include "nugen/EventGeneratorBase/GENIE/GENIE2ART.h"` (See here https://github.com/Thomas-Ham/larsim/blob/feature/TomHamNue/larsim/EventWeight/App/EventWeight_module.cc)
This bug is in the Larsim version corresponding to Larsoft version v08_57_00 and the develop branch at the time of writing - hopefully will be fixed in a future release. 

- Found that some files fail for 'physics reasons' (i.e. it's not the grid's fault for a change). Decided it's not worth trying to recover these files (might not even be possible?) or to generate more events to make up the failed ones. We just cut our losses and move on..

- I chose to try to run all the files that failed one more time. Differentiating between files which failed because the grid borked or because the event is somehow dodgy is a bit of faff, so just run over all that failed again and maybe some files will work at the second time of asking, if not we just abandon them. (Obviously if a large fraction of events are failing, we may have a more serious issue..)

#### Nue Selection
- To run the selection we need to setup sbnanalysis (some instructions in sbncode/sbnanalysis). 
- tldr:
```
cd sbnanalysis
mkdir build
cd build
mrbslp (only needed if we have things other than sbncode in the srcs directory)
cmake ..
make install
source bin/setup_sbnanalysis.sh
```
- Should now have the command `sbn`
- The 'selection' is found here https://github.com/Thomas-Ham/sbncode/blob/feature/TomHamNue/sbnanalysis/ana/SBNOsc/NueSelection.cxx
- and relevent fcl files are here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/sbnanalysis/ana/SBNOsc/config
- Will likely need to update some CMakeFiles (and other files too probably) since a NueSelection wasn't setup by default.
- Can run the selection with the command `sbn -m SBNOsc_NueSelection -c /SBNOsc/config/the_fcl_you_want.fcl /path/to/root/file`

- To run sbnanalysis on the grid we need to set it up in `sbnutil/initsource.sh`.
- Add https://github.com/Thomas-Ham/sbncode/blob/feature/TomHamNue/sbnanalysis/core/sbn-grid.cxx so we have the commnad `sbn-grid` cf. `sbn` to use on the grid (not 100% sure why we can't just use the normal `sbn` command, but whatever) and the command is given in initsource.sh
- Project.py is designed to only run Larsoft (i.e. the lar -c command), so to make it run the sbn -m command we have to add the following executable in the xml files 
`<exe>run_sbn_grid_SBNOsc_NueSelection</exe>`

- Running the selection is quick.. so before we anger the GRID overlords lets run more than 100 events/job - ~10k events per job seems to be ok.
- Annoyingly, some jobs seem to fail but manage to produce a correctly named root output file (contents are however kaput) so looping over the directories looking for files isn't good enough in this case.. If we look on Kibana it tells us which jobs failed and since we now only have sets of a ~100 directories, it's not too bad to look for them by hand like this.
- Also since we've reduced the number of jobs, searching for the input files like we did previously won't work.. If we untar the log.tar file for the failed jobs we should get a `transferred_uris.file` which lists the input files for that job. 

- The cuts on the cosmic events are very strict for the number of events we have. After the tedium of dealing with the enormous files that can't be saved on persistent dCache we are rewarded with ~1 event (if we're lucky).

### Running on the grid
- We will be using `project.py` to submit jobs to the grid. 
- We also need the contents of sbnutil which are here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/sbnutil
- Update `setup_sbncode_grid.sh` to match your version of sbncode
- Add the `python` directory to your PYTHONPATH (which is the list of paths where the code will look for python scripts). `echo $PYTHONPATH` shows your current PYTHONPATH. Do `PYTHONPATH=/your/path/to/sbnutil/python:$PYTHONPATH`which will add the directory to your current path. Is probably a good idea to add this command to your setup script so it's done every time you setup sbncode. Your PYTHONPATH should be something like `your/path/to/sbnutil/python` plus a load of cvmfs stuff (if you've setup sbncode).
- `initsource.sh` is used to setup things such as sbnanalysis (not needed) or change the version of `ifdhc` as is the case in my file. This file may not be needed at all.

- To actually use project.py, we need an xml script which specifies the fcl you want to run, the number of jobs, resources etc. (see here https://github.com/Thomas-Ham/sbncode/tree/feature/TomHamNue/data/xml)
- The bulk of the xml config consists of different stages, each of which can be run independently. 
- Project.py only seems to be happy if there's one gen stage and the stages are in order (i.e. gen->g4->...). So if you're running a gen_g4 combo stage put it at the  top and/or comment out just the gen stage. (Seems like a somewhat unideal design or maybe i'm just too stupid to know how to work it properly)
- The sbncode tar file may be made by running `make_tar_sbnd.sh choose_a_name.tar`. The tar file then needs to be put on dCache (/pnfs) in particular the /resilient area (see here for more info https://cdcvs.fnal.gov/redmine/projects/fife/wiki/Understanding_storage_volumes)
- `<outdir>` is where your output files go (needs to be on /pnfs)
- `<workdir>` is where your log files go (needs to be on /pnfs)
- `<initsource>` of course runs the `initsource.sh` script and isn't required by default.
- `<blacklist>` if you find a particular site is often performing poorly and/or many jobs are failing there, you can blacklist it here.

More info on running project.py can be found here https://cdcvs.fnal.gov/redmine/projects/larbatch/wiki/User_guide

- Before submitting a big load of jobs, check everything is working. 
Start with `project.py --xml your_chosen_xml_file.xml --stage the_stage_you_want_to_run --check`
- Assuming this is the first time you're running project.py for a given setup it should say something like `/the/path/you/specified/ is empty` (good to make sure this is what you expected)
- Now actually submit jobs with `project.py --xml your_chosen_xml_file.xml --stage the_stage_you_want_to_run --submit`
- Can check their status with `project.py --xml your_chosen_xml_file.xml --stage the_stage_you_want_to_run --status`
- And once they're done if your jobs failed you can again run `project.py --xml your_chosen_xml_file.xml --stage the_stage_you_want_to_run --check` (DON'T do this if you've run a large number of jobs! This untars the tarball containing .out and .err files amongst other things and unfortunately these files are large and will take up all of the space. I.e. lets not open 10k tar files, 99% of which we don't care about.) Hopefully there's some useful info in the .out or .err files..  

- Now we've had some successful jobs, we should be able to see the job summary detailing how much memory etc. was used. Use this info to try and optimise the resources you request (give yourself some wiggle room otherwise things will end up being held) 

- When we run a large number of jobs, use a bash script (and not `project.py --check`) to find the ones that failed and/or missing files (see for example https://github.com/Thomas-Ham/sbncode/blob/feature/TomHamNue/bash_scripts/find_file.sh). Jobs seem to fail in different ways - sometimes a directory is created but contains no file and other times neither the directory or file are made. Make sure you have the number of files/directories that are expected. 

- To make up for the jobs that will inevitably fail or get held, just run some more events if it's for the gen stage and for the later stages just run over the events you found that failed. Need to take care that we're running over the correct files when doing a makeup - math the job that failed to the file in list of input files.
