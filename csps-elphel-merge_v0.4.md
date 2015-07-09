## Overview

<p align="justify">
The <i>csps-elphel-merge</i> software merges the logs-files provided in the source directory. There is no condition on input logs-files appending order in the output logs-file.
</p>

## Usage

<p align="justify">
The <i>csps-elphel-merge</i> software expects the following stream arguments and parameters : 
</p>

    --source -s

    Path to the directory that contains the logs-files to merge.

    --destination -d

    Path to the directory that recieves the merged logs-files.

## Demonstration

<p align="justify">
The following output of the software was obtained considering logs-files from an <a href="http://www3.elphel.com/eyesis-4pi">eyesis4pi</a> camera device : 
</p>

    Merging : log-container.log-00001
        log-container.log-00011
        log-container.log-00007
        ...
        log-container.log-00021

<p align="justify">
The order of logs-files appending depends mostly on the considered file system and the way it lists files in a directory.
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
