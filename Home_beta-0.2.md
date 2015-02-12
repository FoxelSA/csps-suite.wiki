## Overview - csps-suite 0.2

The _csps-suite_ is dedicated to CSPS processing using libcsps. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers softwares for CSPS processing results visualization and exportation.

## Presentation

The main feature provided by _csps-suite_ is the actual front-end to _libcsps_ that allows camera logs-files processing through CSPS library. This feature is documented on the following page : 

* [CSPS front-end - csps-process](csps-process_beta 0.2)

The following features exploits the CSPS-processed logs-files in differents contexts. The processed data are mainly engaged in raw data representation and management. Documentation of those features are given by the following pages :  

* [Result visualization - csps-view](csps-view_beta 0.2)
* [Result exportation - csps-export](csps-export_beta 0.2)

The suite comes also with tools related to [OpenMVG](https://github.com/openMVG/openMVG/) for a priori filtering of image pairs and point-clouds earth alignment. The following page give the documentation related to those features : 

* [A priori filtering - csps-frustum](csps-frustum_beta 0.2)
* [Earth alignment - csps-earth](csps-earth_beta 0.2)

In the context of earth positioning, a specific earth attached local frame is oftenly used by the different previous software. The following page gives a definition of this frame : 

* [ELMFF - Earth local metric flat frame](ELMFF_beta 0.2)

Due to inevitable hardware malfunctions, the _csps-suite_ provides logs-files preparation softwares to solve every known hardware issue. A strategy of logs-files pre-processing have been established through the following series of softwares that are documented on their respective page : 

* [Logs-file audit - csps-elphel-audit](csps-elphel-audit_beta 0.2)
* [Logs-file display - csps-elphel-cat](csps-elphel-cat_beta 0.2)
* [Logs-file decompose - csps-elphel-decompose](csps-elphel-decompose_beta 0.2)
* [Logs-file validate - csps-elphel-validate](csps-elphel-validate_beta 0.2)
* [Logs-file merge - csps-elphel-merge](csps-elphel-merge_beta 0.2)
* [logs-file GPS decimation - csps-elphel-gps](csps-elphel-gps_beta 0.2)

Each of those tools can be used separately to realize specific task or to establish a different logs-files preparation strategy.

## Development

The _csps-suite_ current release is 0.2 (v0.2). The master branch contains the state of the current beta version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

## Dependencies

The _csps-suite_ comes with the following package (Ubuntu 14.04 LTS) dependencies : 

* __build-essential__

* __mesa-common-dev__

* __libglu1-mesa-dev__

* __freeglut3-dev__

* __libjson-c-dev__

and the following provided sub-modules : 

* __libcsps 0.3__ <[libcsps repository](https://github.com/FoxelSA/libcsps/tree/v0.3)>

* __libinter 0.3__ <[libinter repository](https://github.com/FoxelSA/libintertree/v0.3)>

* __libfastcal 1.2__ <[libfastcal repository](https://github.com/niam-foxel/libfastcaltree/v1.2)>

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