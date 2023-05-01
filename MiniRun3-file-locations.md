Web links are provided here, but they can be converted to paths on the NERSC filesystem by replacing https://portal.nersc.gov/project/dune/data with `/global/cfs/cdirs/dune/www/data`.

Kludge of the day: Files can be bulk downloaded via wget using, e.g., `wget -r -nH --cut-dirs=8 --no-parent --reject="index.html*" --reject="robots.txt" https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd/LARNDSIM/`

Please see [this page](https://github.com/lbl-neutrino/2x2_sim/wiki/Production-changes-and-validation-findings#file-format-differences) for important differences from the MiniRun2 files.

# RHC, default thresholds

## edep-sim spill files, ROOT format (for MINERvA)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.spill/EDEPSIM_SPILLS/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.spill`

## edep-sim spill files, HDF5 format (2x2 + MINERvA)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.convert2h5.withMinerva/EDEPSIM_H5/

## larnd-sim files

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd/LARNDSIM/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd`

## ndlar_flow files (v1)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow/FLOW/

## ndlar_flow files (v2)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v2/FLOW/

Added GENIE summary in `mc_truth/interactions`. Fixed refs from `calib_prompt_hits` to `packets`

## ndlar_flow files (v3)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v3/FLOW/

Added `calib_final_hits` with merged "fuzzy" hits. Refs to other datasets still a work in progress.

## ndlar_flow files (v4)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v3/FLOW/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v4`

Fixed refs from `calib_prompt_hits` to `calib_final_hits`, and from `interactions` to `tracks` and `trajectories`. Removed unintended x <-> z swapping and y offset in MC truth coordinates; the MC truth is now identical to what larnd-sim sees.

## Validation plots

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.plots/PLOTS/