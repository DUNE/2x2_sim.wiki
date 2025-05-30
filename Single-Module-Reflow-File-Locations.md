# Module 1

Flowed files can be found at 

NERSC: /global/cfs/cdirs/dune/www/data/Module1/TPC12/reflow-test

Portal: https://portal.nersc.gov/project/dune/data/Module1/TPC12/reflow-test/

### v9:
Pulled develop, changed to external trigger, and aligned with proto_nd_flow configurations. 8a82b62471affa0cb592db7d33193ee8e89c1f7b \
- Side note: Based on the gap in prompt hits' charge Q, I think the vref and vcm are set to 1300 and 288 respectively, not as vref (1282.71484375) and vcm (284.27734375) indicated in [this configuration file](https://github.com/DUNE/ndlar_flow/blob/b8cb5ba7d829375b03b1f55a79534234567b8d86/yamls/module1_flow/reco/charge/CalibHitBuilder.yaml#L29C24-L29C99) -- Yifan

### v8:
Small set of runs with different triggers. de845cc301171a88abdd11303697f8303006dab8

### v7:
Fixed Charge-Light matching. 63c75f443cd6a80096d42f58e666cd9fa363eefd

### v6:
Pull in the develop branch and made it play nice. bfcc0ea335a8ec2447f55de5876705bb0c245e62

### v5:
Use module1 gain numbers. Made with commit b9b94315b70961002893f08aa25a8483412d3f48

### v4:
Adds files to generate wvfm deconv input files, and then uses these files as input. Made with commit 41c0e8260fe621874f656d04c87bdfb73df4894f

### v3: 
Removes some mc fields, made with commit 759e4395d00ed34c105db7439a02c06fc822ad1b

### v2: 
Includes charge + light matching, made with commit fc26ada6e346a62f0449b84097ea7d47dbc0b215 from the feature_module1_reflow branch

### v1:
Includes charge and light, made with commit a64e7eb20329db7314aa95382cf6cba7806d9505 from the feature_module1_reflow branch

### v0:
Initial flow, only includes charge information

# Module 2

NERSC: /global/cfs/cdirs/dune/www/data/Module2/reflow/

Portal: https://portal.nersc.gov/project/dune/data/Module2/reflow/
