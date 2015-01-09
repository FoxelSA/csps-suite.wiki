## Overview

The _csps-elphel-merge_ software merges the logs-files provided in the source directory. The merge is performed chronologically on the base of IMU-events timestamp from oldest to most recent, taking the first IMU-events found in each source logs-file as reference.

This software is designed to provide a solution to hardware mutiple writing of the same block of records. It means that during appending of logs-files that realize the merging process, a verification based on IMU-events is performed to write each records only once even it appears multiple times in source logs-files.

## Usage

The _csps-elphel-merge_ software expects the following stream arguments and parameters : 

    --source -s

    Path to the directory that contains the logs-files to merge.

    --destination -d

    Path to the directory that recieves the merged logs-files.

## Demonstration

The following output of the software was obtained considering logs-files from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    Stacking for merge :
        log-container.log-00013
        log-container.log-00019
        log-container.log-00004
        log-container.log-00002
        log-container.log-00016
        log-container.log-00015
        log-container.log-00010
        log-container.log-00018
        log-container.log-00006
        log-container.log-00003
        log-container.log-00007
        log-container.log-00005
        log-container.log-00009
        log-container.log-00017
        log-container.log-00014
        log-container.log-00008
        log-container.log-00001
        log-container.log-00011
        log-container.log-00012
    Merging : log-container.log-00001
        log-container.log-00017 - 0 event(s) lost
        log-container.log-00004 - 16384 event(s) lost
        log-container.log-00010 - 16384 event(s) lost
        log-container.log-00003 - 16384 event(s) lost
        log-container.log-00012 - 16384 event(s) lost
        log-container.log-00009 - 16384 event(s) lost
        log-container.log-00011 - 16384 event(s) lost
        log-container.log-00016 - 16384 event(s) lost
        log-container.log-00013 - 16384 event(s) lost
        log-container.log-00007 - 16384 event(s) lost
        log-container.log-00018 - 16384 event(s) lost
        log-container.log-00019 - 16384 event(s) lost
        log-container.log-00015 - 4466 event(s) lost
        log-container.log-00001 - 11918 event(s) lost
        log-container.log-00006 - 16384 event(s) lost
        log-container.log-00005 - 16384 event(s) lost
        log-container.log-00014 - 16384 event(s) lost
        log-container.log-00008 - 16384 event(s) lost
        log-container.log-00002 - 16384 event(s) lost

The source logs-files are sorted by timestamp before to be appended in the output logs-file. One can see that this specific example shows the hardware rewriting issue solved through this software. It also indicates how many events are discarded due to records overlapp removal.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
