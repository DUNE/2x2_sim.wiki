# PicoRun4.2_1E17_RHC

Based on [PicoRun4.1](https://github.com/DUNE/2x2_sim/wiki/PicoRun4-file-locations), but with a [fix](https://github.com/lbl-neutrino/edep-sim/commit/7e827cf7e65a77e2a3de6baf3e32a14aeed8116b) to the pass-through GENIE tree (`DetSimPassThru/gRooTracker`) in the edep-sim files. In the previous PicoRun, the pass-through tree contained the first *N* events of the file, where *N* is the number of events that deposit energy in a detector volume. What we actually wanted were those *N* detectable events, not the first *N* events. (In other words, the tree had the right length, but the wrong events.)

This PicoRun was mainly used for testing the CAF maker.

## File locations

### FNAL

- `/dune/data/users/mkramer/prod/PicoRun4.2_1E17_RHC_OldGeom`

### NERSC

- `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun4.2_1E17_RHC`

### Web

- https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/PicoRun4.2_1E17_RHC/