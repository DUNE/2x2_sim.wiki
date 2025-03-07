# MiniRun6.1_1E19_RHC

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun6.1_1E19_RHC/

MiniRun6.1 is a 1E19 POT sample produced with the same configuration as [MiniRun6](https://github.com/DUNE/2x2_sim/wiki/MiniRun6-file-location) with the addition of [discriminator threshold and ref voltages](https://github.com/DUNE/larnd-sim/pull/241/files) more in line with data, but the old response. This is equivalent to a larger batch from PicoRun6.1b

The edep-sim and Minerva outputs are frozen and kept from MiniRun5.

- The hit merger wasn't run on that production so 100% of the files were produced

Specific status update specific for MiniRun6 are presented here:

## Bugs

All MiniRun6, 6.1, 6.2, and 6.3 files contain light waveforms that are incorrectly stretched in time by a factor of 10.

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

# MiniRun6.1 systematics production

MiniRun6.1 production that varied the Birks_Ab, Birks_kb, and ionization potential (W_ion) parameters in larnd-sim to +/-1 sigma from their nominal values.
* For Birks_Ab, down=0.78, up=0.82, nominal=0.8 
* For Birks_kb, down=0.040338, up=0.056862, nominal=0.0486
* For W_ion, down=23.1e-6, up=24.1e-6, nominal=23.6e-6

The GENIE and edep-sim inputs are the same as MR5 and produced new files for larnd-sim and the rest of the simulation chain, including CAFs. This production was primarily run at ANL, but for some technical difficulties, the CAF stage is now being performed at NERSC.

Files are available at NERSC and FNAL. In each directory below there is a sub-directory for each stage of the 2x2 simulation (if present on the cluster). For example, Spine can be found in `MiniRun6_Systematics_W_ION_1sig_up.spine`.
 
### NERSC

- `/global/cfs/projectdirs/dune/www/data/2x2/simulation/productions/systematics`

### FNAL
The directory on FNAL do not contain the GENIE or edep-sim inputs; see the MR5 directories for those inputs.
- `/pnfs/dune/persistent/users/arafique/dune/data/2x2/simulation/productions/systematics/MiniRun6_1E18_RHC`
