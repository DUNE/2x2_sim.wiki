Web links are provided here, but they can be converted to paths on the NERSC filesystem by replacing https://portal.nersc.gov/project/dune/data with `/global/cfs/cdirs/dune/www/data`.

Kludge of the day: Files can be bulk downloaded via wget using, e.g., `wget -r -nH --cut-dirs=8 --no-parent --reject="index.html*" --reject="robots.txt" https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd/LARNDSIM/`

Please see [this page](https://github.com/lbl-neutrino/2x2_sim/wiki/Production-changes-and-validation-findings#file-format-differences) for important differences from the MiniRun2 files.

# RHC, default thresholds

## GENIE files

- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.nu/GENIE/
- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.rock/GENIE/

Fermilab:
- `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC.nu/GENIE`
- `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC.rock/GENIE`

## edep-sim spill files, 2x2 + MINERvA, ROOT format (for use by MINERvA software)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.spill/EDEPSIM_SPILLS/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.spill`

## edep-sim spill files, 2x2 + MINERvA, HDF5 format (for beam window studies)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.convert2h5.withMinerva/EDEPSIM_H5/

## edep-sim spill files, 2x2-only, HDF5 format, "v3"

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.convert2h5_v3/EDEPSIM_H5/

Timing precision bug fixed

## larnd-sim files v1 ("MiniRun3B")

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd/LARNDSIM/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd`

## larnd-sim files v2 ("MiniRun3C,D")

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd_v2/LARNDSIM/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.larnd_v2`

Fixed bug where early packets would appear near the end of the file, alongside the post-timestamp-rollover packets. This was causing downstream confusion in the ndlar_flow event builder, leading e.g. to the wrong t0 (and therefore drift coordinates) for some events.

## ndlar_flow files v1

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow/FLOW/

## ndlar_flow files v2

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v2/FLOW/

Added GENIE summary in `mc_truth/interactions`. Fixed refs from `calib_prompt_hits` to `packets`

## ndlar_flow files v3

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v3/FLOW/

Added `calib_final_hits` with merged "fuzzy" hits. Refs to other datasets still a work in progress.

## ndlar_flow files v4 ("MiniRun3B")

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v4/FLOW/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v4`

Fixed refs from `calib_prompt_hits` to `calib_final_hits`, and from `interactions` to `tracks` and `trajectories`. Removed unintended x <-> z swapping and y offset in MC truth coordinates; the MC truth is now identical to what larnd-sim sees.

## ndlar_flow files v5 ("MiniRun3C")

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v5/FLOW/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v5`

Based on v2 larnd-sim files. Added GENIE particle stack.

## ndlar_flow files v6 ("MiniRun3D")

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v6/FLOW/

Fermilab: `/pnfs/dune/tape_backed/users/mkramer/prod/MiniRun3/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.flow_v6`

Fixed refs between `calib_final_hits` and `calib_prompt_hits`. Changed position and energy units in these datasets to cm (from mm) and MeV (from GeV), to be consistent with the units in the truth datasets etc.

## Validation plots (first spin)

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3_1E19_RHC.plots/PLOTS/

## Validation plots ("MiniRun3C")

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3C_1E19_RHC.plots/PLOTS/

These PDFs should load much faster than the previous ones.

## Validation plots ("MiniRun3D")

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun3_1E19_RHC/MiniRun3D_1E19_RHC.plots/PLOTS/