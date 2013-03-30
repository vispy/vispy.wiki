OpenGL wrapper API
==================

This document describes the full specification of the OpenGL wrapper API.


Overview
--------

This layer encapsulates raw OpenGL 2.0 features in a simpler object-oriented interface.


Ideas
-----

Many OpenGL objects should be enabled before use, and disabled afterwards. This smells like a context handler! I propose something like this:
   
    def paint(self):
        with enable(shader, texture):
            ... OpenGL calls go here

There are some loose ends, how to set the index of the textures, for instance, or how to define the uniforms. But something along these lines would be very helpful.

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

