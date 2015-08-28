## Overview

<p align="justify">
The <i>csps-export</i> software is used to convert data from processed CSPS structure into <i>JSON</i> file. The <i>JSON</i> file contains general information on considered CSPS processed structure and information about each camera capture such as position and orientation. It also initialize <i>JSON</i> fields that are modified by other softwares engage in camera raw data processing. In this way, the created <i>JSON</i> file is the reference used by raw data management interface.
</p>

<p align="justify">
It is also designed to be able to consider a previous <i>JSON</i> file in order to update its content only considering the fields that are not modified by other softwares in order to update only CSPS related fields.
</p>

<p align="justify">
When CSPS data are not available, the <i>csps-export</i> is also able to create template JSON file, containing empty fields, that can then be used by the raw data processing chain software to stores their specific information.
</p>

## Usage

<p align="justify">
The <i>csps-export</i> software expects the following arguments and parameters. Starting with the execution switches : 
</p>

    -template -l

    If this execution switch is provided, the software creates an
    template JSON file.

<p align="justify">
The stream arguments and parameters are : 
</p>

    --path -p

    Path to the CSPS directory structure.

    --export -e

    Path to the exportation file. This path can point to the 
    previously created JSON file for update.

<p align="justify">
The CSPS stream tags specification are performed through the following arguments and parameters : 
</p>

    --cam-tag -c, --cam-mod -m

    CSPS-tag of the camera device and CSPS-module to consider for
    query on CSPS, respectively.

    --gps-tag -g, --gps-mod -n

    CSPS-tag of the GPS device and CSPS-module to consider for query
    on CSPS, respectively.

    --imu-tag -i, --imu-mod -s

    CSPS-tag of the IMU device and CSPS-module to consider for query
    on CSPS, respectively.

    --still-tag -t, --still-mod -k

    CSPS-tag of still range device and CSPS-module to consider for
    query on CSPS, respectively.

<p align="justify">
Missing <i>GPS</i> signal can be managed using the following argument and parameter : 
</p>

    --forced -f

    Allow to manually specify all the camera captures position using
    the parameter that contains the longitude, latitude and altitude
    separated by comas.

## Demonstration

<p align="justify">
Considering a CSPS-processed structure obtained using an <a href="http://www3.elphel.com/eyesis-4pi">eyesis4pi</a> camera device in Geneva, the following <i>JSON</i> output is obtained using <i>csps-export</i> software : 
</p>

    {
        "split":false,
        "preview":false,
        "trash":false,
        "pose":
        [
        {
            "still":true,
            "raw":"unknown",
            "sec":1400683814,
            "usec":523612,
            "position":null,
            "orientation":
            [
                2.4026949016698651e-01,
                9.6618697580735757e-01,
                9.2787060633467353e-02,
                -9.6088073919725547e-01,
                2.5028126416312613e-01,
                -1.1799110044227233e-01,
                -1.3724648491518088e-01,
                -6.0798024117707308e-02,
                9.8866881868411360e-01,
                0.0000000000000000e+00 
            ]
        },
        ...
        ],
        "single":true,
        "gps":true
    }

<p align="justify">
Fields are related to FOXEL storage structure and raw data management. General field are available and are described here : 
</p>

    split : this field, related to Elphel manufacturer is used to
    specify if raw files coming from the camera have been separated
    in individual raw image files.

    preview : this field indicates if captured image preview image
    have been computed.

    trash : this field indicates if raw image file integrity check
    have been performed.

    single : this field indicates if the GPS position of the images
    have been forced manually.

    gps : this field indicates if at least one raw image of the
    sequence comes with a valid GPS position. If the field is set to
    false, none of the image have a GPS position.

<p align="justify">
The rest of the file is occupied by the camera image, the camera <i>poses</i>, each element of the array giving the information for one particular pose. The fields of the array elements are described here : 
</p>

    still : this field indicates if the camera was immobile during
    the acquisition of the pose.

    ----------------------------------------------------------------
    raw : this field indicates the state of the pose raw image
    file(s). If the field indicates 'unknown', the pose have not
    been checked. If 'valid' is indicated, the pose image file(s)
    are 

<p align="justify">
The different fields are related to FOXEL specific data storage and processing architecture. The <i>JSON</i> contains an header that provides three fields indicating the state of the data in FOXEL structure that are updated by other data processing softwares, typically <a href="https://github.com/FoxelSA/rawdata-procedures">rawdata-procedure</a>. It also contains a footer indicating <i>GPS</i> signal availability and if the measure are manually specified.
</p>

<p align="justify">
The main field is an array of object each related to a single camera capture. It contains information about qualitative information on camera device motion, capture file state, the capture timestamps seconds and microseconds parts, the camera position (<i>WGS84</i>) and the camera orientation matrix. If the position or orientation of the camera is not available, the fields indicate <i>null</i>.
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
