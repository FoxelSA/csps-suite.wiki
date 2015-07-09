## Overview - csps-suite 0.4

<p align="justify">
The <i>csps-suite</i> is dedicated to CSPS processing using <i>libcsps</i>. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers softwares for CSPS processing results visualization and exportation.
</p>

## Presentation

<p align="justify">
The main feature provided by <i>csps-suite</i> is the actual front-end to the <i>libcsps</i> that allows camera logs-files processing through CSPS library. This feature is documented on the following page : 
</p>

* [csps-process - CSPS processing front-end](csps-process_v0.3)

<p align="justify">
The following features exploits the CSPS processing results in differents contexts. The processed data are mainly engaged in geodetic solutions and in data territorial representation and management. Documentation of those features are given by the following pages :  
</p>

* [csps-view - Results visualization](csps-view_v0.3)
* [csps-export - Results specific exportation](csps-export_v0.3)

<p align="justify">
The suite comes also with tools related to <a href="https://github.com/openMVG/openMVG/">OpenMVG</a> for a priori filtering of image pairs using camera inertial system. The following page give the documentation related to this feature : 
</p>

* [csps-frustum - Inertial image filtering](csps-frustum_v0.3)

<p align="justify">
Due to inevitable hardware malfunctions, the <i>csps-suite</i> provides logs-files preparation softwares to solve every known hardware issues. A strategy of logs-files pre-processing have been established through the following series of softwares that are documented on their respective page : 
</p>

* [csps-elphel-audit - Auditing](csps-elphel-audit_v0.3)
* [csps-elphel-cat - Content display](csps-elphel-cat_v0.3)
* [csps-elphel-decompose - Automatic decomposition](csps-elphel-decompose_v0.3)
* [csps-elphel-merge - Event records merging](csps-elphel-merge_v0.3)
* [csps-elphel-repair - Event records repairing](csps-elphel-repair_v0.3)
* [csps-elphel-sort - Event records sorting](csps-elphel-sort_v0.3)

<p align="justify">
Each of those tools can be used separately to realize specific task or to establish a different logs-files preparation strategy.
</p>

## Development

<p align="justify">
The <i>csps-suite</i> current release is 0.4 (v0.4). The master branch contains the state of the current beta version. Read the <a href="https://github.com/FoxelSA/csps-suite/wiki/Development">development logs</a> for more information and documentation about the current state of the master branch.
</p>

## Dependencies

<p align="justify">
The <i>csps-suite</i> comes with the following package (Ubuntu 14.04 LTS) dependencies : 
</p>

* __build-essential__

* __mesa-common-dev__

* __libglu1-mesa-dev__

* __freeglut3-dev__

* __libjson-c-dev__

<p align="justify">
and the following provided sub-modules : 
</p>

* __libcsps 0.3__ <[libcsps repository](https://github.com/FoxelSA/libcsps/tree/v0.3)>

* __libinter 0.3__ <[libinter repository](https://github.com/FoxelSA/libinter/tree/v0.3)>

* __libfastcal 1.3__ <[libfastcal repository](https://github.com/FoxelSA/libfastcal/tree/v1.2)>

<p align="justify">
Documentation is built using doxygen.
</p>

## Compilation

<p align="justify">
To clone the repository, use the command : 
</p>

    $ git clone https://github.com/FoxelSA/csps-suite.git --recursive
    $ cd csps-suite
    $ git checkout v0.4

<p align="justify">
To build sub-modules and binaries with make, use the command : 
</p>

    $ make clean-all && make [OPENMP=false]

<p align="justify">
To rebuild the binaries without rebuilding sub-modules : 
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
To rebuild sub-modules only, use the command : 
</p>

    $ make clean-modules && make modules [OPENMP=false]

<p align="justify">
To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands : 
</p>

    # make install
    # make uninstall