# MiniRun6.4_1E19_FHC

MiniRun6.4 is a 1E19 POT sample produced, starting from ndlar-sim, using edepsim output from MiniRun5 based on RHC NuMI flux files. It incorporates updates to larnd-sim (field response in pixel simulation, threshold updates and channel-by-channel thresholding, fix to drift length), ndlar-flow (optical hit-finding improvements, bug fixes), pandora, and flow2supera.


## CAF files on NERSC

`/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.4_1E19_RHC/run-cafmaker/MiniRun6.4_1E19_RHC.caf_v2`


## Stage-specific subdirectories

The base directory where output is stored is:

``/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/MiniRun6.4_1E19_RHC``

Index runs from `0000000` to `0000999`.

* larnd-sim: `run-larnd-sim/MiniRun6.4_1E19_RHC.larnd/LARNDSIM/0000000/MiniRun6.4_1E19_RHC.larnd.[index].LARNDSIM.hdf5`

* ndlar_flow: ``run-ndlar-flow/MiniRun6.4_1E19_RHC.flow/FLOW/0000000/MiniRun6.4_1E19_RHC.flow.[index].FLOW.hdf5``

* pandora: ``run-pandora/MiniRun6.4_1E19_RHC.pandora/LAR_RECO_ND/0000000/MiniRun6.4_1E19_RHC.pandora.[index].LAR_RECO_ND.root``

* flow2supera (v4.1.8): ``run-mlreco/MiniRun6.4_1E19_RHC.flow2supera_v2/LARCV/0000000/MiniRun6.4_1E19_RHC.flow2supera_v2.[index].LARCV.root``

* SPINE: ``run-mlreco/MiniRun6.4_1E19_RHC.spine_v2/MLRECO_SPINE/0000000/MiniRun6.4_1E19_RHC.spine_v2.[index].MLRECO_SPINE.hdf5``

* CAF: ``run-cafmaker/MiniRun6.4_1E19_RHC.caf_v2/CAF``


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
