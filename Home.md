## Overview - csps-suite beta

The _csps-suite_ is dedicated to CSPS processing using libcsps. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers software for CSPS processing results visualization.

## Presentation

The _csps-suite_ is currently in beta 0.1 (master). Documentation will be accessible with release 0.1 (v0.1), scheduled on November 28, 2014. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/csps-suite.git --recursive
    $ cd csps-suite

To build the binaries using make, use the command : 

    $ make clean && make

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.
