# MiniRun3

## Planned changes

* **DONE** [Andrew] include truth information from Andrew
* **WIP** [Matt]   update event ID scheme as discussed in calibration channel -- flux file, nu or rock, random seed, event ID from edep-sim
* * Convert "event-local" trackIDs to file-local IDs; add separate `event_local_trackID` to enable backtracking
* * How to incorporate triggers / markers / spill IDs? (longer term question)
* * Clarify: edep-sim "events" vs "built" events
* **DONE** [Matt] Move spill period timing upstream to edep-sim spill ROOT files
* **DONE** [Kevin]  [Yifan has a "bug" fix request for the true information edit in larnd-sim here https://github.com/DUNE/larnd-sim/blob/master/cli/simulate_pixels.py#L254-L256
* * this was done because the rest of the simulation expects the event to start at t0=0 and then an event time is assigned separately at the end
* [Matt]   ndlar_flow step
* [Matt]   run validation automatically?
* **DONE** [Yifan]  update the light configuration to what Module 1-3 used
* * Livio said in 2x2 all the LRS will be run with 62.5MHz, (16bit or 14bit to be confirmed) not 100MHz as currently configured by default in larnd-sim. The length of the readout window is undecided, but will be the same for all the modules. They intend to keep the readout window long so to capture delayed decay Michel or so, but the constraint would be data size. The longest limit for LRS readout window is 16.384 us.
* * point install_larnd_sim.sh to version with new light config
* **DONE** [Yifan]  (check on) the new LUT
* * point simulate_pixels.py to new LUT
* **WIP** [Matt] Larger files
* * hadd step before spill building
* [Matt] FHC
* **DONE** [Matt] edep-sim: Don't save events with empty SegmentDetectors
* * pi0s? Now treated like gammas and neutrons in `MarkTrajectories`
* * new container: `docker:mjkramer/sim2x2:genie_edep.LFG_testing.20230228.v2`
* **DONE-ISH** [Kevin] larnd-sim: Allow fixed random seed (for reproducibility)
* * `--seed` added; no longer always does `SEED = int(time())`
* * Verify that this actually makes larnd-sim reproducible
* [Matt] Add `event_times` to h5 file

## File format differences
* Each spill is now 5E13 POT instead of 6.5E13
* edep-sim singles files (nu and rock) only contain events that leave hits in sensitive detectors
* edep-sim singles files contain sequential event IDs
* * Rewritten from the original GENIE event IDs so we don't have "gaps" from all of the (rock) events that leave no hits
* * Pass-thru GENIE tree contains consistently rewritten EvtNum, equal # of entries to EDepSimEvents
* edep-sim spill files no longer map 1-to-1 to (rock, nu) pairs of singles files
* * ~Now we chain together singles files when spill building. Previously: 10,240 spill files. Now: 1,024.~
* * Now we hadd singles files together before spill building. RunID is unique for each singles file. Previously: 10,240 spill files. Now: 1,024.
* edep-sim spill files (and everything downstream) contain rewritten event IDs that are globally unique (within the production)
* * bit-shifted function of (isRock, fluxFileID, randomSeed, eventIDfromSinglesFile)
* * note that each singles file is parameterized by (isRock, fluxFileID, randomSeed)
* edep-sim spill ROOT files now contain "absolute" timing, with spills separated by 1.2s
* * Previously clock was reset to zero for each spill; 1.2s separation was applied in HDF5 converter
* edep-sim HDF5 files and larnd-sim files now contain GENIE pass-thru
* Spill IDs now start from 0, not 1

# MiniRun4

Full 10 weeks up to larnd-sim? Depending on validation findings.

* ndlar_flow
* * t0 / charge-light assoc
* * truth
* * fuzziness
* Optimize beam window for rock GENIE
* Verify GENIE / edep-sim reproducibility