# PicoRun6.1

PR6.1 is a small sample for testing [discriminator threshold and ref voltages](https://github.com/DUNE/larnd-sim/pull/241/files) more in line with data.

1E17 POT RHC, 10 files through ndlar-flow, MR5 edep-sim inputs

All files under `/global/cfs/cdirs/dune/www/data/2x2/simulation/productions/PicoRun6.1_1E17_RHC`

## PicoRun6.1a

Aside from the modified threshold and voltages, same configuration as MiniRun6.

Note: As in MR6, the new field response is used, but the time window/padding isn't large enough for it, so these files should be considered suspect (as should MR6).

## PicoRun6.1b

Old field response (as used in MR5 and earlier)

## PicoRun6.1c

New field response with correct time window.