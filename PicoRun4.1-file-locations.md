# PicoRun4.1_1E17_RHC

Based on [PicoRun4](https://github.com/DUNE/2x2_sim/wiki/PicoRun4-file-locations), but with the change that the GENIE (ghep) files now specify the "run number" in `NtpMCTreeHeader::runnu`. This run number is the so-called `TaggedRunId` [described here](https://github.com/DUNE/2x2_sim/wiki/Production-changes-and-validation-findings#file-format-differences), i.e. `FileCounter + (IsRock ? 1E9 : 0)`. This same value is also stored in the `TG4Event::RunId` of all of the edep-sim ROOT files. (Previously, for the pre-spill-building "singles" files from edep-sim, the `RunId` was just the `FileCounter`, and the 1E9 offset for rock "runs" was not added until the spill-building stage.)

**Other (breaking) changes**

HDF5 filenames now end in `.hdf5` instead of `.h5`. This is the convention of DUNE.

GENIE filenames now end in, e.g. `00123.GHEP.root`, rather than the previous `00123.0.ghep.root`, for consistency with the convention used everywhere else in 2x2_sim.

## GENIE files (ghep, RooTracker)

### FNAL

- `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.nu/GENIE`
- `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.rock/GENIE`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.nu/GENIE`
- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.rock/GENIE`

### Web

- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.nu/GENIE/
- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.rock/GENIE/

## edep-sim spill files, 2x2 + MINERvA, ROOT format (for use by MINERvA software)

FNAL: `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.spill/EDEPSIM_SPILLS`

NERSC: `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.spill/EDEPSIM_SPILLS`

Web: https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.spill/EDEPSIM_SPILLS/

## larnd-sim files

FNAL: `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.larnd/LARNDSIM`

NERSC: `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.larnd/LARNDSIM`

Web: https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.larnd/LARNDSIM/

## ndlar_flow files

FNAL: `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.flow/FLOW`

NERSC: `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.flow/FLOW`

Web: https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.flow/FLOW/

## Validation plots

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4.1_1E17_RHC/PicoRun4.1_1E17_RHC.plots/PLOTS/
