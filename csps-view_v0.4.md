## Overview

<p align="justify">
The <i>csps-view</i> software is used to display CSPS-processed structure in three dimensions in order to have an overview of the results. It considers camera captures as position and orientation measure points to represent the camera track in a simple local flat earth model.
</p>

## Usage

<p align="justify">
The <i>csps-view</i> software expects the following arguments and parameters. Starting with the stream arguments and parameters : 
</p>

    --path -p

    Path to the CSPS directory structure.

<p align="justify">
The CSPS tags are specified using the following arguments and parameters : 
</p>

    --cam-tag -c, --cam-mod -m

    CSPS-tag of the camera device and CSPS-module to consider for query on 
    CSPS, respectively.

    --gps-tag -g, --gps-mod -n

    CSPS-tag of the GPS device and CSPS-module to consider for query on 
    CSPS, respectively.

    --imu-tag -i, --imu-mod -s

    CSPS-tag of the IMU device and CSPS-module to consider for query on 
    CSPS, respectively.

## Demonstration

<p align="justify">
Using this software on a CSPS-processed structure obtained using an <a href="http://www3.elphel.com/eyesis-4pi">eyesis4pi</a> camera device in Geneva city, the following three dimensional view is obtained : 
</p>

<p align="center">
<img src="https://github.com/FoxelSA/csps-suite/blob/master/doc/image/release-v0_4/csps-view/topology-example.png?raw=true" width="512"> 
</p>

<p align="justify">
The <i>red</i>, <i>green</i> and <i>blue</i> major axis represents respectively earth longitude, latitude and altitude in the simple earth local flat frame. For performance purpose, the central point of the flat frame used for data representation is on the first camera capture position.
</p>

<p align="justify">
The <i>red</i>, <i>green</i> and <i>blue</i> axis attached to each camera capture position gives the camera attached frame and correspond to the <i>x</i>, <i>y</i> and <i>z</i> axis, respectively.
</p>

<p align="justify">
To move the point of view, the mouse and keyboard are used. Maintaining the left-button of the mouse allows to rotate the viewpoint. Maintaining the right-button allows to move forward and backward in the direction of viewpoint. The mouse wheel can be used to change viewpoint altitude.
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
