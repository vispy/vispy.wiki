# GL Intermediate Representation

We propose the specification of a simple intermediate representation for OpenGL. It provides a means to serialize a visualization, so that the high-level API and the part that does the GL commands can be separated, and even be in separate processes. 

GLIR is a high level representation that consists of commands without return values. In effect, the commands can be streamed from one node to another without having to wait for a reply. Only in the event of an error information needs to go in the other direction, but this can be done asynchronously.

The purpose for Vispy is to allow the usage gloo (our high level object oriented interface to OpenGL), while executing the visualization in the browser (via JS/WebGL). The fact that the stream of commands is one-directional is essential to realize reactive visualizations.

The separation between API and implementation also provides a nice abstraction leading to cleaner code.

GLIR commands are represented as tuples. As such the overhead for "parsing" the commands is minimal. The commands can, however, be serialized so they can be send to another process. Further, a series of GLIR commands can be stored in a file. This way we can store visualizations to disk that can be displayed with any application that can interpret GLIR.


## Specification

### The shape of a command 

GLIR consists of a sequence of commands that are defined as tuples. 
Each command has the following shape:

    (<command>, <ID>, [arg1, [arg2, [arg3]]])

* `<command>` is one of 14 commands: CREATE, DELETE, SHADERS, UNIFORM, ATTRIBUTE, DRAW, SIZE, SHAPE, DATA, WRAPPING, INTERPOLATION, ATTACH, USE, FUNC.
* In all commands except SET, `<ID>` is an integer unique within the current GL context that is used as a reference to a GL object. It is the responsibility of the code that generates the command to keep track of id's and to ensure that they are unique.
* The number of arguments and their type differs per command and are explained further below.


### CREATE
    
    ('CREATE', <id>, <class:str>) 
    # Example:
    ('CREATE', 4, 'VertexBuffer')

Applies to: All objects

The create command is used to create a new GL object. It has one string argument that can be any of 7 classes: 'Program', 'VertexBuffer', 'IndexBuffer', 'Texture2D', 'Texture3D', 'RenderBuffer', 'FrameBuffer'. 


### DELETE

    ('DELETE', <id>)
    # Example:
    ('DELETE', 4) 


Applies to: All objects

The delete command is used to delete the GL object corresponding to the given id. If the id does not exist, this command is ignored. This command does not have arguments. 


### SHADERS

    ('SHADERS', <id>, <vertex-code:str>, <fragment-code:str>)
    # Example:
    ('SHADERS', 4, "void main (){ ...}", "void main (){ ...}")

Applies to: Program

This command is used to set the GLSL source code for a Program object. The code for the vertex and fragment shader are given as strings:


### UNIFORM

    ('UNIFORM', <id>, <name:str>, <type:str>, <value>)
    # Examples:
    ('UNIFORM', 4, 'u_scale', 'vec3', <array 3>)
    ('UNIFORM', 4, 'u_tex', 'sampler2D', 6)

Applies to: Program

This command is used to set the uniform of a program object. A uniform has a string name, a type, and a value. 

The type can be 'float', 'vec2', 'vec3', 'vec4', 'int', 'ivec2', 'ivec3', 'ivec4', 'bool', 'bvec2', 'bvec3', 'bvec4', 'mat2', 'mat3', 'mat4', 'sampler2D', 'sampler3D'. If the type is a `sampler`, the value should be an integer that corresponds with the texture object that should be bound to the uniform. In all other cases, the value must be tuple or array with number of elements that matches with the type.

It is an error to provide this command before the shaders are set. After resetting shaders, all uniforms and attributes have to be re-submitted.

Discussion: for the uniform and attribute commands, the type argument should not strictly be necessary, but it makes the GLIR implementation simpler. Plus in gloo we *have* this information.


### ATTRIBUTE

    ('ATTRIBUTE', <id>, <name:str>, <type:str>, <value:tuple>)
    # Example: Buffer id 5, stride 4, offset 0
    ('ATTRIBUTE', 4, 'a_position', 'vec3', (5, 4, 0))
    # Example: All vertices in red
    ('ATTRIBUTE', 4, 'a_color', 'vec3', (0, 1, 0, 0))

Applies to: Program

This command is used to set the attribute of a program object. An attribute has a string name, a type, and a value.

The type can be 'float', 'vec2', 'vec3', 'vec4'. If a VBO is to be used, the value is a tuple `(vbo-id, stride, offset)`. If the first value element is zero, the remaining elements represent the data to pass to `glVertexAttribNf`. 

It is an error to provide this command before the shaders are set. After resetting shaders, all uniforms and attributes have to be re-submitted.

### DRAW

    ('DRAW', <id>, <mode:enum>, <selection:tuple>)
    # Example: Draw 100 lines
    ('DRAW', 4, GL_LINES, (0, 100))
    # Example: Draw 100 lines using index buffer with id 5
    ('DRAW', 4, GL_POINTS, (5, GL_UNSIGNED_INT, 100))

Applies to: Program

This command is used to draw the program. It has a `mode` argument which must be an enum (int): GL_POINTS, GL_LINES, GL_LINE_STRIP, GL_LINE_LOOP, GL_TRIANGLES, GL_TRIANGLE_STRIP, or GL_TRIANGLE_FAN. 

If the `selection` argument has two elements, it contains two integers `(start, count)`. If it has three elements, it contains `(<index-buffer-id>, gtype, count)`, where `gtype` is an enum (GL_UNSIGNED_BYTE, GL_UNSIGNED_SHORT, or GL_UNSIGNED_INT).


### SIZE

    ('SIZE', <id>, <size:int>) 
    # Example"
    ('SIZE', 4, 500) 

Applies to: VertexBuffer and IndexBuffer

The size command is used to set the size of the buffer with the given id. This command has one integer argument. The GLIR implementation should be such that if the size argument corresponds to the current size, it is ignored. The high level implementation can use the SIZE command to discard previous DATA commands.


### SHAPE

    ('SHAPE', <id>, <shape:tuple>, <format:enum>) 
    # Example"
    ('SIZE', 4, (500, 300, 3), GL_RGB) 

Applies to: Texture2D, Texture3D, RenderBuffer

The shape command is used to set the shape and format of the object with the given id. The shape tuple may contain the dimension for the color channels, but this information is ignored (format *should* be set). The GLIR implementation should be such that if the size and format arguments are not changed, it is ignored. The high level implementation can use the SHAPE command to discard previous DATA commands.


### DATA

    ('DATA', <id>, <offset>, <data:array>)
    # Example:
    ('DATA', 4, 100, <array 200x2>)

Applies to: VertexBuffer, IndexBuffer, Texture2D, Texture3D

The data command is used to set the data of the object with the given id. For VertexBuffer and IndexBuffer the offset is an integer. For textures it is a tuple that matches with the dimension of the texture.


### WRAPPING

    ('WRAPPING', <id>, <wrapping:tuple>)
    # Example:
    ('WRAPPING', 4, (GL_CLAMP_TO_EDGE, GL_CLAMP_TO_EDGE))

Applies to: Texture2D, Texture3D

Set the wrapping mode for each dimension of the texture. Each element must be an enum: GL_REPEAT, GL_CLAMP_TO_EDGE, or GL_MIRRORED_REPEAT.


### INTERPOLATION

    ('INTERPOLATION', <id>, <min:enum>, <mag:enum>)
    # Example:
    ('INTERPOLATION', 4, True, True)

Applies to: Texture2D, Texture3D

Set the interpolation mode of the texture for minification and magnification. The min and mag argument can both be either GL_NEAREST or GL_LINEAR.


### ATTACH

    ('ATTACH', <id>, <attachment:enum>, <object>)
    # Example:
    ('ATTACH', 4, GL_COLOR_ATTACHMENT0, 5)

Applies to: FrameBuffer

Attach color, depth, or stencil buffer to the framebuffer. The attachement argument can be GL_COLOR_ATTACHMENT0, GL_DEPTH_ATTACHMENT, or GL_STENCIL_ATTACHMENT. The object argument must be the id for a RenderBuffer or Texture2D.


### USE

    ('USE', <id>, <use:bool>)
    # Example:
    ('USE', 4, True)

Applies to: FrameBuffer

Turn the framebuffer on or off. When deactivating a frame buffer, the GLIR implementation should activate any previously activated framebuffer.

TODO: I don't like the name for this command very much. Maybe we just need a FRAMEBUFFER command to select framebuffer?



### FUNC

    ('FUNC', <gl-function-name>, [arg1, [arg2, [arg3]]])

The `FUNC` command is a special command that can be applied to call a variety of OpenGL calls. Use the documentation OpenGL for the required arguments.

Supported functions are in principle all gl functions that do not have a return value or covered by the above commands: glEnable, glDisable, glClear, glClearColor, glClearDepth, glClearStencil, glViewport, glDepthRange, glFrontFace, glCullFace, glLineWidth, glPolygonOffset, glBlendFuncSeparate, glBlendEquationSeparate, glBlendColor, glScissor, glStencilFuncSeparate, glStencilMaskSeparate, glStencilOpSeparate, glDepthFunc, glDepthMask, glColorMask, glSampleCoverage, glFlush, glFinish, glHint.
