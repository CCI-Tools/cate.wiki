We still have to work out a way to let users conveniently pass in dataset references that are opened by the CLI, and also specify a file output for any workflow or operation output.

For example

* If we have an input argument `NAME=VALUE` and the type of the input NAME is `xarray.Dataset`, then we could accept a command argument VALUE of the form `DATASOURCE-ID,DATE1,DATE2` which would evaluate something like `workflow.set_input(NAME, read_dataset(DATASOURCE-ID,DATE1,DATE2))`. 
* We could also accept `URL[?QUERY]` for web service hosted datasets. 
* If we have an input argument `NAME=VALUE` and the type of the input NAME is `xarray.DataArray` or `xarray.Variable`, then we could accept a command argument VALUE of the form `VARIABLE-NAME,DATASOURCE-ID,DATE1,DATE2` which would evaluate something like `workflow.set_input(NAME, read_dataset(DATASOURCE-ID,DATE1,DATE2)[VARIABLE-NAME])`. 
* If we have an output option argument `--output NAME=VALUE` and the type of the output NAME is `Dataset`, then we could accept a command argument VALUE of the form `FILE-PATH[,FORMAT-NAME]` which would evaluate something like `write_dataset(workflow.get_output(NAME))`


