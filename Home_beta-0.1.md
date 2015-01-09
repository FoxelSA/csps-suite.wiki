## Overview - csps-suite 0.1

The _csps-suite_ is dedicated to CSPS processing using libcsps. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers softwares for CSPS processing results visualization and exportation.

## Presentation

The main feature provided by _csps-suite_ is the actual front-end to _libcsps_ that allows camera logs-files processing through CSPS library. This feature is documented on the following page : 

* [CSPS processing front-end - csps-process](csps-process_beta 0.1)

The following features exploits the CSPS-processed logs-files in differents contexts. The processed data are mainly engaged in raw data representation and management and in 3D reconstruction data preparation. Documentation of those features are given by the following pages :  

* [csps-view - result visualization](csps-view_beta 0.1)
* [csps-export - case-specific processed data exportation](csps-export_beta 0.1)

The suite comes also with tool related to OpenMVG for data preparation and for data post-processing such as a priori filtering of image pairs. The following pages give the documentation related to these softwares : 

* [csps-omvg-frustum - Image pairs a priori filtering](csps-omvg-frustum_beta 0.1)

Due to inevitable hardware malfunctions, the _csps-suite_ provides logs-files preparation softwares to solve every known issue. A strategy of logs-files pre-processing have been established through the following series of software that are documented on their respective page : 

* [csps-elphel-audit - logs-file audit](csps-elphel-audit_beta 0.1)
* [csps-elphel-cat - logs-file display](csps-elphel-cat_beta 0.1)
* [csps-elphel-decompose - logs-file decomposer](csps-elphel-decompose_beta 0.1)
* [csps-elphel-validate - logs-file validator](csps-elphel-validate_beta 0.1)
* [csps-elphel-merge - logs-file merger](csps-elphel-merge_beta 0.1)
* [csps-elphel-gps - logs-file GPS decimation](csps-elphel-gps_beta 0.1)

Each of those tools can be used separately to realize specific task or to establish a different logs-files preparation strategy.

## Development

The _csps-suite_ current release is 0.1 (v0.1). The master branch contains the state of the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _csps-suite_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__

* __mesa-common-dev__

* __libglu1-mesa-dev__

* __freeglut3-dev__

* __liblapack-dev__

and the following provided sub-modules : 

* __libcsps 0.2__ <[libcsps repository](https://github.com/FoxelSA/libcsps)>

* __libinter 0.2.1__ <[libinter repository](https://github.com/FoxelSA/libinter)>

* __libfastcal 1.1.1__ <[libfastcal repository](https://github.com/niam-foxel/libfastcal)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/csps-suite.git --recursive
    $ cd csps-suite
    $ git checkout v0.1

To build sub-modules and binaries with make, use the command : 

    $ make clean-all && make [OPENMP=false]

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build [OPENMP=false]

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules [OPENMP=false]

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall