### Step 1

In **DATA SOURCES** panel

1. Find `aer mon`
2. Select `esacci.AEROSOL.mon.L3.AAI.multi-sensor.multi-platform.ms_uvai.1-5-7.r1`
3. Time `2010-01-01` to `2010-12-31`
4. Name it `2010.AEROSOL.mon.L3.AAI.multi-sensor.multi-platform.ms_uvai.1-5-7.r1`
5. Open it --> `res_1`

### Step 2

In **DATA SOURCES** panel

1. Find `cloud mon`
2. Select `esacci.CLOUD.mon.L3C.CLD_PRODUCTS.multi-sensor.multi-platform.ATSR2-AATSR.2-0.r1`
3. Time `2010-01-01` to `2010-12-31`
4. Name it `2010.CLOUD.mon.L3C.CLD_PRODUCTS.multi-sensor.multi-platform.ATSR2-AATSR.2-0.r1`
5. Open it --> `res_2`

### Step 3

In **OPERATIONS** panel

1. Find "sub"
2. Select "subset spatial"
3. Press *Apply*
3. ds: `res_1`
4. region: `-20,20,30,70` (Europe + North Africa)
5. Apply --> res_3

1. Find "sub"
2. Select "subset spatial"
3. "res_2"
4. Polygon: -20,20,30,70
5. Apply --> res_4


In LAYERS panel:

1. select color map ""

In OPERATIONS panel

1. Find "cor"
2. Select "coregistration"
3. "res_3"
3. "res_4"
5. Apply --> res_5


1. Find "cor"
2. Select "pearson_corellation"
3. "res_3"
3. "res_5"
5. Apply --> res_6