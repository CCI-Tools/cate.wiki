A _Workspace_ is a collection of named operation executions and related data(set) files. A workspace preserves the order of operations a user has executed, where the first operations are usually reading of datasets from given data sources and the last ones are writing data to files using a given format or mime-type. 

A workspace can also be seen as a namespace for variables whose values are the results of operation executions. However, actual data processing is usually deferred until a workspace variable's data is really required by some operation, e.g. visualising or writing data.

Users can work with workspaces using both the GUI and the CLI. For example, all the actions that a user performs will recorded in the workspace. This ranges from loading datasets, to applying data conversion, regridding, etc. to storing final netCDF files. Users can create new workspaces, rename, and delete them. They can open, save, and close them.

Because a workspace solely comprises operation calls it could be converted into a _Workflow JSON_ file or a Python script. The other way round, workspaces could be imported from Workflow JSON files. (Question: could a workflow _be_ a workspace or at least _be a part of_ a workspace representation?)

There is also a Python API for manipulating workspaces directly from Python.