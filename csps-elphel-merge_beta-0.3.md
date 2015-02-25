## Overview

The _csps-elphel-merge_ software merges the logs-files provided in the source directory. The merge is performed chronologically on the base of events records timestamps from oldest to most recent, taking the first event record found in each source logs-file as reference.

This software is designed to provide a solution to hardware mutiple writing of the same block of records. It means that during appending of logs-files that realize the merging process, a verification based on events records timestamps is performed to write each records only once even an it appears multiple times in source logs-files.

## Usage

The _csps-elphel-merge_ software expects the following stream arguments and parameters : 

    --source -s

    Path to the directory that contains the logs-files to merge.

    --destination -d

    Path to the directory that recieves the merged logs-files.

## Demonstration

The following output of the software was obtained considering logs-files from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    Stacking for merge :
        log-container.log-00003
        log-container.log-00001
        log-container.log-00002
    Merging : log-container.log-00001
        Appending log-container.log-00002
        0 event(s) discared
        Appending log-container.log-00001
        121 event(s) discared
        Appending log-container.log-00003
        0 event(s) discared

The source logs-files are sorted by timestamp before to be appended in the output logs-file. One can see that this specific example shows the hardware rewriting issue solved through this software. It also indicates how many events records are discarded due to records overlapp removal.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
