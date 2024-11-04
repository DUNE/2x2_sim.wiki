If it is not specified, the issues listed below affect all MR6 samples. See the potential fixes in sub-minirun6 by the end of this page.

- larnd-sim
  - Field response
    - MiniRun6 uses the new field responses ([v2a](https://github.com/DUNE/larnd-sim/blob/develop/larndsim/bin/response_44_v2a_50ns.npy), [v2b](https://github.com/DUNE/larnd-sim/blob/develop/larndsim/bin/response_38_v2b_50ns.npy)) without update the [time configuration](https://github.com/DUNE/larnd-sim/blob/f548fe8c3d93cb9841b5b8c46c216b17ce14a85e/larndsim/detector_properties/2x2_mod2mod_variation.yaml#L18-L19). Charge of the hits are incomplete. 
    - PicoRun6.1a, same as MiniRun6, uses the new field responses but not the extended time configuration and the data-like threshold and LArPix voltage.
    - PicoRun6.1b, listed for completeness, used the old field responses and the data-like threshold and LArPix voltage.
    - PicoRun6.1c, uses the new field response and the extended time configuration (time_padding & time_window = 191us), as well as the data-like threshold and LArPix voltage.
    ![image (40)](https://github.com/user-attachments/assets/7cb032c3-9f41-400e-b6d3-f0359e60ed39)

  - More packets have > 1 summed fraction compared to MR6
  ![image (39)](https://github.com/user-attachments/assets/1975f1c4-9abc-4425-95ec-376cfef9b802)

- ndlar_flow
  - Light channel mapping is incorrect. (Fix in [PR#139](https://github.com/DUNE/ndlar_flow/pull/139), not applied in MiniRun6, unclear for PicoRun6.1).
  - No light hits in the second TPC (ADC channel ID > 32)
    ![image (41)](https://github.com/user-attachments/assets/6bc88d40-6f5e-428b-806e-c3209f392590)
  - Charge-light matching reference is broken
  - Flash to light event reference is broken
  - `tpc` variable in `light/flash/data` is almost always even. When odd, it is always 1.
- Reconstruction -- SPINE
  - The training sample (mpvmpr) uses old responses
- Reconstruction -- Pandora
- Mx2
- CAF
  - Missing pandora merged CAFs

