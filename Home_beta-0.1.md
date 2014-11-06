## Overview - csps-suite 0.1 (v0.1)

The _csps-suite_ is dedicated to CSPS processing using libcsps. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers software for CSPS processing results visualization.

## Presentation

The main feature provided by _csps-suite_ is the actual front-end to _libcsps_ that allows process camera logs-files through CSPS process. The following page gives the documentation of this feature : 

* [csps-process - CSPS processing front-end](csps-process_beta 0.1) <br>

The following features are related to operation on processed camera logs-files through CSPS such as query on position and orientation and overall results 3D-visualization : 

* [csps-frustum - Camera sensor frustum intersection detection](csps-frustum_beta 0.1) <br>
* [csps-query - Query on CSPS-processed logs-files simple interface](csps-query_beta 0.1) <br>
* [csps-view - CSPS processing results 3D-visualization](csps-view_beta 0.1) <br>

The following features are all [Elphel](http://www3.elphel.com/) devices related. They offer audit and cleaning procedures of the camera logs-files in order to remove hardware failures. The following pages give access the feature-related documentation : 

* [csps-elphel-audit - Audit of logs-file](csps-elphel-audit_beta 0.1) <br>
* [csps-elphel-cat - Display of logs-files content](csps-elphel-cat_beta 0.1) <br>
* [csps-elphel-decompose - Decomposition of logs-files](csps-elphel-decompose_beta 0.1) <br>
* [csps-elphel-extract - Extraction of segment of the logs-files](csps-elphel-extract_beta 0.1) <br>
* [csps-elphel-recompose - Recomposition of logs-files](csps-elphel-recompose_beta 0.1) <br>
* [csps-elphel-validate - Validation of logs-files](csps-elphel-validate_beta 0.1) <br>

Those last features have been developed in order to provides tools to repairs the known hardware failure that can occur.

## Development

The _csps-suite_ current release is 0.1 (v0.1). The master branch contains the state of the beta 0.2 version. Read the [development logs](Development) for more information and documentation about the current state of the master branch.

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

    $ git clone https://github.com/FoxelSA/csps-suite.git --recursive
    $ cd csps-suite
    $ git checkout v0.1

To build the binaries using make, use the command : 

    $ make clean && make all

To install or uninstall the binaries on the local computer, use the command : 

    # make install
    # make uninstall

To generate the documentation, use the command : 

    $ make documentation

When documentation is generated, the previous one is preliminary removed.