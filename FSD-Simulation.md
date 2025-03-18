# FSD cosmic simulation

Cosmic ray simulation for the FSD based on CORSIKA generated air showers.

## FSD_CosmicRun1 (charge-only)

Web link:
[https://portal.nersc.gov/project/dune/data/FSD/simulation/FSD_CosmicRun1/](https://portal.nersc.gov/project/dune/data/FSD/simulation/FSD_CosmicRun1/)

NERSC dir:
`/global/cfs/projectdirs/dune/www/data/FSD/simulation/FSD_CosmicRun1/`

This run is a charge-only simulation sample (light simulation to follow) up to and including the ndlar-flow stage. A total of 468 flow files are available after a ~10% failure rate in the edep-sim and larnd-sim processing.

### Known issues and crashes
* Segfault in edep-sim simulation for ~30 files. Most likely related to something in the geometry description.
* CUDA segfault (?) in larnd-sim. Fails at the following line but at a different point each time:
```
  File "/pscratch/sd/c/cuddandr/fsd_sim/run-larnd-sim/larnd-sim/cli/simulate_pixels.py", line 1091, in run_simulation
    pixels_tracks_signals = cp.zeros(len(detector.TIME_TICKS) * int(num_backtrack.sum()))
                                                                ^^^^^^^^^^^^^^^^^^^^^^^^
```