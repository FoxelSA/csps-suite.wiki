## Overview

The _csps-elphel-repair_ software is used to repair most of the hardware malfunctions that appear in logs-files coming from [Elphel](http://www3.elphel.com/) camera device. This software should be used on logs-file induced by the merge of logs-files coming from a single record session. Moreover, the merged logs-files should be sorted to ensure a reliable repairing of the logs-files. The automatic decomposition can then be used directly on this software output files, but an additional sort is safer.

The software filtering procedure starts by the validation of each imported event records to detects if it has been filled with random data using a probabilistic algorithm. It then leave a probability of 5.9605e-08 of failure.

With the exception of GPS event records, the software detects if records appear more than once in the input logs-file. In those cases, it only exports the first found record in the output logs-file. This verification is based on event records timestamps. 

The specific GPS event records processing has to detect contigous groups of five GPS measures containing each four NMEA sentences. The first task of the software is to detect begining of the groups that are defined by the GGA sentence with nearest proximity to the lower integer seconds according to its GPS clock with a millisecond precision. It then ensures that each group of twenty sentences has the expected structure, that is five consecutive blocks of GGA, GSA, RMC and VTG sentences in this order. It also checks that the five blocks have the same integer GPS clock based on GGA and RMC sentences and assuming a five Hertz operating device. It finally checks that each of the five GPS measures is valid and contain an exploitable geoposition based on GGA fixes. The repeated groups of measures are also detected and discared.

## Usage

The _csps-elphel-repair_ software expects the following stream arguments and parameters : 

    --source -s

    Directory that contains the logs-files to repair.

    --destination -d

    Directory that recieves the repaired logs-files.

## Demonstration

The following terminal output of the software is obtained considering the sorted logs-file obtained by merging logs-files coming from a single record session of an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device : 

    Repairing : log-container.log-00001
        log-container.log-00001 - 35 event(s) discared

On this example _35_ event records have been removed throught the filtering procedure provided by the _csps-elphel-repair_ software.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make build [OPENMP=false]

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
