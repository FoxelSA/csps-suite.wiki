## Overview

The _csps-export_ software is used to convert data from processed CSPS structure in desired format. For now, the software is able to generates a JSON file that contains geopositions and timestamps assciated with each camera record.

## Usage

The _csps-export_ software expect the following parameters : 

    --path -p

    Path to the CSPS-processed structure (directory).

    --export -e

    Path to the exportation file.

    --cam-tag -c, --cam-mod -m

    CSPS-tag of the camera device and CSPS-module to consider for query
    on CSPS, respectively.

    --gps-tag -g, --gps-mod -n

    CSPS-tag of the GPS device and CSPS-module to consider for query on 
    CSPS, respectively.

    --longitude -l, --latitude -t, --altitude -a

    Geoposition to use as default in case camera capture was made without
    GPS signal.

## Demonstration

Considering a CSPS-processed structure obtained using an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device in Geneva, the following JSON output is obtained : 

    {
      "gps":true,
      "preview":"null",
      "split":false,
      "pose":[
      {
        "guess":true,
        "status":"unknown",
        "folder": null, 
        "lng":6.12739333,
        "lat":46.18733167,
        "alt":386.20000000,
        "sec":1400683814,
        "usc":523612 
      },
      {
        "guess":false,
        "status":"unknown",
        "folder": null, 
        "lng":6.12739333,
        "lat":46.18733167,
        "alt":386.20000000,
        "sec":1400683815,
        "usc":23612 
      },
      ]
    }

The _guess_ flag appearing in each camera record object is there to signify that GPS position is extrapolated on nearest one in case CSPS was unable to build a spline (this occurs only when GPS signal loss is on logs boundaries).

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
