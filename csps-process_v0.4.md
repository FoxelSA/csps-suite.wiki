## Overview

<p align="justify">
The <i>csps-process</i> software is the front-end to the <a href="https://github.com/FoxelSA/libcsps">CSPS library</a>. It is responsible to make the link between processing structure, topology file and the library front-end function. It is through this software that CSPS processing of the logs-files is achieved.
</p>

## Usage

<p align="justify">
The <i>csps-process</i> software expects the following arguments and parameters : 
</p>

    --path -p

    Path to the CSPS directory structure.

    --topology -t

    CSPS topology file to consider for CSPS processing.

## Demonstration

<p align="justify">
This software is a simple front-end to CSPS implemented in <i>libcsps</i>. See <a href="https://github.com/FoxelSA/libcsps/wiki"><i>libcsps</i> wiki</a> for more information on CSPS processing and topology files.
</p>

## Compilation

<p align="justify">
The software binary can be build using its specific makefile by simply typing in its base directory :
</p>

    $ make clean && make build [OPENMP=false]

<p align="justify">
The binary is placed in the local bin directory and is not copied in the <i>csps-suite</i> main bin directory. To generate the documentation, use the command : 
</p>

    $ make clean-documentation && make documentation

<p align="justify">
To install or uninstall the binaries on the local computer, use the commands :
</p>

    # make install
    # make uninstall
