## Overview

The _csps-elphel-decompose_ software allows to parse logs-files coming from [Elphel](http://www3.elphel.com/) camera devices in order to detect IMU-events based event-logger timestamp anomalous interval. As anomaly is detected, the software creates different files to separates the content of logs-file.

This software, because of its implemented algorithm, allows to detect bad formated logs-file records that appears with inconsistant timestamps. As a results, the records that carry such anomalies are naturally separated from the valid records.

## Usage

The _csps-elphel-decompose_ software expect the following arguments and parameters. Starting with the stream arguments and parameters : 

    --source -s

    Path to the directory that contains the logs-files to decompose.

    --destination -d

    Path to the directory that recieves the logs-files resulting from
    decomposition process.

The splitting configuration is made through the following arguments and parameters : 

    --interval -i

    Minimal interval duration, in floating point seconds, between two
    IMU-events timestamps that trigger a decomposition.

## Demonstration

Considering logs-files coming from and [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device, the software output is given by : 

    Decomposing : log-source.log-00001
        log-container.log-00001
        log-container.log-00002 - 0 event loss(es)
        log-container.log-00003 - 0 event loss(es)
        log-container.log-00004 - 0 event loss(es)
        log-container.log-00005 - 0 event loss(es)
        log-container.log-00006 - 0 event loss(es)
        log-container.log-00007 - 0 event loss(es)
        log-container.log-00008 - 0 event loss(es)
        log-container.log-00009 - 0 event loss(es)
        log-container.log-00010 - 0 event loss(es)
        log-container.log-00011 - 0 event loss(es)
        log-container.log-00012 - 0 event loss(es)
    Decomposing : log-source.log-00002
        log-container.log-00013
        log-container.log-00014 - 0 event loss(es)
        log-container.log-00015 - 0 event loss(es)
        log-container.log-00016 - 0 event loss(es)
        log-container.log-00017 - 0 event loss(es)
        log-container.log-00018 - 0 event loss(es)
        log-container.log-00019 - 0 event loss(es)

It means that the _eyesis4pi.log-00001_, _eyesis4pi.log-00002_ and _eyesis4pi.log-00004_ are not decomposed through this process. Nevertheless, a copy of each file is dumped in the output directory using the displayed name.

For the _eyesis4pi.log-00003_ logs-file, a decomposition occurs and two files are created in the output directory and named as indicated in the illustrated software output. The _Pure_ indicates that the split occurs between two successive IMU-events, in other words, wihtout loss of events of another type.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
