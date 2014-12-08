## Overview

The _csps-elphel-merge_ software merges the logs-files provided in the source directory. The merge is performed chronologically on the base of IMU-events timestamp from oldest to most recent, taking the first IMU-events found in each source logs-file as reference.

This software is designed to provide a solution to hardware mutiple writing of the same block of records. It means that during appending of logs-files, a verification based on IMU-events is performed to write each records only once even it appears multiple times in source logs-files.

## Usage

The _csps-elphel-merge_ software expect the following stream arguments and parameters : 

    --source -s

    Path to the directory that contains the logs-files to merge.

    --destination -d

    Path to the directory that recieves the merged logs-files.

## Demonstration


## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
