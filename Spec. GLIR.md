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

* `<command>` is one of 9 command types: `CREATE DELETE ACTIVATE DEACTIVATE SIZE DATA SHADERS UNIFORM ATTRIBUTE`
* `<ID>` is an integer unique within the current GL context that is used as a reference to a GL object. It is the responsibility of the code that generates the command to keep track of id's and to ensure that they are unique.
* The number of arguments and their type differs per command and are explained further below.


### The CREATE command
    
    ('CREATE', <id>, <class:str) 
    # Example:
    ('CREATE', 4, 'VertexBuffer')

The create command is used to create a new GL object. It has one string argument that can be any of `Program VertexBuffer IndexBuffer Texture2D Texture3D FrameBuffer RenderBuffer`. 


### The DELETE command

    ('DELETE', <id>)
    # Example:
    ('DELETE', 4) 

The delete command is used to delete the GL object corresponding to the given id. If the id does not exist, this command is ignored. This command does not have arguments. 


### The ACTIVATE command

    ('ACTIVATE', <id>)
    # Example:
    ('ACTIVATE', 4) 

The activate command is used to activate the object with the given id. This command does not have any arguments. 


### The DEACTIVATE command

    ('DEACTIVATE', <id>)     
    # Example:
    ('DEACTIVATE', 4) 

The deactivate command is used to deactivate the object with the given id. This command does not have any arguments. 


### The SIZE command

    ('SIZE', <id>, <size:int>) 
    # Example"
    ('SIZE', 4, 500) 

This command applies to objects of type VertexBuffer, IndexBuffer, Texture2D, Texture3D and RenderBuffer.

The size command is used to set the size of the object with the given id. This command has one integer argument. The GLIR implementation should be such that if the size argument corresponds to the current size, it is ignored. The high level implementation can produce a SIZE command in order to discard pending DATA commands.

### The DATA command

    ('DATA', <id>, <offset:int>, <data:array>)
    # Example:
    ('DATA', 4, 100, <array 200x2>)

This command applies to objects of type VertexBuffer, IndexBuffer, Texture2D, Texture3D and RenderBuffer.

The data command is used to set the data of the object with the given id. This command has one integer argument for offset, and one for the array of data. For example:

 
### The SHADERS command

    ('SHADERS', <id>, <vertex-code:str>, <fragment-code:str>)
    # Example:
    ('SHADERS', 4, "void main (){ ...}", "void main (){ ...}")

This command is used to set the GLSL source code for a program object. The code for the vertex and fragment shader are given as strings:


### The UNIFORM command

    ('UNIFORM', <id>, <name:str>, <type:str>, <data:array/tuple>)
    # Examples:
    ('UNIFORM', 4, 'u_scale', 'vec3', <array 3>)
    ('UNIFORM', 4, 'u_tex', 'sampler2D', 6)

This command is used to set the uniform of a program object. A uniform has a string name, a type, and a value. 

The type can be 'float', 'vec2', 'vec3', 'vec4', 'int', 'ivec2', 'ivec3', 'ivec4', 'bool', 'bvec2', 'bvec3', 'bvec4', 'mat2', 'mat3', 'mat4', 'sampler2D', 'sampler3D'. If the type is a `sampler`, the value should be an integer that corresponds with the texture object that should be bound to the uniform. In all other cases, the value must be list or array with number of elements that matches with the type. For example:

Discussion: for the uniform and attribute commands, the type argument should not strictly be necessary, but it makes the GLIR implementation simpler. Plus in gloo we *have* this information.


### The ATTRIBUTE command

    ('ATTRIBUTE', <id>, <name:str>, <type:str>, <data:tuple>)
    # Examples:
    ('ATTRIBUTE', 4, 'a_position', 'vec3', (5, 4, 0))  # Buffer id 5, stride 4, offset 0
    ('ATTRIBUTE', 4, 'a_color', 'vec3', (0, 1, 0, 0))  # All vertices in red


This command is used to set the attribute of a program object. An attribute has a string name, a type, and a value.

The type can be 'float', 'vec2', 'vec3', 'vec4'. If a VBO is to be used, the value is a tuple `(vbo-id, stride, offset)`. If the reference to the VBO is zero, the remaining elements represent the data to pass to `glVertexAttribNf`. For example:


### The DRAW command

    ('DRAW', <id>, <mode:enum>, <selection:tuple>)
    # Examples:
    ('DRAW', 4, GL_LINES, (0, 100))  # Draw 100 lines
    ('DRAW', 4, GL_POINTS, (5, GL_UNSIGNED_INT, 100))  # Draw 100 lines using index buffer with id 5

This command is used to draw the program. It has a `mode` argument which must be an enum (int): GL_POINTS, GL_LINES, GL_LINE_STRIP, GL_LINE_LOOP, GL_TRIANGLES, GL_TRIANGLE_STRIP, or GL_TRIANGLE_FAN. 

If the `selection` argument has two elements, it refers to start and count (integers). If it has three elements, it contains `(<index buffer id>, gtype, count)`. 

----

Old spec below .. in progress

----



* `PROGRAM <PID>`
* `DELETE <PID>`
* `SHADERS <PID> <VERTEX_CODE:string> <FRAGMENT_CODE:string>`
* `DRAW <PID> <PRIMITIVE_TYPE> [<BID>]` (`<BID>` for the index buffer)

#### PRIMITIVE_TYPE

`<PRIMITIVE_TYPE>` is a string among:

* `TRIANGLES`
* `POINTS`
* etc.


### Uniforms and attributes

* `UNIFORM <UID> <PID> <NAME:string>`
* `ATTRIBUTE <AID> <PID> <NAME:string>`
* `DATA <UID> <DATA>` (for uniforms)
* `DATA <AID> <BID>` (for attributes)


### Buffer

* `VERTEX_BUFFER <BID>`
* `INDEX_BUFFER <BID>`
* `DELETE <BID>`
* `SIZE <BID> <SIZE:int>`
* `DATA <BID> <DATA> [<OFFSET:int>]`


### Texture

* `TEXTURE1D|TEXTURE2D|TEXTURE3D <TID>`
* `DELETE <TID>`
* `SIZE <TID> <SIZE:tuple>`
* `DATA <BID> <DATA> [<OFFSET:tuple>]`


### FrameBuffer

TODO

* `FRAMEBUFFER <ID>`
* `DELETE <ID>`


### RenderBuffer

TODO

* `RENDERBUFFER <ID>`
* `DELETE <ID>`


### MISC

* `CLEAR <MASK:enum> <COLOR:tuple>`
* `SET <NAME:string> <VALUE:tuple>`

#### MASK

`MASK` is one of:

* `COLOR`
* `DEPTH`
* `STENCIL`


#### NAME

`NAME` is one of:

* `blendColor`
* `depthFunc`
* `scissor`
* etc.



