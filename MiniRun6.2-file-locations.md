# MiniRun6.2_1E19_RHC

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun6.2_1E19_RHC/

MiniRun6.2 is a 1E19 POT sample produced with the same configuration as [MiniRun6.1](https://github.com/DUNE/2x2_sim/wiki/MiniRun6.1-file-locations) with the addition of Stephen's filter and Sindhu's minor correction to FLOW, Minor modifications to SPINE and the addition of Pandora Reco

The edep-sim and Minerva outputs are frozen and kept from MiniRun5.
Larnd-sim is taken from MiniRun6.1

- The hit merger wasn't run on that production so 100% of the files were produced

Specific status update specific for MiniRun6.2 are presented here: 

## Bugs

All MiniRun6, 6.1, 6.2, and 6.3 files contain light waveforms that are incorrectly stretched in time by a factor of 10.

## CAF files

### FNAL

- `/exp/dune/data/users/noeroy/prod/MiniRun6.2_1E19_RHC/MiniRun6.2_1E19_RHC.caf`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.2_1E19_RHC/MiniRun6.2_1E19_RHC.caf/`

## "Snapshots" of upstream inputs


### FNAL

- `/exp/dune/data/users/noeroy/prod/MiniRun6.2_1E19_RHC/` for Spine and Pandora
- `/pnfs/dune/persistent/users/noeroy/prod/MiniRun6.2_1E19_RHC/`for Flow 

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.2_1E19_RHC/`


## "Live" upstream inputs

Available at NERSC, but be advised that these are liable to get overwritten during later iterations:

- `/pscratch/sd/d/dunepr/output/MiniRun6.2/`



## Software versions


https://github.com/DUNE/ndlar_flow/tree/MiniRun6.2

https://github.com/DeepLearnPhysics/flow2supera/tree/v4.1.4

https://github.com/PandoraPFA/LArRecoND/tree/v01-01-03

https://github.com/DeepLearnPhysics/spine/tree/v0.2.0

https://github.com/DUNE/ND_CAFMaker/tree/v4.8.0


