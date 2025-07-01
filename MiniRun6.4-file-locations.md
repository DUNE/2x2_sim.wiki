# MiniRun6.4_1E19_RHC

MiniRun6.4 is a 1E19 POT sample produced, starting from ndlar-sim, using edepsim output from MiniRun5 based on RHC NuMI flux files. It incorporates updates to larnd-sim (field response in pixel simulation, threshold updates and channel-by-channel thresholding, fix to drift length), ndlar-flow (optical hit-finding improvements, bug fixes), pandora, and flow2supera.

The base directory where stage-specific output is stored is:

`/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.4_1E19_RHC`

Access from web:

[https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun6.4_1E19_RHC](https://portal.nersc.gov/project/dune/data/2x2/simulation/productions/MiniRun6.4_1E19_RHC)


## CAF files on NERSC

`/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.4_1E19_RHC/MiniRun6.4_1E19_RHC.caf_v2`

## CAF files at FNAL

`/exp/dune/data/users/mkramer/prod/MiniRun6.4_1E19_RHC/MiniRun6.4_1E19_RHC.caf_v2`

## Bugs

- TBD

## Software versions

- GENIE: 3.04.00*
- Geant4: 10.7.4* 
- edep-sim: [3.2.0.2x2.1](https://github.com/lbl-neutrino/edep-sim/tree/3.2.0.2x2.1)*
- larnd-sim: [0.4.2](https://github.com/DUNE/larnd-sim/releases/tag/v0.4.2)
- ndlar_flow: 1.2.0.1 + development up to [commit b8cb5ba7d829375b03b1f55a79534234567b8d86](https://github.com/DUNE/ndlar_flow/commit/b8cb5ba7d829375b03b1f55a79534234567b8d86)
- flow2supera: 4.1.6 and 4.1.8 ("_v2" files)
- SPINE: 0.2.3
- Pandora LArRecoND: 1.1.4
- ND_CAFmaker: 4.8.1

``* MR6.4 uses the Genie, Geant4, and edep-sim inputs from MiniRun5.``
