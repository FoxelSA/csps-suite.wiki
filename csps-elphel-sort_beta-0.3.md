## Overview

The _csps-elphel-sort_ software 

## Usage

The _csps-elphel-sort_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

    --source -s

    Directory that contains the logs-files to validate.

    --destination -d

    Directory that recieves the validated logs-files.

## Demonstration

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
