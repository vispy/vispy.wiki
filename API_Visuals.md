Visuals API
===========

This document describes the full specification of the visuals API. This layer allows to create visual objects that contain a bunch of similar primitives (e.g. set of lines, set of points, set of triangles...). The rationale is that multiple primitives of the same type can be rendered very efficiently with a single OpenGL command.


Overview
--------

Visual classes are divided into two categories: 

* _low-level visuals_ are responsible only for translating data into graphics. This means taking care of most OpenGL calls, preparing data and sending it to the GPU, supporting user-defined transformations, and supporting a range of optimization modes. These may be used in the absence of a scenegraph. For example: lines, triangles, particles, images.
* _high-level visuals_ are scenegraph objects that generally make use of one or more low-level visuals (although they are permitted to make their own OpenGL calls directly, if desired).  For example: surface plots, histograms, combined line+marker+errorbar plots, etc.

[Should one of these categories be given different names entirely?]


Low-level Visuals
-----------------
 
Low-level visuals are primarily concerned with the difficult task of getting data on-screen with a variety of constraints: visual appearance, performance, latency, and memory usage. In general, all of these constraints interact. If we optimize for best visual appearance, we are usually forced to give up performance, latency, and memory efficiency. If we optimize for latency (time duration from arrival of new data to display on-screen), we may need to sacrifice appearance, performance, and memory usage, and so on. 



Interface
---------


Examples
--------

### Example 1: ...

### Example 2: ...



Full specification
------------------


