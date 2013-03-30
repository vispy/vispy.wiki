OpenGL wrapper API
==================

This document describes the full specification of the OpenGL wrapper API.


Overview
--------

This layer encapsulates raw OpenGL 2.0 features in a simpler object-oriented interface.


Interface
---------

All GL objects are created and configured. Then, this module creates three functions:

  * `initializeGL()`
  * `paintGL()`
  * `resizeGL(width, height)`

which should be called from the corresponding functions in the GUI backend (Qt, wx, glut, etc.).

Also, the GL objects have update methods which can be used to update any parameter of the objects (vertex buffer data, textures, uniform values, etc.).


Examples
--------

### Example 1: triangle

This example displays a triangle with a gradient of colors between each corner.

    vbo = VertexBuffer([...])  # TODO
    shaders = VertexShader(...)  # TODO
    # ...


### Example 2: ...



Full specification
------------------

### `VertexBuffer` class

...

