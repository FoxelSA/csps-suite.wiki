## Overview

Considering geolocation applications, it is often useful to define a local metric flat frame attached to a given location on earth. This page gives the definition of _ELMFF_, for earth local metric flat frame, used by some software of the suite. An example of application is the positioning of a metric point-cloud on earth.

## Earth local flat frame

Considering a geoposition given by a longitude and a latitude _(&lambda;,&phi;)_ in decimal degrees and an altitude _h_ in metres, the **R3** euclidian frame defined by the spherical coordinates frame attached to the geoposition is called _ELFF_ for earth local flat frame. The following image gives an two-dimensional illustration of the _ELFF_ frame : 

<p align="center">
<img src="https://github.com/FoxelSA/csps-suite/blob/master/doc/image/release-v0_2/csps-earth/ELMFF.png?raw=true" width="256"> 
</p>

The geoposition is called _ELFF_ central point and is represented in _red_ on the image. The _green_ and _blue_ axis are the _ELFF_ euclidian frame associated to latitude and altitude, the green circle representing the earth mean radius and the dashed black circle gives the geoposition altitude circle. The frame attached is direct in the sense that we have : 

&nbsp;&nbsp;&nbsp;&nbsp;**z** = **x** &times; **y**

where **x** and **y** vectors are associated with longitude and latitude, respectively.

Considering a second geoposition _(&Lambda;,&Phi;,H)_, its _ELFF_ position _(&Lambda;',&Phi;',H')_ is computed as follows : 

&nbsp;&nbsp;&nbsp;&nbsp;&Lambda;' = &Lambda; - &lambda; <br>
&nbsp;&nbsp;&nbsp;&nbsp;&Phi;' = &Phi; - &phi; <br>
&nbsp;&nbsp;&nbsp;&nbsp;H' = H - h

It follows that this frame is not a metric frame, the longitude and latitude still being expressed in decimal degrees as altitude remains in metres.

## Earth local metric flat frame

The _ELMFF_, for earth local metric flat frame, adds an normalization in order to retrieve pseudo-metric expression for the longitude and latitude. Expecting decimal degrees, the scale factor is computed as follows : 

&nbsp;&nbsp;&nbsp;&nbsp;s = 2&pi;R / 360

where _R_ is the altitude of the central point from earth center. The transformation becomes then : 

&nbsp;&nbsp;&nbsp;&nbsp;&Lambda;' = ( &Lambda; - &lambda; )s <br>
&nbsp;&nbsp;&nbsp;&nbsp;&Phi;' = ( &Phi; - &lambda; )s <br>
&nbsp;&nbsp;&nbsp;&nbsp;H' = H - h

Of coarse, _ELMFF_ can only be seen as a metric frame only for points that remain near its central point. The metric error increases with the increase of the distance to _ELMFF_ central point.