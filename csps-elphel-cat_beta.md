## Overview

<p align="justify">
The <i>csps-elphel-cat</i> software is mainly used to dump, in text format, the summarised content of <a href="http://www3.elphel.com/">Elphel</a> camera logs-files. The information are dump by lines with distinction between events based on their type.
</p>

<p align="justify">
The <i>csps-elphel-cat</i> software is also used, through switch specification, to dump specific information about camera logs-files such as initial detected camera trigger timestamp.
</p>

## Usage

<p align="justify">
The <i>csps-elphel-cat</i> software expects the following switches, arguments and parameters. Starting with the execution switches : 
</p>

    --marker -m (execution swicth)

    If this argument is detected in the arguments list, the software
    dumps only the first detected camera trigger unix timestamp. For
    this execution mode, the flag argument is ignored.

<p align="justify">
The expected stream arguments and parameters are : 
</p>

    --logs -l

    Elphel camera logs-file to consider.

<p align="justify">
The display arguments and parameters are : 
</p>

    --flag -f

    The flag parameter is a string composed with the i, m, g, o, x and a
    letters. 

    If letter 'i' appears in the string, the IMU events are displayed. The
    same occurs for master and GPS events with letters 'm' and 'g', respectively.
    If 'x' letter is given, the logs-file records are entirely dumped in ASCII
    hexadecimal format. If 'a' letter is given, the records are printed as
    character when printable. Otherwise, the software displays human readable
    information about events.

    If letter 'o' is provided, the software display also unexpected events that
    can occurs when hardware is subject to temporary failure.

## Demonstration

<p align="justify">
Considering a logs-file coming from an <a href="http://www3.elphel.com/eyesis-4pi">eyesis4pi</a> camera device, the results of the <i>csps-elphel-cat</i> software using <i>m</i> as <i>flag</i> parameter is given by : 
</p>

    ...
    MAS 1400683822.023634 1400683822.023612
    MAS 1400683822.523634 1400683822.523612
    MAS 1400683823.023634 1400683823.023612
    MAS 1400683823.523634 1400683823.523612
    ...

<p align="justify">
where the two timestamps are the event-logger timestamp and the master timestamp (camera trigger), respectively. If the software is called using <i>img</i> as <i>flag</i> parameter, the result is : 
</p>

    ...
    IMU 1400684086.023077
    GPS 1400684085.980853 GPRMC,134119.000,A,4611.2121,N,00607.6603 ...
    IMU 1400684086.023483
    MAS 1400684086.023634 1400684086.023612
    IMU 1400684086.023889
    IMU 1400684086.024296
    ...

<p align="justify">
where the <i>GPS</i> events are displayed with event-logger timestamp and <i>NMEA</i> sentence when <i>IMU</i> events are dumped with event-logger timestamp only.
</p>

## Compilation

<p align="justify">
The software binary can be build using its specific makefile by simply typing in its base directory :
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
The binary is placed in the local bin directory and is not copied in the <i>csps-suite</i> main bin directory. To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands :
</p>

    # make install
    # make uninstall
