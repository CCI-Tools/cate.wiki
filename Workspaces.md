# Purpose and Scope

A _Workspace_ is a collection of named operation executions and related data(set) files. A workspace preserves the order of operations a user has executed, where the first operations are usually loading of datasets from given data sources and the last ones are storing data to files using a given format or mime-type. 

A workspace can also be seen as a namespace for variables whose values are the results of operation executions. However, actual data processing is usually deferred until a workspace variable's data is really required by some operation, e.g. visualising or writing data.

Users can work with workspaces using both the GUI and the CLI. For example, all the actions that a user subsequently performs will be recorded in the workspace. This ranges from loading datasets, to applying data conversion, regridding, etc. to storing final netCDF files. Users can create new workspaces and delete them. They can open, save, rename, and close them.

Because a workspace solely comprises operation calls it could be converted into a _Workflow JSON_ file or a Python script. The other way round, workspaces could be imported from Workflow JSON files. (TBD: could a workflow _be_ a workspace or at least _be a part of_ a workspace representation?)

# Implementation

In the following some random notes regarding the implementation of workspaces in ECT are given.

## Involved Components

* ECT Workspace API (public Python API, for manipulating workspaces directly from Python)
* ECT WS (= webservice) which uses the Workspace API and holds references to the workspace variables
* ECT CLI which uses the ECT WS
* ECT GUI which uses the ECT WS

## ECT Workspace API

## ECT WS

Must be possible to subscribe for state changes or at least to retrieve a delta change given the timestamp of a preceding state poll.

## ECT CLI

## ECT GUI

### Startup Phase

* Either connect to an existing local, "headless" ECT WS or start a new local one. TBD: possibility to connect to a remote ECT WS.
* Start with an empty default workspace or the last one opened before (that will be a user preference setting). 
Subscribe to ECT WS state changes (e.g. indirectly by starting state polls)

### Up-and-Running Phase

* Manipulate workspace.
* React to workspace state changes

### Shutdown Phase

* Unsubscribe from ECT WS state changes (e.g. indirectly by stopping state polls)
* ECT WS will be shutdown only if it has exclusively been created for the GUI.