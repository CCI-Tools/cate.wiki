This page describes a list of all CLI command that we intend to implement.

The basic CLI commands are:

    ect ds list [--pattern PATTERN]
    ect ds sync DATA_SOURCE_NAME [--time TIME[,TIME]]
    ect ds status DATA_SOURCE_NAME

    ect op list [--tag TAG]
    ect op help OP_NAME 

    ect run [--file FILE{,FILE}] [--format FORMAT{,FORMAT}] OP_NAME [OP_ARGS...] 

    ect gui


Note that `OP_NAME` above may also refer to a workflow JSON file path.

Additional commands require a user [Workspace](https://github.com/CCI-Tools/ect-core/wiki/Workspaces). There is always a _current workspace_, so that the target workspace given by `--workspace WS_NAME` in the commands below is an option. 

The following commands manage workspaces:

    ect ws new WS_NAME
    ect ws del [--workspace WS_NAME]
    ect ws copy [--workspace WS_NAME] NEW_WS_NAME
    ect ws rename [--workspace WS_NAME] NEW_WS_NAME
    ect ws status [--workspace WS_NAME] 
    ect ws current [WS_NAME]
    ect ws list

The following commands manage _workspace resources_, which are the return values of former operation calls. Workspace resources can be of any data type:

    ect res set [--workspace WS_NAME] RES_NAME OP_NAME [OP_ARGS...] 
    ect res del [--workspace WS_NAME] RES_NAME 
    ect res load [--workspace WS_NAME] RES_NAME DATA_SOURCE_NAME [--time TIME] 
    ect res read [--workspace WS_NAME] RES_NAME FILE [--format FORMAT] [READER_ARGS...]
    ect res write [--workspace WS_NAME] RES_NAME [--file FILE{,FILE}] [--format FORMAT{,FORMAT}] [WRITER_ARGS...] 
    ect res write-all [--workspace WS_NAME]  :)
    ect res rename [--workspace WS_NAME] OLD_RES_NAME NEW_RES_NAME 
    ect res status [--workspace WS_NAME] RES_NAME 

The following commands are used to manage the ECT WebAPI service:

    ect webapi start
    ect webapi stop
    ect webapi status
    ect webapi list
