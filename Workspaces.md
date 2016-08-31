A _Workspace_ is a collection of named operation executions and related data(set) files. A workspace preserves the order of operations a user has executed, where the first operations are usually reading of datasets from given data sources and the last ones are writing data to files using a given format or mime-type. 

The actual operation execution in terms of data processing is usually deferred until data is really required by some operation, e.g. visualising or writing data.

Because a workspace comprises operation calls it could be converted into a _Workflow JSON_ file or a Python script.