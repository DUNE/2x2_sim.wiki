# MiniRun6.1_1E19_RHC

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun6.1_1E19_RHC/

MiniRun6.1 is a 1E19 POT sample produced with the same configuration as [MiniRun6](https://github.com/DUNE/2x2_sim/wiki/MiniRun6-file-location) with the addition of [discriminator threshold and ref voltages](https://github.com/DUNE/larnd-sim/pull/241/files) more in line with data, but the old response. This is equivalent to a larger batch from PicoRun6.1b

The edep-sim and Minerva outputs are frozen and kept from MiniRun5.

- The hit merger wasn't run on that production so 100% of the files were produced

Specific status update specific for MiniRun6 are presented here: 

## CAF files

### FNAL

- `/exp/dune/data/users/noeroy/prod/MiniRun6.1_1E19_RHC/MiniRun6.1_1E19_RHC.caf`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.1_1E19_RHC/MiniRun6.1_1E19_RHC.caf/`

## "Snapshots" of upstream inputs


### FNAL

- `/exp/dune/data/users/noeroy/prod/MiniRun6.1_1E19_RHC/` for Minerva and Spine
- `/pnfs/dune/persistent/users/noeroy/prod/MiniRun6.1_1E19_RHC/`for the Flow and Larndsim


### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.1_1E19_RHC/`


## "Live" upstream inputs

Available at NERSC, but be advised that these are liable to get overwritten during later iterations:

- `/pscratch/sd/d/dunepr/output/MiniRun6.1/`



## Software versions

https://github.com/DUNE/larnd-sim/tree/MiniRun6.1

https://github.com/DUNE/ndlar_flow/tree/MiniRun6.1

https://github.com/DeepLearnPhysics/flow2supera/tree/v4.1.1

https://github.com/DeepLearnPhysics/spine/tree/v0.1.0

https://github.com/DUNE/ND_CAFMaker/tree/v4.6.5

