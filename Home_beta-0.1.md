## Overview - csps-suite 0.1

The _csps-suite_ is dedicated to CSPS processing using libcsps. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers software for CSPS processing results visualization.

## Presentation

The main feature provided by _csps-suite_ is the actual front-end to _libcsps_ that allows process camera logs-files through CSPS library. The following page gives the documentation of this feature : 

* [CSPS processing front-end](csps-process_beta 0.1) <br>

The following features are related to operation on processed camera logs-files through CSPS such as query on position and orientation and overall results 3D-visualization : 

* [OpenMVG a priori image pair computation](csps-omvg-frustum_beta 0.1) <br>
* [Query on processed logs-files simple interface](csps-query_beta 0.1) <br>
* [Processing results 3D-visualization](csps-view_beta 0.1) <br>
* [Processed results information extraction](csps-export_beta 0.1) <br>

The following features are all [Elphel](http://www3.elphel.com/) devices related. They offer audit and cleaning procedures of the camera logs-files in order to remove hardware failures. The following pages give access the feature-related documentation : 

* [Audit of logs-file](csps-elphel-audit_beta 0.1) <br>
* [Display of logs-files content](csps-elphel-cat_beta 0.1) <br>
* [Decomposition of logs-files](csps-elphel-decompose_beta 0.1) <br>
* [Extraction of segment of the logs-files](csps-elphel-extract_beta 0.1) <br>
* [Recomposition of logs-files](csps-elphel-recompose_beta 0.1) <br>
* [Validation of logs-files](csps-elphel-validate_beta 0.1) <br>

Those last features have been developed in order to provides tools to repairs the known hardware failure that can occur.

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

* __libcsps beta 0.2 (master)__ <[libcsps repository](https://github.com/FoxelSA/libcsps)>

* __libinter 0.2__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.2)>

* __libfastcal alpha (master)__ <[libfastcal repository](https://github.com/niam-foxel/libfastcal)>

Documentation is built using doxygen.

## Compilation

To clone the repository, use the command : 

    $ git clone https://github.com/FoxelSA/csps-suite.git --recursive
    $ cd csps-suite
    $ git checkout v0.1

To build sub-modules and binaries with make, use the command : 

    $ make

To rebuild the binaries without rebuilding sub-modules : 

    $ make clean && make build

To rebuild sub-modules only, use the command : 

    $ make clean-modules && make modules

To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands : 

    # make install
    # make uninstall