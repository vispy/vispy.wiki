* This document contains a few notes about the upcomping visuals and scene graph layers. We outline the scope of these layers and problems that will need to be solved.

* See [usage examples](UsageExamples), which absolutely need to be taken into consideration while designing the visuals and scene graph layers.

* See also [these notes](https://github.com/vispy/experimental/blob/master/visuals/notes.md) that contain random thoughts about these layers.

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


## Scene graph

### Definition and scope

* The scene graph manages the visuals, their positions, the transformations, the rendering order. It knows which object is at any pixel.

* Think about how the scene graph relates to the [transform API](API_Transforms). The transform API could just implement pure functions that are conveniently called from the scene graph.


### Technical notes

* TODO

### Ideas and things to take into consideration

* See [usage examples](UsageExamples).
    
    * Custom aspect ratio
    * Arbitrary coordinate system transformation
    * Jitter at high zoom/pan level due to single precision floating point issues

* Transformations can happen on the CPU and/or on the GPU. The coordinate system should be synchronized between the CPU and the GPU.
    
* Layers like Photoshop (e.g. a 3D scene and a 2D overlay with text and icons) with independent coordinate systems.

* The scene graph should implement a method to find which visual is at any pixel (ray picking).


