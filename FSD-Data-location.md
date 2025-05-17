# FSD reflows

See also:
- [Run log](https://docs.google.com/spreadsheets/d/1Ud07SpMUjvqOGz_cLeN39IEdSDvmPwirIFvAnUDWkU0)
- [Run DB](https://github.com/DUNE/2x2_sim/wiki/Runs-database)

## v3

Location at NERSC:
- /global/cfs/cdirs/dune/www/data/FSD/reflows/v3
- https://portal.nersc.gov/project/dune/data/FSD/reflows/v3/

ndlar_flow version used: 1.4.0

## v2

Location at NERSC:
- /global/cfs/cdirs/dune/www/data/FSD/reflows/v2
- https://portal.nersc.gov/project/dune/data/FSD/reflows/v2/

ndlar_flow version used: 1.3.0

## v1

Location at NERSC:
- /global/cfs/cdirs/dune/www/data/FSD/reflows/v1
- https://portal.nersc.gov/project/dune/data/FSD/reflows/v1/

ndlar_flow version used: 1.2.0

Changes since nearline flow: The event building changes are discussed in https://github.com/DUNE/ndlar_flow/pull/159 . They should resolve the event splitting/duplication, but at the cost of a potentially wrong t0 for tracks that arrive during a previous track's drift window. What we really need is a robust algorithm for associating the right t0 to hits. The event builder should also now be assigning the correct timestamps to hits in the case of a missing PPS sync. Other than the changes to the event builder, we've got better pedestals, the latest pixel geometry, drift velocities calculated file-by-file from the HV setting, and propagation of timestamp packets to the output.