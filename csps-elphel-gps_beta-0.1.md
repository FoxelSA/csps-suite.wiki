## Overview

The _csps-elphel-gps_ software is designed for logs-file GPS-events decimation based on deep verification of events consistency. Moreover, it also performs a reconstruction of the timestamp of GPS-events needed due to the choices of [Elphel](http://www3.elphel.com) manufacturer.

The decimation of GPS-events is based on NMEA sentence block consistency. It assumes that for each GPS measure, a GGA, a GSA, a RMC and a VTG sentence have to be provided once. The GGA sentence are taken as reference meaning that only one GSA, one RMC and one VTG has to appear between two GGA sentence. The block is otherwise discarded.

The timestamp reconstruction considers the RMC GPS-event timestamp as reference. Depending on camera event-logger mode, it rebuilds GPS-event timestamps up to five block away from the last detected reference. Otherwise, the sentences block are decimated.

## Usage

The _csps-elphel-gps_ software expects the following stream arguments and parameters : 

    --source -s

    Path to the directory that contains the logs-files to decimate.

    --destination -d

    Path to the directory that recieves the decimated logs-files.

## Demonstration

The following software output illustrates the decimation process using logs-files provided by an [Eyesis4Pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    Decimating : log-container.log-00004
        0 GPS-event(s) lost
    Decimating : log-container.log-00002
        4 GPS-event(s) lost
    Decimating : log-container.log-00006
        0 GPS-event(s) lost
    Decimating : log-container.log-00003
        3 GPS-event(s) lost
    Decimating : log-container.log-00007
        16 GPS-event(s) lost
    Decimating : log-container.log-00005
        16 GPS-event(s) lost
    Decimating : log-container.log-00001
        13 GPS-event(s) lost

Most of the time, some GPS-events are discarded mainly due to the fact that at start and end of the camera capture, the sentences blocks are usually not complete. The decimation count can be much more higher in case of tunnels, where GPS signal is lost over a period of time.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
