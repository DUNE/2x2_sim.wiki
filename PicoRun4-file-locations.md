# PicoRun4_1E17_RHC

Reverse horn current, 1E17 total protons on target, 5E13 POT per spill, 10 files, ~200 spills/file, ~2,000 total spills. 100+100 original GENIE files.

The only change (besides statistics) from MiniRun4 is that the GENIE interaction IDs are no longer renumbered. Previously, this renumbering was done in order to get rid of the "gaps" caused by e.g. rock interactions that escape detection. Now, the GENIE ID can be extracted from the final `vertex_id` without any indirection.

## GENIE files (ghep, RooTracker)

### FNAL

- `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.nu/GENIE`
- `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.rock/GENIE`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.nu/GENIE`
- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.rock/GENIE`

### Web

- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.nu/GENIE/
- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.rock/GENIE/

## edep-sim spill files, 2x2 + MINERvA, ROOT format (for use by MINERvA software)

FNAL: `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.spill/EDEPSIM_SPILLS`

NERSC: `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.spill/EDEPSIM_SPILLS`

Web: https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.spill/EDEPSIM_SPILLS/

## larnd-sim files

FNAL: `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.larnd/LARNDSIM`

NERSC: `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.larnd/LARNDSIM`

Web: https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.larnd/LARNDSIM/

## ndlar_flow files

FNAL: `/pnfs/dune/tape_backed/users/mkramer/prod/PicoRun4/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.flow/FLOW`

NERSC: `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.flow/FLOW`

Web: https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.flow/FLOW/

## Validation plots

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4_1E17_RHC/PicoRun4_1E17_RHC.plots/PLOTS/