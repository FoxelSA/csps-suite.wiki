## Overview

The _csps-elphel-audit_, specific to [Elphel](http://www3.elphel.com/) manufacturer, allows to generate audits of camera logs-files provided after camera captures. The audit procedure consists in logs-files reading in order to extract important information that describe the logs-files.

## Usage

The _csps-elphel-audit_ software expect the following arguments and parameters : 

    --path -p

    Path to the directory that contains the logs-files to audit.

## Demonstration

Considering a logs-file coming form an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device, the audit process dumps the following information : 

    Auditing : log-validated.log-00001
      Start       : 2014-05-21T15:34:23+00:00
      Stop        : 2014-05-21T15:38:24+00:00
      Bytes       : 38375424
      CGC-64      : 0
      Records     : 599616
      Range (MAS) : 1400686463.155659 - 1400686704.155659
      Span  (MAS) : 0000000241.000000
      Steps (MAS) : 0000000000.500000 - 0000000000.500000
      Synch (MAS) : 1400686463.155638 - 0000000000.000021
      Range (IMU) : 1400686462.825026 - 1400686704.311818
      Span  (IMU) : 0000000241.486792
      Steps (IMU) : 0000000000.000403 - 0000000000.000409
      Range (GPS) : 1400686462.719448 - 1400686703.716327
      Span  (GPS) : 0000000240.996879
      Steps (GPS) : 0000000000.000000 - 0000000000.999988

The first information gives the initial and final time, in human readable form, of camera trigger (master event) found in the logs-file. The size, in bytes, and the 64-congruence condition are then given. The _Records_ field gives the number of complete event-records contained in the file.

The next fields give initial and final timestamps, the time range and the minimum and maximum time interval between events of the same type, for all event types. For master events (_MAS_), the _Synch_ field gives the initial master timestamp found in the logs-file and the time difference with event-logger timestamp.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
