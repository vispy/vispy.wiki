OpenGL wrapper API
==================

This document describes the full specification of the OpenGL wrapper API.


Overview
--------

This layer encapsulates raw OpenGL 2.0 features in a simpler object-oriented interface.


Features
--------

* Make OpenGL API not suck
    * Object-oriented access to GL objects
    * No global variables--user never needs to bind() anything (context managers, hooray!) (LC: I _think_ this is possible without making any assumptions about the way GL API is used. Any counterexamples?)
* ShaderProgram class
    * Links multiple Shaders together
    * Provides easy access (read/write) to attributes and uniforms
    * Nicely formatted error messages
    * Introspection--anything OpenGL will tell us about the shader should be wrapped (uniform/attribute names and types, function signatures, etc.)
    * Debugging support--easy mechanism for returning data from GPU
* VertexShader & FragmentShader classes
    * Automatic shader compiling
    * Simple way to combine multiple parts of code, allowing for code addition and code templating.
* VertexBuffer class
    * Automatic conversion from numpy arrays
    * 'View' objects for accessing (read/write) specific fields or sub-regions of the buffer
    * glMapBuffer support
    * Appendable
* Texture classes (1D, 2D, 3D, cube?)
    * Image handling for standard texture use--image/video display
    * For passing arbitrary arrays to shaders (like Nicolas's Collection class). This will be a common use case; needs to be as painless as possible
* Picking support (AK: depends on implementation whether this fits in this layer.)
   * Perhaps with occlusion queries: http://www.opengl.org/registry/specs/ARB/occlusion_query.txt
   * Perhaps with a pre-render pass in which all pickable objects are drawn in a specific color
* Render to texture (FBO)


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

        import vispy.opengl as opengl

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
            with enable(program, vbo):
                ## program takes care of locating/setting attributes, while
                ## vbo takes care of finding correct offset, stride, and data type
                program['in_position'] = vbo['pos']
                program['in_color'] = vbo['color']
                glDrawArrays(GL_LINE_STRIP, 0, len(vbo))


### Example 3: Image class using a texture
   
    class Image(Visual):
        def __init__(self, data):
            self._texture = Texture2D()
            self._texture.set_data(data)
            self._progam = ShaderProgram(vertexAaShader, fragmentAAShader)
            self._vertices = ...
        def paint(self):
            with enable(self._texture, self._program):
                self._vertices.draw()  # or something similar

Full specification
------------------

### `VertexBuffer` class

### `Texture` class

    class Texture:
       def __init__(self, ...):
           # Can be instantiated a few ways:
               * Texture(shape, GL_Type, data_format, internal_format, target, level)
               * Texture(shape, dtype, data_format, internal_format)
               * Texture(data, data_format, internal_format)
           # If data is provided, it is automatically queued for upload.
           # If data_format or internal_format are unspecified, can we guess something appropriate?
           # If target is unspecified, we can probably guess it (but for example, GL_TEXTURE_1D_ARRAY
             must be specified manually)
 
       def _enable(self):
           # will be called from a context manager (e.g. the enable() function)
           # no bind() method!

       def _disable(self):
           # dito

       def set_data(self, data, rect=None, deferred=True):
           # accept a numpy array, upload to opengl
           # raise useful exception if data does not fit or if only 2**N size is allowed (on old systems)
           # allow setting subimage by giving a rectangle
           # allow deferred uploads--the data is not uploaded until it is actually needed.
             This allows the texture to be updated repeatedly between repaints without
             incurring any extra upload cost.

       def destroy(): # or clear() sounds a bit more friendly
           # Remove the texture from opengl
           # is also called from __del__ method or a class that wraps a Texture object
           # typically the user does not need this.
       
       @property  # read+wrie
       def minmagfilter(self):
           # accept a constant/enum or a string, or both?
      
       @property  # read+wrie
       def wrapmode(self):
           # accept a constant/enum or a string, or both?

       # further properties:
           * TEXTURE_BASE/MAX_LEVEL
           * TEXTURE_BORDER_COLOR
           * TEXTURE_LOD_BIAS
           * TEXTURE_MIN/MAX_LOD
           * TEXTURE_SWIZZLE_*

    class Texture1D(Texture):
        pass
    class Texture2D(Texture):
        pass
    class Texture3D(Texture):
        pass
    
    class LazyTexture(Texture):
        # I don't think we need an extra class, but here I write it
        # as a subclass to indicate/explore what would be needed extra.
        
        def set_data(self, data, rect=None, deferred=True):
            if deferred:
                # Store references, which are cleared after data is uploaded to opengl. 
                self._pending_data = data  # Cannot be a weakref
                self._pending_rect = rect
            else:
                # Called from _enable method if data is pending
                # Upload data, etc. Errors with regard to invalid data etc. are raised *now*,
                # which will usually be in a paint callback
       
        def clear(self):
            # Remove texture from OpenGl memory. Context need to be current.
    

