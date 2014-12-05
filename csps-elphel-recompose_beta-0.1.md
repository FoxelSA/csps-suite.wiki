## Overview

The _csps-elphel-recompose_ software allows to considers logs-files coming from [Elphel](http://www3.elphel.com/) camera devices and to detect which files are contigous in order to append them. As a results, the software outputs are logs-files that contains the longest continuous camera capture logs in single logs-files. This operation follows typically the decomposition process.

The recomposition is based on IMU-event timestamps analysis. If the last and first timestamps of two different logs-files are below a given interval, the logs-files are appended in the same output logs-file.

## Usage

The _csps-elphel-recompose_ software expect the following parameters : 

    --decomposed -d

    Path that contains the logs-files to consider for recomposition. Typically,
    this input folder is the output folder of the csps-elphel-decompose output
    directory.

    --recomposed -r

    Path to the directory that recieves the recomposed logs-files.

    --interval -i

    Maximum interval, in floating point seconds, that induce a recomposition.

## Demonstration

The following terminal outputs of the software is obtained using logs-files coming from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    Recomposing log-recomposition.log-00001
      log-decomposition.log-00042
    Recomposing log-recomposition.log-00002
      log-decomposition.log-00006
      log-decomposition.log-00018
      log-decomposition.log-00020
    Recomposing log-recomposition.log-00003
      log-decomposition.log-00021
    Recomposing log-recomposition.log-00004
      log-decomposition.log-00022
      log-decomposition.log-00024
      log-decomposition.log-00026
      log-decomposition.log-00028
    ...

The _log-recomposition.log-00001_ output logs-file is created considering only one segment, meaning that no other logs-file can be considered as contigous to the file dumped just below in the terminal.

The _log-recomposition.log-00002_ output logs-file is obtained appending the three displayed logs-files. The appending order follows the terminal output order.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
