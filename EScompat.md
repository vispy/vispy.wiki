# Normal OpenGL vs OpenGL ES 2.0

OpenGL ES 2.0 is designed to be mostly compatible with normal OpenGL.
At this page we list the incompatibilities. We should try to "fix"
these incompatibilities so that the user can use vispy.oogl as if it was
real ES 2.0.  

There are cases where the incompatibility cannot really be fixed or hidden.
These cases should be clearly documented.


## GLSL related

### Version pragma in GLSL
In ES one can use the `#version` pragma using `#version 100`, since the GLSL spec is called "OpenGL ES shading language v1.00". However, this version corresponds best with version 1.20 of normal GLSL. So when we run on normal GL we want to use `#version 120`. We can replace these pragmas.

### Stricter types
The gold book (p. 79) says that the GLSL ES is more strict on types, and one cannot even do `1 + 1.0`.
We cannot do much about this one.

### For-loops restrictions
There are some restrictions on for-loops in GLSL ES, because implementations must be able to unroll them. Most restrictions are ok (e.g. the counter can only be updated in the loop spec). See p. 154,

However, the number of iterations must be known at compile time. So the `N` in `for (i=0; i<N; i++)` should be a constant or literal; it cannot be a uniform or a computed value. It is not clear to me whether it is an error to use a uniform value, or that it simply might not be supported (I'm guessing the latter).

### Indexing uniform arrays
In the fragment shader uniform arrays cannot be indexed with a computed index. Well, it may be possible, but it is not guaranteed to be possible. (p. 212)

### Precision qualifiers 
(p. 97 and 212)

ES 2.0 provides precision qualifiers so the implementation can reduce power and memory. Some OpenGL implementations support this too (as a compatibility feature), but we cannot rely on that.

The default precision of a vertex shader is `highp` so no problem here. For the fragment shader, however, there is no default precision for floats, so it should be specified explicitly. With e.g. `precision highp float`. Note that we need to check whether `highp` is supported for fragments and use `mediump` if they are not (`mediump` is guaranteed to be supported).

We can prepend the fragment shader code with the precision qualifier. But we should tell our users not to use precision qualifiers if the code should run on normal OpenGL. Or perhaps we can find and remove the qualifiers?

### Specifying extensions
In ES you need to specify if an extension is used. Is this the case for normal GL as well? We can probably prepend these automatically (e.g. `#extension GL_OES_texture_3D : enable`).  

### The invariant keyword?
(p.99) of the gold book.

### Memory available of uniforms and attributes
Memory and the packing mechanisms. I suppose that this is similar in GL, but we should check. (p. 94).

### Anything else?
The gold book mentions all the builtin functions. We should check how that matches up with version 1.20 of normal GLSL. 



## GL related

### Non power of two textures
With ES, a texture can only be non-power of two if the clamping is `GL_TEXTURE_CLAMP_TO_EDGE`, and mipmapping cannot be used (p. 277). That is, unless the GL_OES_texture_npot extension is available (p. 214), which will probably be the case for WEBGL anyway.

### GL_DITHER is enabled by default in ES
That is said on p. 17. Although p. 238 says its not. Needs testing I guess.

### Only one vertex shader and one vertex shader are allowed per program 
(p. 63 in the gold book, also in the online docs of glAttachShader.)

### All attributes are floats
So no integers or other special types.

### Limitations of types for a texture
In particular, GL_FLOAT is available as an extension. ES has GL_HALF_FLOAT, but PyOpenGL does not know what to do with that. 

### Need to enable point sprites on normal GL
`GL_POINT_SPRITE` and `GL_VERTEX_PROGRAM_POINT_SIZE`. We can probably detect the use of point sprites by analyzing the shading code and then enabled these if necessary.
 
