From thinking about how we let users perform the [use case #9 workflow](http://ect-core.readthedocs.io/en/latest/op_specs/uc_workflows/uc09_workflow.html) using the ECT CLI we propose the following CLI changes and extensions: 
* Omit `ect list`, instead make list a sub command of main commands, e.g. ds, op, etc.
* Introduce _workspaces_, which we could use for the GUI as well. 
  This way users can switch between CLI and GUI and use the same input and intermediate and output datasets as they would 
  be persisted in the file system.


1. `ect ds list --pattern aero` 
   `ect sync AEROSOL_ATSR2_ORAC_L3_V3.02_MONTHLY  --time 2007`
   `ect ds list --pattern cloud` 
   `ect sync CLOUD_L3S_MERGED_PHASE1_V1.0  --time 2007`

Here, we had the idea of creating _named datasets_ in the current _workspace_:
   `ect set aero2007 AEROSOL_ATSR2_ORAC_L3_V3.02_MONTHLY  --time 2007`
   `ect set cloud2007 CLOUD_L3S_MERGED_PHASE1_V1.0  --time 2007`


2. `ect op list --tag geom` 

will list all commands that have a tag that matches '*geom*'.

Here, we recognised that we need to equip operations with tags (in the API) that can be used to categorize them.

3. `ect op help ect.ops.geom_adjust` 

will print help and list all parameters of operation 'ect.ops.geom_adjust'.

4. `ect run ect.ops.geom_adjust ds1=AEROSOL_ATSR2_ORAC_L3_V3.02_MONTHLY,2007 ds2=CLOUD_L3S_MERGED_PHASE1_V1.0,2007 param1=value1 param2=value2 ...` 

according what has bee discussed on page [Reading and writing datasets with the CLI] 

bbbb       <https://github.com/CCI-Tools/ect-core/wiki/Reading-and-writing-datasets-with-the-CLI>