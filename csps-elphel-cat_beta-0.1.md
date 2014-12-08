## Overview

The _csps-elphel-cat_ software is mainly used to dump, in text format, the summurized content of [Elphel](http://www3.elphel.com/) camera logs-file. The information are dump by lines with distinction between events types.

The _csps-elphel-cat_ software is also used, through argument specification, to dump specific information about camera logs-file such as initial detected camera trigger timestamp.

## Usage

The _csps-elphel-cat_ software expects the following switches, arguments and parameters. Starting with the execution switches : 

    --marker -m (execution swicth)

    If this argument is detected in the arguments list, the software
    dumps only the first detected camera trigger unix timestamp. For
    this execution mode, the flag argument is ignored.

The expected stream arguments and parameters are : 

    --logs -l

    Elphel camera logs-file to consider.

The display arguments and parameters are : 

    --flag -f

    The flag parameter is a string composed with the i, m, g, o and b
    letters. 

    If letter i appears in the string, the IMU events are displayed. The
    same occurs for master and GPS events with letters m and g, respectively.
    If b letter is given, the logs-file records are entirely dumped in ASCII
    hexadecimal format. Otherwise, the software displays human readable
    information about events.

    If letter o is provided, the software display also unexpeted events that
    can occurs when hardware is subject to temporary failure.

## Demonstration

Considering a logs-file coming from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device, the results of the _csps-elphel-cat_ software using _m_ as _flag_ parameter is given by : 

    ...
    MAS : 1400686463.155659 : 1400686463.155638
    MAS : 1400686463.655659 : 1400686463.655638
    MAS : 1400686464.155659 : 1400686464.155638
    MAS : 1400686464.655659 : 1400686464.655638
    MAS : 1400686465.155659 : 1400686465.155638
    ...

where the two timestamps are the event-logger timestamp and the master timestamp (camera trigger), respectively. If the software is called using _img_ as _flag_ parameter, the result is : 

    ...
    IMU : 1400686482.154467
    IMU : 1400686482.154874
    GPS : 1400686481.719201 : NMEA,RMC,142115.400,A,4611.2430, ...
    IMU : 1400686482.155280
    MAS : 1400686482.155659 : 1400686482.155638
    IMU : 1400686482.155687
    IMU : 1400686482.156093
    ...

where the GPS-events are displayed with event-logger timestamp and NMEA sentence, when IMU-events are dumps with event-logger timestamp only.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
