**Name:** M S Suraj

**E-mail:** mssurajkaiga@gmail.com

**Telephone:** 91-7507164048

**Time zone:** UTC +05:30 (Indian Standard Time)

**IRC:** mssurajkaiga

**Github:** mssurajkaiga

**Skype:** mssurajkaiga

**Twitter:** mssuraj2010

**Blog:** http://www.mssuraj.in

## Proposal Title
Implementing Visuals layer and related functionality in vispy

## Proposal Abstract
Vispy currently offers a Pythonic interface to OpenGL, gloo, which requires the knowledge of OpenGL and shaders. The next step towards achieving Vispy's primary goal, ie  providing independence from OpenGL for the end-users, is the visuals layer. The visuals layer provides an abstraction layer over gloo and lets you create and modify visual objects on the scene with a Pythonic interface. The objective of this proposal is to implement high-priority visuals using the visuals architecture and related functionality for the same.

## Proposal Detailed Description/Timeline
This is a rough sketch of the features I plan to implement and how I intend to implement them.
 
### Basic Visuals
* Line - Implemented but further extension can be done
* Polygon
* Disc
* Text
* Mesh

### Attributes
* Fill
* Stroke
* Painting - Solid color, Gradients

## Contributions

### Merged
* https://github.com/vispy/vispy/pull/109

### Unmerged
* https://github.com/vispy/vispy/pull/191
* https://github.com/vispy/vispy/pull/190

## Programming Experience

## Other Schedule Information

I have my final semester exams from 2nd to 15th March and will be returning home on 16th March (midway Community Bonding Period). So during this period I won't be contributing much code, just lightly reading up relevant references and documentation.
Apart from these I have my summer vacation till August 1st when my college reopens. As the first few weeks won't be heavy, I can contribute as per GSOC timeline.

## References

http://cyrille.rossant.net/back-from-our-first-vispy-code-camp-at-esrf/

https://github.com/vispy/vispy/wiki/Tech.%20Visuals-and-scene-graph

https://github.com/vispy/vispy/issues/158

https://bitbucket.org/rndblnch/seagull/

https://developer.mozilla.org/en-US/docs/Web/SVG/Tutorial/Basic_Shapes