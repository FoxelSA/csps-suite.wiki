## Overview

The _csps-elphel-validate_ software is used to validate logs-file coming from [Elphel](http://www3.elphel.com/) camera devices. The validation is based on logs-file size, assuming that logs-files under a given amount of bytes should contain invalid data.

## Usage

The _csps-elphel-audit_ software expect the following arguments and parameters. Starting with the stream arguments and parameters : 

    --source -s

    Directory that contains the logs-files considered as input.

    --destination -d

    Directory that recieves the validated logs-files.

The minimum tolerated size can be set using the following arguments and parameters : 

    --minimum-size -m

    Minimum size, in bytes, above which logs-file are validated.

## Demonstration

The following terminal output of the software considering logs-files coming from an [eyesis4pi](http://www3.elphel.com/eyesis-4pi) camera device illustrates the validation process : 

    ...
    Validating   : log-recomposition.log-00016
      Exportation    : log-validated.log-00003
    Validating   : log-recomposition.log-00007
      Exportation    : log-validated.log-00004
    Validating   : log-recomposition.log-00008
      Exportation    : log-validated.log-00005
    Invalidating : log-recomposition.log-00003
      Exportation    : Not exported
    ...

The _log-recomposition.log-00016_ input logs-file is validated and is exported in the _log-validated.log-00003_ logs-file. The two next input logs-files are also validated when the last one is invalidated, and so, not exported.

## Compilation

The software binary can be build using its specific makefile by simply typing in its base directory :

    $ make clean && make

The binary is placed in the local bin directory and is not copied in the csps-suite main bin directory. To generate the documentation, use the command : 

    $ make clean-documentation && make documentation

To install or uninstall the binaries on the local computer, use the commands :

    # make install
    # make uninstall
