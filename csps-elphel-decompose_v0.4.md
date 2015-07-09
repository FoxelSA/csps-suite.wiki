## Overview

<p align="justify">
The <i>csps-elphel-decompose</i> software allows to parse logs-files coming from <a href="http://www3.elphel.com/">Elphel</a> camera devices in order to detect event records timestamps anomalous intervals. When an anomaly is detected, the software creates different logs-files to separates continuous event records sequences. Anomaly is defined as two timestamps separated by an time interval above a threshold.
</p>

<p align="justify">
One has to keep in mind that logs-files decomposition should be used only after event records timestamp-based sorting. Otherwise, the splitting condition can be triggered by asynchronous type-based events records storage.
</p>

## Usage

<p align="justify">
The <i>csps-elphel-decompose</i> software expects the following arguments and parameters. Starting with the stream arguments and parameters : 
</p>

    --source -s

    Directory that contains the logs-files to decompose.

    --destination -d

    Directory that recieves the decomposed logs-files.

<p align="justify">
The splitting configuration is made through the following arguments and parameters : 
</p>

    --interval -i

    Minimal interval duration, in floating point seconds, between two
    events timestamps that trigger a decomposition.

## Demonstration

<p align="justify">
Considering logs-files coming from and <a href="http://www3.elphel.com/eyesis-4pi">eyesis4pi</a> camera device, the software output is given by : 
</p>

    ...
    Decomposing : log-container.log-00002
        log-container.log-00001
        log-container.log-00002
        log-container.log-00003
        log-container.log-00004
    Decomposing : log-container.log-00005
        log-container.log-00005
    Decomposing : log-container.log-00001
        log-container.log-00006
    ...

<p align="justify">
On this example, the first source logs-file is split in four sequences due to anomalous event records intervals that trigger the splitting condition. The two others logs-files remains unchanged through this decomposition process.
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
