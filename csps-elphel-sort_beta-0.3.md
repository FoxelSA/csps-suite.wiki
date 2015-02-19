## Overview

The _csps-elphel-sort_ software is used to sort records of logs-file coming from [Elphel](http://www3.elphel.com/) camera devices according to their timestamp, in growing order. Events are considered only through their timestamp without separating the records type.

## Usage

The _csps-elphel-sort_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

    --source -s

    Directory that contains the logs-files to validate.

    --destination -d

    Directory that recieves the validated logs-files.

## Demonstration

The following terminal output of the software is obtained considering logs-files coming from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    ...
    Sorting : log-container.log-00001
        Exported in log-container.log-00001
    Sorting : log-container.log-00012
        Exported in log-container.log-00002
    Sorting : log-container.log-00002
        Exported in log-container.log-00003
    Sorting : log-container.log-00007
        Exported in log-container.log-00004
    Sorting : log-container.log-00008
        Exported in log-container.log-00005
    ...

The exported logs-files contains the exact same records as their corresponding source logs-file but sorted according to their growing timestamp.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
