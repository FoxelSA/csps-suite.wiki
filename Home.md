## Overview - csps-suite beta 0.1 (master)

The _csps-suite_ is dedicated to CSPS processing using libcsps. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers software for CSPS processing results visualization.

## Presentation

The _csps-suite_ is currently in alpha (master). Documentation will be accessible with release 0.1 (v0.1), not scheduled yet. The beta 0.1 (master) is scheduled in november 2014 and will be moved on (https://github.com/FoxelSA) github account. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Development

The _csps-suite_ is currently in alpha (master). The master branch contains the state of the alpha version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _csps-suite_ comes with the following dependencies : 

* __build-essential__

* __mesa-common-dev__

* __libglu1-mesa-dev__

* __freeglut3-dev__

* __libcsps beta 0.2 (master)__ <[libcsps repository](https://github.com/FoxelSA/libcspstree/v0.1)> (provided as sub-module)

* __libinter 0.2 (v0.2)__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.2)> (provided as sub-module)

* __libfastcal alpha (master)__ <[libfastcal repository](https://github.com/niam-foxel/libfastcal)> (provided as sub-module)

Documentation is build using doxygen : 

* __doxygen__ <[Doxygen website](http://www.stack.nl/~dimitri/doxygen/)>

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/niam-foxel/csps-suite.git --recursive
    $ cd csps-suite

To build the binaries using make, use the command : 

    $ make clean && make all

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.
