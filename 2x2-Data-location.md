**2x2 Data \- 2024 July**  
**Run period:** July 8, 2024 \- July 12, 2024  
**Electric field setup:** nominal field 0.5 kV/cm  
**Beam-on triggers (forward to pacman io\_group 5):** trigger on NuMI spill   
**Beam-off triggers (forward to pacman io\_group 6):** trigger on light threshold, dominated by cosmic activities\
https://portal.nersc.gov/project/dune/data/2x2/

See also: [Runs database](https://github.com/DUNE/2x2_sim/wiki/Runs-database)

**V10** 

Location at NERSC:
- /global/cfs/cdirs/dune/www/data/2x2/reflows/v10
- https://portal.nersc.gov/project/dune/data/2x2/reflows/v10/

ndlar_flow version used: 1.4.0

**V9**  
**Files location:**

- [Sandbox period](https://portal.nersc.gov/project/dune/data/2x2/sandbox/v9)  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v9
- [Full dataset](https://portal.nersc.gov/project/dune/data/2x2/reflows/v9)  
  /global/cfs/cdirs/dune/www/data/2x2/reflows/v9

**ndlar\_flow version:** v1.3.0

**V8**  
**Files location:**

- Sandbox period | charge/light merged | all events  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v8/flow
- Full dataset | charge/light merged | all events  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v8

**Statistics:**

- 985 files completed, out of 1137
- [40 files](https://portal.nersc.gov/project/dune/data/2x2/nearline/flowed_charge/REFLOW/v8/failures.crashed.txt) crashed
- [112 files](https://portal.nersc.gov/project/dune/data/2x2/nearline/flowed_charge/REFLOW/v8/failures.2slow.txt) failed to complete even in 8 hours
- 40 + 112 = [152 failures](https://portal.nersc.gov/project/dune/data/2x2/nearline/flowed_charge/REFLOW/v8/failures.2slow.txt) in total

**ndlar\_flow version:** v1.2.2

**Changes compared to the previous version:**

- ADC droop calibration
- New SiPM hit finder
- Event builder updates (more relevant for FSD than 2x2)
- Channel-by-channel thresholds NOT included; will be in immediately upcoming reflow

**V7**  
**Files location:**

- Sandbox period | charge/light merged | all events  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v7/flow
- Full dataset | charge/light merged | all events  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v7  

**ndlar\_flow version:** v1.1.1

**Changes compared to the previous version:**

- ExtTrig-based charge event builder now uses LRS threshold triggers as well as beam triggers
- As a consequence, now almost all light events are being matched to charge events
- ExtTrig event builder now includes hits from 7 usec preceding trigger signal (thanks Billy)

**V6.1**  
**Files location:**

- Sandbox period | charge/light merged | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v6.1/flow.beam_only
- Sandbox period | charge/light merged | full files (including beam on and off triggers)  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v6.1/flow

**ndlar\_flow commit:** 603ce41d7600a3a7a93604840e7e1e99f57b5e45

**Changes compare to the previous version:**

- Charge/light matching
- Charge noise filter
- Light calibration
- Charge gain taken from datasheet


**V5**  
**Files location:**

- All charge flow files | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v5\_beam\_only/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v5\_beam\_only/beam/july10\_2024/nominal\_hv  
- All charge flow files | full files (including beam on and off triggers)  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v5/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v5/beam/july10\_2024/nominal\_hv  
- All light flow files  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_light/REFLOW/v5

**ndlar\_flow commit:** af6415fa9c8bb8f1d919aea9159dbf62cf420a8b

**Changes compare to the previous version:**

- Add Timestamp calibration to account for pacman clock drift   
- Updates in light channel mapping  
- Minor updates in flash making


**V4**  
**Files location:**

- Sandbox charge flow files | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v4/charge\_data/flow\_files\_beam\_only  
- Sandbox charge flow files | full files (including beam on and off triggers)  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v4/charge\_data/flow\_files  
- Sandbox light flow files  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v4/light\_data/flow\_files

- All charge flow files | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v4\_beam\_only/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v4\_beam\_only/beam/july10\_2024/nominal\_hv  
- All charge flow files | full files (including beam on and off triggers)  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v4/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v4/beam/july10\_2024/nominal\_hv  
- All light flow files  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_light/REFLOW/v4

**ndlar\_flow commit:** eceee488856ef38a85ca3ade0af1934ecc147ef4

**Changes compare to the previous version:**

- Use correct channel for pedestal substraction (now using network-agnostic and base-10 unique IDs)  
- Light channel mapping updates updates  
- Inclusion of the calib\_final\_hits dataset  


**V3**  
**Files location:**

- All charge flow files | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v3\_beam\_only/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v3\_beam\_only/beam/july10\_2024/nominal\_hv


  
**ndlar\_flow commit:** 294c1086f29450c15acccf11d65a6ae1bdca6b82

**Changes compare to the previous version:**

- Fixed the pedestal lookup (still using network-dependent base-2 unique IDs)


**V2**  
**Files location:**

- Sandbox charge flow files | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v2/charge\_data/flow\_files\_beam\_only  
- Sandbox charge flow files | full files (including beam on and off triggers)  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v2/charge\_data/flow\_files  
- Sandbox light flow files  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v2/light\_data/flow\_files

- All charge flow files | beam-only (Same as v1)  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v2\_beam\_only/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v2\_beam\_only/beam/july10\_2024/nominal\_hv  
- All charge flow files | full files (including beam on and off triggers) (Same as v1)  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v2/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v2/beam/july10\_2024/nominal\_hv


  
**ndlar\_flow commit:** 5f4265dc56d8c28546dcbe2dbdd6e3f0defdaf0b

**Changes compare to the previous version:**

* Same flow files as v1, but in the context of sandbox v2, which (unlike sandbox v1) has the correct set of MINERvA files for the sandbox time period


**V1**  
**Files location:**

- Sandbox charge flow files | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v1/charge\_data/flow\_files\_beam\_only  
- Sandbox charge flow files | full files (including beam on and off triggers)  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v1/charge\_data/flow\_files  
- Sandbox light flow files  
  /global/cfs/cdirs/dune/www/data/2x2/sandbox/v1/light\_data/flow\_files

- All charge flow files | beam-only  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v1\_beam\_only/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v1\_beam\_only/beam/july10\_2024/nominal\_hv  
- All charge flow files | full files (including beam on and off triggers)  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v1/beam/july8\_2024/nominal\_hv  
  /global/cfs/cdirs/dune/www/data/2x2/nearline/flowed\_charge/REFLOW/v1/beam/july10\_2024/nominal\_hv

**ndlar\_flow commit:** 5f4265dc56d8c28546dcbe2dbdd6e3f0defdaf0b

**Notes:**

- Reduced sync noise cut from 100 milliseconds to 10 microseconds  
- Switched beam trigger IO group from 4 to 5
