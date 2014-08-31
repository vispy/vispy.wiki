# Gloo Intermediate Representation

We propose the specification of a simple intermediate language for gloo.

## What is gloo?

Gloo is an object-oriented interface to OpenGL. In gloo, a state is represented by a set of programs, GPU variables and buffers, and GLSL code. This set of objects fully characterizes a static scene.


## Why the need for an intermediate representation?

Changes of gloo state can be represented by a set of *commands*. These commands refer to the creation, modification, and deletion of gloo objects.

Using an intermediate representation has several advantages:

* In Vispy, we can decouple the Pythonic interface to gloo, and its Python implementation. This will simplify the implementation of gloo.

* We can also compile this intermediate representation to other languages such as JavaScript or C++. This will considerably simplify the WebGL backends.

* ...


## Why not just OpenGL?

Raw OpenGL API calls are a bit too low-level. Besides, they require that an OpenGL context is available in order for certain commands to work (notably the `glGet*` commands). This present specification has not this requirement, making it easier to implement.

Also, we only specify the OpenGL features we really need in Vispy.

Finally, we can bypass the minor API discrepancies between OpenGL ES 2.0 and WebGL.


## Specification

Context = the current canvas.

* `<ID>` is always an integer unique within the current context.
* `<DATA>` is a data object with:
    * a shape
    * a data type
    * actual C-contiguous data
  Details to be worked out...


### Program

* `CREATE PROGRAM <PID>`
* `DELETE <PID>`
* `SHADERS <PID> <VERTEX_CODE:string> <FRAGMENT_CODE:string>`
* `DRAW <PRIMITIVE_TYPE> [<BID>]` (`<BID>` for the index buffer)

#### PRIMITIVE_TYPE

`<PRIMITIVE_TYPE>` is a string among:

* `TRIANGLES`
* `POINTS`
* etc.


### Uniforms and attributes

* `CREATE UNIFORM <UID> <PID> <NAME:string>`
* `CREATE ATTRIBUTE <AID> <PID> <NAME:string>`
* `DATA <UID> <DATA>` (for uniforms)
* `DATA <AID> <BID>` (for attributes)


### Buffer

* `CREATE VBUFFER <BID>`
* `CREATE IBUFFER <BID>`
* `DELETE <BID>`
* `RESIZE <BID> <SIZE:int>`
* `DATA <BID> <DATA> [<OFFSET:int>]`


### Texture

* `CREATE TEXTURE1D|TEXTURE2D|TEXTURE3D <TID>`
* `DELETE <TID>`
* `RESIZE <TID> <SIZE:int>`
* `DATA <BID> <DATA> [<OFFSET:int>]`


### FrameBuffer

TODO

* `CREATE <ID>`
* `DELETE <ID>`


### RenderBuffer

TODO

* `CREATE <ID>`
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



