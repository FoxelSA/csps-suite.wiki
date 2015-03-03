## Overview

The _csps-elphel-merge_ software merges the logs-files provided in the source directory. There is no condition on input logs-files appending order in the output logs-file.

## Usage

The _csps-elphel-merge_ software expects the following stream arguments and parameters : 

    --source -s

    Path to the directory that contains the logs-files to merge.

    --destination -d

    Path to the directory that recieves the merged logs-files.

## Demonstration

The following output of the software was obtained considering logs-files from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    Merging : log-container.log-00001
        log-container.log-00011
        log-container.log-00007
        ...
        log-container.log-00021

The order of logs-files appending depends mostly on the considered file system and the way it lists files in a directory.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
