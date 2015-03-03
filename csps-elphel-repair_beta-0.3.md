## Overview

The _csps-elphel-repair_ software is typically used after logs-files coming form [Elphel](http://www3.elphel.com/) camera device merging and sorting. Its role is to detect event records repetition and to specifically treat GPS event records.

The repetition detection for IMU, master and extern events is based on event-logger timestamp analysis. The last timestamp of each event type is keept in order to detect multiple occurence of the same events.

The specific GPS event processing has to detect contigous groups of five GPS measure containing each four NMEA sentences. The first task of the software is to ensure that each group of twenty sentence has the expected structure, that are five consecutives blocks of NMEA GGA, GSA, RMC and VTG sentences, in this order based on the GPS clock. It the checks that each of the five GPS measure is valid and contain an exploitable geoposition. Finally, it detects multiple occurence of the same measures blocks group.

## Usage

The _csps-elphel-repair_ software expects the following stream arguments and parameters : 

    --source -s

    Directory that contains the logs-files to repair.

    --destination -d

    Directory that recieves the repaired logs-files.

## Demonstration

The following terminal output of the software is obtained considering the sorted logs-file obtained by merging logs-files coming from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    Repairing : log-container.log-00001
        log-container.log-00001 - 35 event(s) discared

On this example _35_ event records have been removed throught the filtering procedure provided by the _csps-elphel-repair_ software.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
