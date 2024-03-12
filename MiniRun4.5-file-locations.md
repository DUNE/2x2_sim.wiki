# MiniRun4.5_1E19_RHC

https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/

A precursor to MiniRun5, MR4.5 uses the same edep-sim files (including the updated geometry) as MR5, but an older version of larnd-sim (essentially the version used for MR4). MR4.5 mainly serves as a testbed for the integration of the entire chain, including Minerva, reco, and CAF making. We are providing multiple iterations of the CAFs for debugging and analysis development. As of `beta3`, we are able to produce ~940 files out of the 1000-file dataset.

## CAF files

### FNAL

- `/pnfs/dune/persistent/users/mkramer/productions/MiniRun4.5_1E19_RHC/CAF_beta1`
- `/pnfs/dune/persistent/users/mkramer/productions/MiniRun4.5_1E19_RHC/CAF_beta2`
- `/pnfs/dune/persistent/users/mkramer/productions/MiniRun4.5_1E19_RHC/CAF_beta3`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/CAF_beta1`
- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/CAF_beta2`
- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/CAF_beta3`

## "Snapshots" of upstream inputs

Currently (as of `beta3`) we're publishing the flow, mlreco, MINERvA, and GENIE files (i.e. the direct inputs to the CAF maker):

### FNAL

- `/pnfs/dune/scratch/users/mkramer/prod/MiniRun4.5/inputs_beta1`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/inputs_beta1`
- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/inputs_beta2`
- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/inputs_beta3`

## "Live" upstream inputs

Available at NERSC, but be advised that these are liable to get overwritten during later iterations:

- `/pscratch/sd/d/dunepr/output/MiniRun4.5`

## Failure logs

- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/failure_logs_beta2/
- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun4.5_1E19_RHC/failure_logs_beta3/