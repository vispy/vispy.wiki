* This document contains a few notes about the upcomping visuals and scene graph layers. We outline the scope of these layers and problems that will need to be solved.

* See [usage examples](UsageExamples), which absolutely need to be taken into consideration while designing the visuals and scene graph layers.

* See also [these notes](https://github.com/vispy/experimental/blob/master/visuals/notes.md) that contain random thoughts about these layers.

## Overview

To keep an overview for discussing the visual (and associated) layers, here is a list of topics that we need to discuss:
  
  * scenegraph - how to create a hierarchy of visuals and how to deal with (sub) transformations?
  * arbitrary transformations - how to implement log, polar, user-defined? transformations?
  * shader composition - how can we reuse our GLSL and allow users to be flexible with GLSL as well?
  * collections - how to make lots of visuals of the same type be drawn with one call.
  * visuals layer structure - e.g. distinguish between low and high level visuals?
  * ...


## Keeping these layers generic

Very often, visualization libraries impose a particular way of thinking that is specific to a given application. For instance, 3D game engines implement abstractions like cameras, lights, maybe a scene graph with different rooms, etc. Scientific libraries implement things like axes, 2D coordinate systems (cartesian, polar), plots... Yet, some 3D visualizations may be quite different from a 3D video game (e.g. 3D modeling software, 3D scientific visualization...). Similarly, 2D visualizations might not be easily implemented on top of a scientific library. I think it is important that Vispy stays generic enough at the level of:

* GLOO
* visuals
* if possible, scene graph
   
This is a strong requirement: if we agree on this, it means that we should *not* have words such as lights, axes, etc. at these levels. Of course, high-level layers such as `plot` will implement these abstractions. But Vispy would have much more impact if it could be used by scientists, game developers, and artists at a level strictly higher than GLOO (visuals and even scene graph).

Here is a crazy idea, which we don't have to decide right now, but that illustrates how I think about the project. We could have vispy stop at the scene graph layer (i.e. it would contain what we have now, + visuals and scene graph). Then, we'd have a *separate* package called *vispy.plot* that would implement scientific plotting features on top of vispy. Maybe one day we'd have *vispy.modelling*, *vispy.game*, etc. We could create a special standalone installer for scientific visualization so that this would be transparent for the scientific user. But a game developer does not necessarily want to see scientific visualization stuff in his 3D game engine.


## Visuals

* Visuals are previously known as "low-level visuals". We should drop this expression. We'll see later if we really need an abstraction for "high-level visuals", and if so, find a name that does not have "visuals" in it!


### Definition and scope

* Visuals form an abstraction layer right above GLOO. Whereas GLOO wraps OpenGL in an object-oriented interface, visuals offer an interface that is closer to what the user expects to *see*. They tackle the "what" rather than the "how".

* Broadly speaking, a **visual** is simply a visual object appearing on the scene.

* We should decide about core principles for visuals that will guide us while working on the spec.

* Principle 1: a visual is rendered independently from the other visuals. It has no knowledge of the rest of the scene. The inter-visual relations are handled by the *scene graph*, which is another separate layer.

    * But how to share data between visuals in this case? A possibility: assume a visual expects a NumPy array for a property. Normally, during the visual initialization, a VBO is created and this array is uploaded there. To share data, instead of a NumPy array, we pass an existing VBO instead (defined in another visual). No new VBO is created, the existing VBO is used instead.

* There are **built-in visuals**, and **user-defined visuals**.

* The built-in visuals are:

    * DiscVisual (a filled or empty disc, with a border or not)
    * LineVisual (a line segment, with a width, possible single or double arrow, border style like dashed, dotted...)
    * LineStripVisual (like LineVisual, but with a succession of points)
    * TextVisual (antialias, choice of font, color...)
    * PolygonVisual (filled or empty, border or not, texture or solid color, custom shader...)
    * MeshVisual
    * PointSprite
    * GraphVisual (nodes = point sprites, edges = line visuals)
    * to complete...
    
  and with lower priority: 
  
    * BezierCurveVisual
    * NurbsSurfaceVisual
    * VolumeVisual (volume rendering)
    * to complete...

* There are two ways of rendering multiple visuals of the same type:
    
    * By creating multiple instances of Visual objects and rendering them one by one (slow).
    * By creating a **Collection** that allows for highly efficient batch rendering. For example, a DiscCollection renders a large number of discs quite efficiently: one VBO for all disc properties, one rendering call (glMulti or an ES-compatible alternative).

* Transformations can be specified either at the Visual level (scaling, rotation around the center of the visual) or at the scene graph level (e.g. in relation to the whole scene or to the other visuals).


### Technical notes

* Technically, a visual is an instance of a **visual class** that derives from `BaseVisual`.

* A visual has properties and the following methods at least:
    
    * `initialize()`
    * `paint()`
    
* The `BaseVisual` should be usable by itself in simplest cases. For instance, the default `paint()` method could bind all OpenGL objects, and call `ShaderProgram.draw()`. The BaseVisual could be used to plot e.g. a bunch of points or triangles using GL_POINTS or GL_TRIANGLES, with no antialiasing, rich properties, etc.

* The visual's properties include the *data* describing the visual (NumPy arrays of arbitrary data type, or lists of native Python objects like numbers, tuples, strings...), as well as *options* influencing how it is rendered. Example:

        disc = DiscVisual()
        disc.center = (0., 0.)
        disc.radius = 20.
        disc.color = (1., 0., 0.)
        disc.border = Border(2., style='dashed', color=(0., 0., 1.))

* The `initialize()` method creates the OpenGL objects (VBOs, textures, shaders...) required for rendering the visual. These objects are created using data and options specified by the visual's properties. In particular, the code of the shaders can be modified by these options using a generic templating system that is part of another independent layer.

* The `paint()` method calls OpenGL rendering calls to display the visual. It can use the objects created in `initialize()` as well as the properties.

* The properties should be "intelligent": changing them should trigger the adequate OpenGL commands to update the rendering calls and the underlying OpenGL objects. For example, calling `circle.color = (1., 0., 0.)` in `on_paint()` should change the color instantaneously, without forcing the user to call something like `updateGL()`. This method is called transparently by the visuals layer. One possibility is to use a pure Python traits implementation (see IPython) but that might be overkill.

* Properties that are NumPy arrays should be yet more intelligent. For example, imagine a LineStripVisual with a `points` properties (Npoints x 2 array). Doing `mylinestrip.points[:,1] += 1` should instantaneously update the VBO and the visual object in the scene. Such properties would need to be instances of a custom class (e.g. "ArrayTrait") that overrides `__setitem__`, etc.


## Shader composition

* Each visual comes with shader snippets rather than full-blown shaders. This makes it possible to compose multiple shader snippets into a single shader (essential for transformations).

* Shader snippets are composed through a directed acyclic graph.

* Each shader snippet is defined by:

    * input variables
    * output variables
    * a code body
    
* A shader snippet can be defined with the following syntax:

        // panning and zooming
        in vec2 i_pos;
        in vec2 i_pan;
        in vec2 i_zoom;
        out vec2 o_pos;
        void main(){
            o_pos = i_zoom * (i_pos + i_pan);
        }
    
* Shader snippet A can always be linked to B.

* If an output of A is named `o_myvar` or `v_myvar` and has type `mytype`, and if 
  an input of B is named `i_myvar` and has type `mytype` too, then these variables
  are **linked**.
  
* The root of the graph has no inputs, and many outputs: attributes, textures and
  uniforms for the vertex shader, and attributes, textures, uniforms and varying
  variables for the fragment shader.
  
* If A -> B, output variables of A that are not linked to input variables of B
  are **passed through** as output variables of B.
  
* The last node (in the sense of topological sorting order) of the vertex shader
  can have varying variables as output: they are passed to the root of the fragment
  shader.
  
* The last node of the vertex shader is connected to the first node of the fragment shader.


## Scene graph

### Definition and scope

* The scene graph manages the visuals, their positions, the transformations, the rendering order. It knows which object is at any pixel.


### Ideas and things to take into consideration

* See [usage examples](UsageExamples).
    
    * Custom aspect ratio
    * Arbitrary coordinate system transformation
    * Jitter at high zoom/pan level due to single precision floating point issues

* Transformations can happen on the CPU and/or on the GPU. The coordinate system should be synchronized between the CPU and the GPU.
    
* Layers like Photoshop (e.g. a 3D scene and a 2D overlay with text and icons) with independent coordinate systems.

* The scene graph should implement a method to find which visual is at any pixel (ray picking).


### Coordinate systems and transformations

* The scene graph maintains a list of coordinate systems.

* There are 2 built-in coordinate systems, and custom coordinate systems (custom = external to this layer, for example the plotting interface will define its own coordinate systems).

* Every coordinate system has the following properties:

      * a unique name
      * an integer D>1: the dimension of this system (typically 2 or 3).
      * optionally, a set of uniform variables

* A coordinate system is defined by a transformation from/to an existing system to this system.

* The *master coordinate system* (builtin system) is called the UnitCoordinateSystem: it represents the OpenGL world coordinates between -1 and 1. Vispy will transform any visual from any coordinate system into this master coordinate system.

* The WindowCoordinateSystem is the other builtin system: it corresponds to pixel units (depends on the width and height of the window). It is updated at every window resize. It has a few parameters, including `ratio` that influences the transformation from the master coordinate system. This is where to put things like "keep window ratio constant", etc. (think about an image viewer, how the image should be centered, cropped, stretched, resized when the window is resized).

* The set of all coordinate systems with their transformations form an acyclic directed graph.

* A coordinate system is said *admissible* if it belongs to the same (weak) connected component as the master coordinate system.

* There are predefined types of coordinate systems, notably a CartesianSystem, and predefined types of transformations, notably LinearTransforms.

* Every transform is defined by:

      * a parent class (i.e. it must derive directly or indirectly from BaseTransform)
      * a `from` property which is a CoordinateSystem with dimension Df
      * a `to` property which is a CoordinateSystem with dimension Dt
      * a `from_python`, Python function that transforms a NxDf array into a NxD array
      * a `to_python`, Python function that transforms a NxD array into a NxDt array
      * a `from_glsl`, shader snippet that transforms a vecDf point into a vecD point. It can have additional input variables that correspond to the origin coordinate system's uniform variables.
      * a `to_glsl`, shader snippet that transforms a vecD point into a vecDt point
        
## Scene graph, visuals, and transformations

* The scene graph also maintains a list of visuals.

* When adding a visual to the scene graph, one needs to provide:

      * an instance of a Visual class (derives from BaseVisual)
      * a unique name
      * an existing coordinate system (specified by its name)
      
* When all visuals have been added, the scene graph asks the ShaderComposer to 
  take the shader snippets of the visuals, the shader snippets of the transformations,
  and compile them into full shaders, for each visual. The goal is for any vertex shader, to end up with `gl_Position = something in the master UnitCoordinateSystem`.

* From Python, we want to know, at any time, where any visual is, and conversely, which visual(s) is/are at every given pixel or at any given point in any coordinate system. The scene graph can give this information thanks to the chain of transformations.
  

### Interactivity in the scene graph

* Some coordinate systems need to be dynamic.

* For example, the plotting library will implement a ViewCoordinateSystem that depends on user pan/zoom.

* The way it works is that any coordinate system can have properties (here, `pan` and `zoom` which contain 2 values each).

* Changing these values updates the coordinate system and the associated uniform variables.

* There's a SceneInterface instance that responds to user actions. It has access to the scene graph: it can access to the coordinate systems and change the public properties `pan` and `zoom`. This is how interactive navigation with the mouse and keyboard can be implemented.


### Non-OpenGL representations

The APIs described above are specific to OpenGL, since OpenGL is the main target of Vispy. However, it may be possible, in the future, to "export" a visualization into a different backend (e.g. SVG, PDF, etc.). To see that, consider the scene graph. It contains a hierarchy of visuals, each having an abstract (i.e. not specific to OpenGL) graphical meaning (Disc, Line...), high-level attributes (color, border...) and numerical data. Coordinate systems also have an abstract meaning (CartesianSystem, PolarSystems) with properties, and so do Transforms (LinearTransforms, etc.). Thus, the scene graph contains all the information required to define a visualization in its entirety.

We could imagine an external backend take this scene graph and compiles an other representation.


## Additional things to think about

* Templating system based on jinja2: each shader snippet code can have thinks like `{{visual.myproperty}}` or `{{scenegraph.myproperty}}`. Those variables will be automatically set after the full shader code has been compiled from the snippets.

* Python interface to add shader snippets at any level (e.g., there's a PolygonVisual, and I want to add GLSL code at the end of the fragment shader to display a fractal with gl_FragColor).

* See [usage examples](wiki/UsageExamples).




