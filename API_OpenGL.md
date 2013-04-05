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


### Example 2: Basic line-drawing.

1. Create shader
2. Create vertex buffer
3. Assign buffer data to shader attributes
4. Draw primitives

        import pyvis.opengl as opengl

        def init_gl():
            program = opengl.ShaderProgram(
                opengl.VertexShader(vertex_code1),
                opengl.VertexShader(vertex_code2),
                opengl.FragmentShader(fragment_code),
                )  

            vertex_data = np.zeros(dtype=[
                ('pos', float, 3),
                ('color', float, 4),
                ]) 

            ## fill vertex_data here  

            vbo = Buffer(vertex_data)

        def paint_gl():
            with program:
                ## program takes care of locating/setting attributes, while
                ## vbo takes care of finding correct offset, stride, and data type
                program['in_position'] = vbo['pos']
                program['in_color'] = vbo['color']
                glDrawArrays(GL_LINE_STRIP, 0, len(vbo))




Full specification
------------------

### `VertexBuffer` class

...
