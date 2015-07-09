## Overview

<p align="justify">
The <i>csps-elphel-sort</i> software is used to sort event records of logs-files coming from <a href="http://www3.elphel.com/">Elphel</a> camera devices according to their timestamp, in growing order. Event records are considered only through their timestamp without distinguishing their type. A sequential implementation of merge-sort is used to sort events records efficiently.
</p>

## Usage

<p align="justify">
The <i>csps-elphel-sort</i> software expects the following arguments and parameters : 
</p>

    --source -s

    Directory that contains the logs-files to sort.

    --destination -d

    Directory that receives the sorted logs-files.

## Demonstration

<p align="justify">
The following terminal output of the software is obtained considering logs-files coming from an <a href="http://www3.elphel.com/eyesis-4pi">eyesis4pi</a> camera device : 
</p>

    ...
    Sorting : log-container.log-00001
        Exported in log-container.log-00001
    Sorting : log-container.log-00012
        Exported in log-container.log-00002
    Sorting : log-container.log-00002
        Exported in log-container.log-00003
    ...

<p align="justify">
The exported logs-files contain the exact same event records as their corresponding source logs-file but sorted in growing order according to their timestamp.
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
