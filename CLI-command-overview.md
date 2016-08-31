A list of all command **_intended_** to be supported by the CLI:

    ect ds list [--pattern <pattern>]
    ect ds sync <data-store-name> [--time date[,date]]

    ect op list [--tag <tag>]
    ect op help <op-name>

    ect set <var-name> <op-name> [key=value] [key2=value2]
    ect pset <var-name> <op-name> [key=value] [key2=value2]
    ect run <op-name> [key=value] [key2=value2]
    ect save <var-name> [key=value] [key2=value2]
    ect info <var-name>
    ect del <var-name>
    ect list (list all vars)

    ect gui

Additional commands are only available when the workspace webservice is running. For mode workspace related commands have a look at [DeDop](https://github.com/DeDop)

    ect ws set <var-name> <op-name> [key=value] [key2=value2]
    ect ws add <ws-name>
    ect ws del <ws-name>
    ect ws copy <ws-name> <new-ws-name>
    ect ws rename <ws-name> <new-ws-name>
    ect ws crrent <ws-name>
    ect ws list

For loading either `ect.load` operation or a special command:

    ect load <var-name> [key=value] [key2=value2]
    ect set <var-name> ect.load [key=value] [key2=value2]