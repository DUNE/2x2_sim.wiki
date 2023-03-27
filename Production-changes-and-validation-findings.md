# "MiniRun3"

## Planned changes

* [Andrew] include truth information from Andrew
* [Matt]   update event ID scheme as discussed in calibration channel -- flux file, nu or rock, random seed, event ID from edep-sim
* * How to incorporate triggers / markers / spill IDs? (longer term question)
* * Clarify: edep-sim "events" vs "built" events
* [Kevin]  [Yifan has a "bug" fix request for the true information edit in larnd-sim here https://github.com/DUNE/larnd-sim/blob/master/cli/simulate_pixels.py#L254-L256
* * this was done because the rest of the simulation expects the event to start at t0=0 and then an event time is assigned separately at the end
* [Matt]   ndlar_flow step
* [Matt]   run validation automatically?
* [Yifan]  update the light configuration to what Module 1-3 used
* * Livio said in 2x2 all the LRS will be run with 62.5MHz, (16bit or 14bit to be confirmed) not 100MHz as currently configured by default in larnd-sim. The length of the readout window is undecided, but will be the same for all the modules. They intend to keep the readout window long so to capture delayed decay Michel or so, but the constraint would be data size. The longest limit for LRS readout window is 16.384 us.
* * point install_larnd_sim.sh to version with new light config
* [Yifan]  (check on) the new LUT
* * point simulate_pixels.py to new LUT
* [Matt] Larger files
* [Matt] FHC
* [Matt] edep-sim: Don't save events with empty SegmentDetectors
* * pi0s?
* [Matt] larnd-sim: Allow fixed random seed (for reproducibility)
* * Currently always does `SEED = int(time())`
* * Verify that this actually makes larnd-sim reproducible

# MiniRun4

Full 10 weeks up to larnd-sim? Depending on validation findings.

* ndlar_flow
* * t0 / charge-light assoc
* * truth
* * fuzziness