## Overview

The _csps-omvg-frustum_ software expect two camera poses in order to determine if their frustum have an intersection in terms of polyhedrons. The parameters depend on the considered camera, this software considering camera calibration when available to obtain the most precise frustums.

## Usage

The _csps-omvg-frustum_ software expect the following parameters : 

    --path/-p

    Path to the CSPS-processed structure (directory).

    --camera, -c

    MAC address of the considered camera device (unsensitive to case).

    --gps-tag/-g, --gps-mod/-m

    CSPS-tag of the GPS device and CSPS-module to consider for query on
    CSPS, respectively.

    --imu-tag/-i, --imu-mod/-k

    CSPS-tag of the IMU device and CSPS-module to consider for query on
    CSPS, respectively.

    --channel-a/-r, --channel-b/-s

    Index of the two camera sensors to consider for frustum intersection
    detection in case a camera comes with more than one sensor (zero
    based index).

    --plane-near/-n, --plane-far/-f

    Near and far plane distance to the lens focal point, in meters, used
    to build the sensors frustum.

    --second-a/-a, --microsecond-a/-u

    Unix timestamp and microsecond part of first sensor that point desired
    sensor pose.

    --second-b/-b, --microsecond-b/-v

    Unix timestamp and microsecond part of second sensor that point desired
    sensor pose.

## Demonstration

A typical call to the software is given by the following command : 

    csps-frustum -p /some/path/csps \
                 -c AA:BB:CC:DD:EE:FF \
                 -g ls20031 -m mod-SGNQF -i adis16375 -k mod-IFETI \
                 -r 10 -s 21 \
                 -n 2.0 -f 50.0 \
                 -a 1400686463 -u 155659 \
                 -b 1400686482 -v 154467

If the two camera sensor-defined frustums have an intersection, the terminal output of the software is _TRUE_ and _FALSE_ otherwise.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

	$ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

	$ make documentation

When documentation is generated, the previous one is preliminary removed.