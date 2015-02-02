## Overview

The _csps-earth_ software is designed to align metric point-cloud to its earth position using GPS track of the camera used to generate the point-cloud. Deeply related to OpenMVG, the software expects rigid-rig files in which positions of camera are expressed in OpenMVG-frame.

The geometrical center of the GPS track is considered as [_ELMFF_](ELMFF_beta 0.2) central point in which OpenMVG-frame and GPS track camera positions are aligned. An SVD decomposition is used to estimate rotation and translation that bring OpenMVG-frame camera positions on GPS track.

## Usage

The _csps-earth_ software expects the following parameters. Starting with the stream arguments and parameters : 

    --path -p

    Path to CSPS directory structure

    --rigs-path -r

    Path to OpenMVG rigid-rig output directory

    --input-ply -i

    Path to the input Stanford triangle format file

    --output-ply -o

    Path to the output Stanford triangle format file

CSPS devices and modules switches are provided using the following arguments and parameters : 

    --cam-tag -c, --cam-mod -m

    CSPS-tag of the camera device and CSPS-module to consider for query on
    CSPS, respectively.

    --gps-tag -g, --gps-mod -n

    CSPS-tag of the GPS device and CSPS-module to consider for query on
    CSPS, respectively.

## Demonstration

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall