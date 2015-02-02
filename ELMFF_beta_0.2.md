## Overview

Considering geolocation applications, it is often useful to define a local metric flat frame attached to a given location on earth. This page gives the definition of ELMFF, for earth local metric flat frame, used by some software of the suite. An example of application is given by metric point-cloud alignment with earth on the base of GPS track of the camera.

## Earth local flat frame

Considering a geoposition given by a longitude and a latitude _(&lambda;,&phi;)_ in decimal degrees and an altitude _h_ in metres, the **R3** euclidian frame defined by the spherical frame attached to this geoposition is called ELFF for earth local flat frame. The following image gives an two-dimensional illustration of the ELFF frame : 

<p align="center">
<img src="https://github.com/FoxelSA/csps-suite/blob/master/doc/image/release-v0_2/csps-earth/ELMFF.png?raw=true" width="256"> 
</p>

The geoposition is called ELFF central point and is represented in red on the image. The green and blue axis are the ELFF euclidian frame associated to latitude and altitude, the green circle representing the earth mean radius and the dashed black circle gives the geoposition altitude.

Considering a secondary geoposition _(&Lambda;,&Phi;,H)_, its expression in ELFF is given by : 

&nbsp;&nbsp;&nbsp;&nbsp;&Lambda;' = &Lambda; - &lambda; <br>
&nbsp;&nbsp;&nbsp;&nbsp;&Phi;' = &Phi; - &lambda; <br>
&nbsp;&nbsp;&nbsp;&nbsp;H' = H - h

## Earth local metric flat frame