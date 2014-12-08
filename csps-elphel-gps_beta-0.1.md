## Overview

The _csps-elphel-gps_ software is designed for logs-file GPS-events decimation based on deep verification of events consistency. Moreover, it also performs a reconstruction of the timestamp of GPS-events due to the choices of [Elphel](http://www3.elphel.com) manufacturer.



## Usage

The _csps-elphel-gps_ software expect the following stream arguments and parameters : 

    --source -s

    Path to the directory that contains the logs-files to decimate.

    --destination -d

    Path to the directory that recieves the decimated logs-files.

## Demonstration

[eyesis4pi](http://www3.elphel.com/eyesis-4pi)

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
