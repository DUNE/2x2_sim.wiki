# MiniRun3

## Planned changes

* **DONE** [Andrew] include truth information from Andrew
* **DONE** [Matt]   update event ID scheme as discussed in calibration channel -- flux file, nu or rock, random seed, event ID from edep-sim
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
* **DONE** [Matt] Larger files
* * run-hadd step before spill building
* [Matt] FHC
* **DONE** [Matt] edep-sim: Don't save events with empty SegmentDetectors
* * pi0s? Now treated like gammas and neutrons in `MarkTrajectories`
* * new container: `docker:mjkramer/sim2x2:genie_edep.LFG_testing.20230228.v2`
* **DONE-ISH** [Kevin] larnd-sim: Allow fixed random seed (for reproducibility)
* * `--seed` added; no longer always does `SEED = int(time())`
* * Verify that this actually makes larnd-sim reproducible
* **DONE** [Matt] Add `event_times` to h5 file
* * Added as `t_vert` and `t_spill` in `vertices` dataset
* [Livio/Yifan] Update gains and thresholds for light system (based on Module 3 data)
* * Verify that it fixes the issues that Angela found
* [Matt] Rename `eventID` to `vertexID` in the HDF5 files
* Rerun ndlar_flow on MiniRun3 as soon as improvements are implemented; don't wait for MiniRun4

## File format differences
* Each spill is now 5E13 POT instead of 6.5E13
* edep-sim singles files (nu and rock) only contain events that leave hits in sensitive detectors
* edep-sim singles files contain sequential event IDs
* * Rewritten from the original GENIE event IDs so we don't have "gaps" from all of the (rock) events that leave no hits
* * Pass-thru GENIE tree contains consistently rewritten EvtNum, equal # of entries to EDepSimEvents
* RunId is now consecutive and unique (within the nu and rock chains), encodes flux file ID and random seed
* * RunId 12345 exists for both the rock and nu chain; individual (pre-hadd) singles file uniquely ID'd by e.g. (12345, "rock")
* edep-sim spill files no longer map 1-to-1 to (rock, nu) pairs of singles files
* * Now we hadd singles files together before spill building. Previously: 10,240 spill files. Now: 1,024.
* edep-sim spill files (in ROOT format) contain rewritten RunIds ("TaggedRunIds") to distinguish nu from rock
* * TaggedRunId = RunId + (1E9 if rock else 0); still stored in the RunId field of TG4Event
* edep-sim spill ROOT files now contain "absolute" timing, with spills separated by 1.2s
* * Previously clock was reset to zero for each spill; 1.2s separation was applied in HDF5 converter
* Spill IDs are now globally unique
* * SpillID = 1E3 * SpillFileID + SpillIndexWithinFile
* * Roughly speaking, SpillFileID is, e.g., RunId / 10, assuming we hadd 10 singles files at a time before spillbuilding
* * In other words, SpillFileID runs from 0 to NumberOfSpillFiles-1
* * SpillIndexWithinFile runs from 0 to NumberOfSpillsInFile-1
* In the HDF5 files, eventID is now called vertexID, to avoid confusion with the events from the (flow) event builder
* The vertexID is 64 bits, and is calculated as 1E6 * TaggedRunId + EdepSimEventId
* HDF5 trackIDs are renumbered (from the original edep-sim TrackIds) to be unique within each file
* * Start from 0, increase monotonically within the file (and hence within each spill)
* * All references (e.g. to parent track ID; from hit segments) updated accordingly
* * Original edep-sim track ID stored as `local_trackID` 
* edep-sim HDF5 files and larnd-sim files now contain GENIE pass-thru

### Proposed changes to eventID and trackID

Problem: The `EventId` field of `TG4Event` is 32 bits. For 2.5E20 POT, we should be able to fit all of the events into 32 bits. But as we scale up to 1E22 POT, we will run out of bits.

1E22 POT ~ 2E8 spills, say 100 events (mostly rock muons) per spill, then 2E10 events. 32 bits can fit ~4E9. Even if 100 events/spill is excessive, there's also the inefficiency of bit packing. So in the end, we need more bits.

In the edep-sim ROOT files, we can change the format of TG4Event such that the EventId is 64 bits. However, this would be an incompatible change to the file format, which would have to be annoyingly accomodated by everyone who wants to read the files. A better solution would be make use of the RunId field. We're already doing this with the singles files, where the RunId encodes the flux file ID and the random seed.

On the other hand, for the HDF5 files, it is much more convenient to have a globally unique event ID in the truth datasets. This allows arrays to be event-sliced with just one condition (on eventID) instead of two (on eventID and runID). Fortunately, it is easy for us and for e.g. mlreco to just change one entry in a dtype from 'u4' to 'u8'.

So the proposal is as follows. Note that "global" here means "across all files in the production":

* As previously planned (and already implemented), each pre-hadd singles files will have monotonic zero-based eventIDs and a constant RunId calculated from the flux file and random seed. After hadding, the singles files will contain repeated eventIDs, but (globally*) unique tuples of (runID, eventID). *Note that each "globally unique" tuple will actually be repeated twice, once in the nu sample and once in the rock sample.
* During spill building, the eventID will remain unchanged, while the RunId will be updated (by adding 1E9, if rock) to indicate whether the event came from a nu file or a rock file. Thus, within the spill files, the tuples of (runID, eventID) are globally unique. Each spill file will be assigned a global SpillFileID (zero-based monotonic), and global SpillIDs will be calculated as (1E3*SpillFileID + LocalSpillID).
* * This will work for 1E22 POT as long as each spill file contains < 1000 spills (< 5E16 POT). E.g., for 1E22 POT total, and 1E16 POT per spill file, we have 1E6 spill files; then max(SpillID) ~ 1E9, which fits into an int.)
* During HDF5 conversion, the SpillID is copied over unchanged, while the RunID and (previous) EventID are combined into a 64-bit global EventID.
* Also during HDF5 conversion, the trackID (which, in edep-sim format, counts from zero within each event) is rewritten to be unique within the file (and monotonic within each spill). The same update is made to all references to trackIDs, include the parent of each track, and the contributors to each hit. A `local_trackID` field is added containing the original trackID, for ease of future backtracking.
* * Reason: Having a unique trackID (within each file) makes it easier to do cross-referencing. A globally unique trackID would also be possible, but would require some cleverness in order to select the right bits from the 64-bit EventID and (event-local) TrackID.


# MiniRun4

Full 10 weeks up to larnd-sim? Depending on validation findings.

* ndlar_flow
* * “Fuzziness”: Merging of inductive hits
* * * Prototype from Peter, port from module0_flow to ndlar_flow (Kevin)? Need to deal with neighboring channels.
* * * Longer term: Induction modeling in reco, not hit merging
* * [Andrew] Truth propagation
* * Finer-grained charge-light association (better t0 in pileup situations)
* [Alex?] Optimize beam window for rock GENIE
* * Also investigate GENIE’s GeomVolSelectorRockBox?
* Verify GENIE / edep-sim reproducibility