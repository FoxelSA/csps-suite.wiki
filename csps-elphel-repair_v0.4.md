## Overview

<p align="justify">
The <i>csps-elphel-repair</i> software is used to repair most of the hardware malfunctions that appear in logs-files coming from <a href="http://www3.elphel.com/">Elphel</a> camera device during inappropriate usage. This software should be used on logs-file induced by the merge of logs-files coming from a single record session. Moreover, the merged logs-files should be sorted to ensure a reliable repairing of the logs-files. The automatic decomposition can then be used directly on this software output files, but an additional sort is safer.
</p>

<p align="justify">
The software filtering procedure starts by the validation of each imported event records to detects if it has been filled with random data using a probabilistic algorithm. It then leaves a probability of 5.9605e-08 of failure.
</p>

<p align="justify">
With the exception of <i>GPS</i> event records, the software detects if records appear more than once in the input logs-file. In those cases, it only exports the first found record in the output logs-file. This verification is based on event records timestamps. 
</p>

<p align="justify">
The specific <i>GPS</i> event records processing has to detect contiguous groups of five <i>GPS</i> measures containing each four <i>NMEA</i> sentences. The first task of the software is to detect beginning of the groups that are defined by the <i>GGA</i> sentence with nearest proximity to the lower integer seconds according to its <i>GPS</i> clock with a millisecond precision. It then ensures that each group of twenty sentences has the expected structure, that is five consecutive blocks of <i>GGA</i>, <i>GSA</i>, <i>RMC</i> and <i>VTG</i> sentences in this order. It also checks that the five blocks have the same integer <i>GPS</i> clock based on <i>GGA</i> and <i>RMC</i> sentences and assuming a five Hertz operating device. It finally checks that each of the five <i>GPS</i> measures is valid and contain an exploitable geoposition based on <i>GGA</i> fixes. The repeated groups of measures are also detected and discarded.
</p>

<p align="justify">
Master events are also subject to a specific filtering procedure. In some rare occasions, master timestamps are far away from their synchronization timestamp. In those cases, the events that carry such anomaly are simply removed from the logs-files.
</p>

## Usage

<p align="justify">
The <i>csps-elphel-repair</i> software expects the following stream arguments and parameters : 
</p>

    --source -s

    Directory that contains the logs-files to repair.

    --destination -d

    Directory that recieves the repaired logs-files.

## Demonstration

<p align="justify">
The following terminal output of the software is obtained considering the sorted logs-file obtained by merging logs-files coming from a single record session of an <a href="http://www3.elphel.com/eyesis-4pi">eyesis4pi</a> camera device : 
</p>

    Repairing : log-container.log-00001
        log-container.log-00001 - 35 event(s) discarded

<p align="justify">
On this example <i>35</i> event records have been removed through the filtering procedure provided by the <i>csps-elphel-repair</i> software.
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
