# MiniRun6_1E19_RHC

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun6_1E19_RHC/

MiniRun6 is a 1E19 POT sample produced with updated backtracking and updated light configuration in larndsim, the new SPINE (ex-mlreco) framework and weights, CAFs placeholders for charge-light matching, CAfs truth maching with edep-sim. 

The edep-sim and Minerva outputs are frozen and kept from MiniRun5.

- Still ~10% of failure in flow assumed due to the hit merging step, still under investigation. The remaining files will be added as soon as it's fixed.

Specific status update specific for MiniRun6 are presented here: 

- For larndsim 
  - Backtracking (see [PR#246](https://github.com/DUNE/larnd-sim/pull/246))
     - Use projected track distance to pixel to decide the range for backtracking
     - Add trajectory fraction in backtracking information
  - Light simulation (see [PR#247](https://github.com/DUNE/larnd-sim/pull/247))
     - Enable sampling from photon t0 from the LUT t0 profile instead of using the average t0
     - Enable measured SiPM model instead of the exponential RLC model
     - Enable pre-calculated normalised time profile instead of calculating it during the simulation (~1E-6 differences in values)
     - Not include first photon arrival time if the setup is not threshold triggered
     - Only allow one light trigger per event
- For ndlar_flow
  - Minor bug fix for light flash making (see [PR#137](https://github.com/DUNE/ndlar_flow/pull/137))
- For Spine [September Workshop presentation](https://indico.fnal.gov/event/65086/contributions/297441/attachments/181155/248364/20240904%202x2%20DUNE-ND%20Prototypes%20Workshop%20-%20SPINE%20Reconstruction.pdf)
- For CAFs [DUNE-doc-31816-v1](https://docs.dunescience.org/cgi-bin/sso/RetrieveFile?docid=31816&filename=CAF_workshop_Sep24.pdf&version=1)

Also see [PicoRun 6.1 file locations and changes](https://github.com/DUNE/2x2_sim/wiki/PicoRun6.1-file-locations).\
Also see [MiniRun 6 known issues](https://github.com/DUNE/2x2_sim/wiki/MiniRun6-era:-Known-issues-and-WIP-features).

## Bugs

All MiniRun6, 6.1, 6.2, and 6.3 files contain light waveforms that are incorrectly stretched in time by a factor of 10.

## CAF files

### FNAL

- `/exp/dune/data/users/noeroy/prod/MiniRun6_1E19_RHC/MiniRun6_1E19_RHC.caf`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6_1E19_RHC/MiniRun6_1E19_RHC.caf/`

## "Snapshots" of upstream inputs


### FNAL

- `/exp/dune/data/users/noeroy/prod/MiniRun6_1E19_RHC/` for Minerva and Spine
- `/pnfs/dune/persistent/users/noeroy/prod/MiniRun6_1E19_RHC/`for the Flow and Larndsim


### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6_1E19_RHC/`


## "Live" upstream inputs

Available at NERSC, but be advised that these are liable to get overwritten during later iterations:

- `/pscratch/sd/d/dunepr/output/MiniRun6/`



## Software versions

https://github.com/DUNE/larnd-sim/tree/MiniRun6-v1

https://github.com/DUNE/ndlar_flow/tree/MiniRun6-v1

https://github.com/DeepLearnPhysics/flow2supera/tree/v4.1.1

https://github.com/DeepLearnPhysics/spine/tree/v0.1.0

https://github.com/DUNE/ND_CAFMaker/tree/v4.6.5

