## Overview - csps-suite 0.1

The _csps-suite_ is dedicated to CSPS processing using libcsps. It provides a serie of softwares used for camera logs-files preparation and validation according to manufacturers standards. It comes with a main software that is responsible of CSPS processing of the camera logs-files and also offers software for CSPS processing results visualization.

## Presentation

The main feature provided by _csps-suite_ is the actual front-end to _libcsps_ that allows process camera logs-files through CSPS library. This feature is documented on the following page : 

* [csps-process - CSPS processing front-end](csps-process_beta 0.1) <br>

The following features exploits the CSPS-processed logs-files in differents contexts. The processed data are mainly engaged in raw data representation and management and in 3D reconstruction data pre-processing. Documentation of those feature are given by the following pages :  

* [csps-view - result visualization](csps-view_beta 0.1) <br>
* [csps-export - case-specific processed data exportation](csps-export_beta 0.1) <br>

Due to inevitable hardware malfunction, the _csps-suite_ provides logs-files pre-processing software to solve every known failure cases that are : 

* The same timestamp is repeated for a block of _20_ events
  * That induce the necessity to rebuild correctly the timestamp
* The same timestamp is repeated while GPS signal is lost
  * The empty sentence can have a large delay on their timestamp
  * That also induce reconstruction of timestamps and GPS-event removal
* Some event-logger event are filled with random data
  * Those cases have to be removed from the logs-files
* Some blocks of events are successuvely written two or three times in some cases
  * The repeated block have to be removed
* In some cases, record that have been capture at different times, event if the camera was switch off, can be appended in the same logs-file.
   The logs-files have to be segmented and re-appended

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