This page describes a list of all CLI command that we intend to implement.

The basic CLI commands are:

    ect ds list [--query QUERY_EXPR]
    ect ds sync DS_ID [--time DATE1[,DATE2]]
    ect ds info DS_ID 

    ect op list [--query QUERY_EXPR]
    ect op info OP_NAME

    ect pi list [--query QUERY_EXPR] 

    ect run {--load DS_NAME=DS_ID[,DATE1[,DATE2]]} {--read INP_NAME=FILE[,FORMAT]} {--write [OUT_NAME=]FILE[,FORMAT]} OP_NAME [OP_ARGS...] 

    ect gui


Note that `OP_NAME` above may also refer to a workflow JSON file path. QUERY_EXPR may be a simple wildcard string, or a dictionary comprising FIELD_NAME:PATTERN elements separated by comma. See also query syntax used by the [ESGF Search RESTful API](https://www.earthsystemcog.org/projects/cog/esgf_search_restful_api).

Additional commands require a current [[Workspace|Workspace Concept]] which is a current working directory containing a sub-directory `.ect-workspace`. (This is similar to the `git` tool, whose sub-commands expect that the current working directory is a repository, i.e. a directory containing a `.git` sub-directory.). 

The following commands manage workspaces:

    ect ws init WS_NAME
    ect ws status

The following commands require a current workspace and manage _workspace resources_, which are the return values of former operation calls. Workspace resources can be of any (Python) data type:

    ect res set RES_NAME OP_NAME [OP_ARGS...] 
    ect res del RES_NAME 
    ect res load RES_NAME DATA_SOURCE_NAME [--time TIME] 
    ect res read RES_NAME FILE[,FORMAT[,READER_ARGS...]]
    ect res write RES_NAME {[OUT_NAME=]FILE[,FORMAT[,WRITER_ARGS...]]}
    ect res write-all  :)
    ect res rename OLD_RES_NAME NEW_RES_NAME 
    ect res status RES_NAME 

The following commands are used to manage the ECT WebAPI service:

    ect webapi start
    ect webapi stop
    ect webapi status
