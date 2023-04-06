## MC Truth (aka GENIE)

The MC truth is organized as two datasets: one for event summary information (the `genie_hdr`) and one for the particle stack (the `genie_stack`). This is a short explanation of the variables in each and their units (if applicable).

### Event summary info (`genie_hdr`)

There is one entry per GENIE interaction in the array.

+ `spillID`: the spill ID number (TODO: add more info)
+ `eventID`: the event ID number (TODO: add more info)
+ `vertex`: the position of the interaction vertex (x,y,z,t) in [cm]
+ `target`: the Z value of the struck nucleus
+ `isCC`: True if charged-current event, False if neutral-current event
+ `isXYZ`: boolean flags for identifying interaction types, which come from the GENIE reaction string, and are mutually exclusive; currently supported types:
    * `isQES` : quasi-elastic
    * `isMEC` : meson-exchange current (also known as multi-nucleon)
    * `isRES` : resonant pion production
    * `isDIS` : deep inelastic scattering
    * `isCOH` : coherent scattering
+ `Enu` : incident neutrino energy in [MeV]
+ `nu_4mom` : incident neutrino 4-momentum vector (px, py, pz, E) in [MeV]
+ `nu_pdg` : incident neutrino PDG code
+ `Elep` : outgoing lepton energy in [MeV]
+ `lep_mom` : outgoing lepton momentum in [MeV]
+ `lep_ang` : angle between the outgoing lepton and the neutrino beam direction in [degrees]
+ `lep_pdg` : outgoing lepton PDG code
+ `q0` : energy transfer in [MeV]
+ `q3` : magnitude of the momentum transfer in [MeV]
+ `Q2` : 4-momentum transfer squared in [MeV^2]
+ `x` : bjorken x, defined as Q^2 / (2 * nucleon_mass * q0) where the nucleon mass is simply the proton mass
+ `y` : inelasticity y, defined as 1 - (Elep / Enu)

### Particle stack (`genie_stack`)

There is one entry per particle in the array. Match `eventID` to find all the particles for a given interaction across different array entries. Currently only contains the initial and final state particles for the interaction.

+ `spillID`: the spill ID number (TODO: add more info)
+ `eventID`: the event ID number (TODO: add more info)
+ `part_4mom` : the particle 4-momentum vector (px, py, pz, E) in [MeV]
+ `part_pdg` : the particle PDG code
+ `part_status`: 0 if initial state particle, 1 if final state particle (as defined by GENIE)