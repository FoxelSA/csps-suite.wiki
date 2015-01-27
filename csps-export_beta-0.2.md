## Overview

The _csps-export_ software is used to convert data from processed CSPS structure into JSON file. The JSON file contains general information on considered CSPS processed structure and information about each camera capture such as geoposition and orientation. It also initialize JSON field that are completed by other software of the camera raw data processing.

It is also designed to be able to consider a previous JSON file in order to update its content only considering the field that are not modified by other softwares keeping their modification unchaged.

## Usage

The _csps-export_ software expects the following arguments and parameters. Starting with the stream arguments and parameters : 

    --path -p

    Path to the CSPS-processed structure (directory).

    --export -e

    Path to the exportation file. This path can point to the previously
    created JSON file for information update.

The CSPS tags specification are performed through the following arguments and parameters : 

    --cam-tag -c, --cam-mod -m

    CSPS-tag of the camera device and CSPS-module to consider for query
    on CSPS, respectively.

    --gps-tag -g, --gps-mod -n

    CSPS-tag of the GPS device and CSPS-module to consider for query on 
    CSPS, respectively.

    --imu-tag -i, --imu-mod -s

    CSPS-tag of the IMU device and CSPS-module to consider for query on 
    CSPS, respectively.

    --still-tag -t, --still-mod -k

    CSPS-tag of still range device and CSPS-module to consider for query
    on CSPS, respectively.

## Demonstration

Considering a CSPS-processed structure obtained using an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device in Geneva, the following JSON output is obtained using _csps-export_ software : 

    {
    "gps":true,
    "split":false,
    "preview":null,
    "pose":
    [
    {
    "gps":"repeat",
    "still":true,
    "status":"unknown",
    "sec":1400683814,
    "usc":523612,
    "lng":6.127393333333,
    "lat":46.187331666667,
    "alt":386.200000000000,
    "rotation":
    [
    0.240269490167,
    0.966186975807,
    0.092787060633,
    -0.960880739197,
    0.250281264163,
    -0.117991100442,
    -0.137246484915,
    -0.060798024118,
    0.988668818684 
    ]
    },
    ...
    {
    "gps":"valid",
    "still":true,
    "status":"unknown",
    "sec":1400683815,
    "usc":523612,
    "lng":6.127393333333,
    "lat":46.187331666667,
    "alt":386.200000000000,
    "rotation":
    [
    0.239289145510,
    0.966568732585,
    0.091672371428,
    -0.961217257552,
    0.249147828080,
    -0.117915304566,
    -0.136825755383,
    -0.059895749412,
    0.988782417533 
    ]
    },
    ...
    ]
    }

The different fields are related to FOXEL specific data storage and processing architecture. The JSON contains an header with a fields that indicates if GPS was available during camera capture session. In addition, the header provides two fields indicating the state of the data in FOXEL structure that are updated by other data processing softwars, typically [_rawdata-procedure_](https://github.com/FoxelSA/rawdata-procedures).

The next field is an array of object each related to a single camera capture. It contains information about GPS measure, qualitative information on camera device motion, the capture timestamp seconds and microseconds parts, the GPS geoposition and the camera orientation matrix. The _status_ field is updated by other processing softwares to indicate the processing state of the camera capture.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
