# Primitive Visuals and Visual Backends

WARNING: This is a draft/proposal for future changes to VisPy 1.0 and above.

## Overview

Current VisPy (0.7 and below) is written with only OpenGL in mind. The world has evolved and there are other visualization technologies to consider (Vulkan, WebGPU, etc). This page discusses a new separation of responsibilities, a redesign, of the VisPy library in an attempt to leverage these new technologies while still providing the same (or very similar) high level interfaces. These high level interfaces include the plotting API, the SceneCanvas, and Visuals. The goal of this redesign is to rely on other lower-level libraries (ex. datoviz) for a specific set of "primitive" Visuals and for VisPy to build off of these. The below sections define the basic set of Visual primitives and the functionality they must provide to replace existing VisPy functionality.

NOTE: Due to VisPy's dependence on OpenGL there are some major changes and backwards incompatibilities that will be involved in order to accomplish this redesign. There are some low-level OpenGL interfaces that have "leaked" into the higher level interfaces of VisPy. Additionally VisPy's OpenGL 2/ES shaders will likely need to be rewritten in GLSL 4+ to be accepted by these newer technologies (no small feat).

## Questions

1. Can 2D Visuals be used in 3D and vice versa?
2. 

## Primitives - 2D

### Line

// TODO

### Image

// TODO

### Markers

// TODO

### Polygon

?

### 2D Axes

// TODO

### Text

// TODO

## Primitives - 3D

### Mesh

// TODO

### Volume

// TODO

### 3D Axes