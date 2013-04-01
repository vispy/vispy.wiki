 To more or less structure our discussions

Current phase: brainstorm


## Priority

These layers should be handled in priority (by decreasing order):

  * OpenGL wrapper
  * backend system
  * shaders
  * low-level visuals

Also: building a unit testing framework for the low-level layers.


## List of topics to discuss

Here's a lot of topics to discuss (more or less in order). Please add topics to this list (please put your initials in front).

After we have reached some form of agreement on a certain topic, the summary (decision+motivation) should be written down in the wiki for reference.

  * LC: Library architecture. The library consists of several sub-components in hierarchical layers:
      * Low-level object-oriented GL wrapper. Provides classes for textures, VBO, shaders, uniforms, etc. (Possibly provided by PyGLy?)
      * Mathematics library -- vector/matrix math, mesh geometry, etc. (possibly provided by Pyrr)
      * Visuals library -- primitive visual components (plot lines, scatter plots, 3D meshes, volumes, etc) built on #1 and #2). Each visual defines methods of rendering to OpenGL, SVG, WebGL, etc.
      * Scenegraph
      * Functional interface

  * AK: package layout
  * AK: hierarchy of the visual class
  * AK: cameras and viewports (view_box)
  * AK: shaders (and making them flexible) see: [https://groups.google.com/d/msg/pyvis3d/brtjFa2fWIA/S0WNO_wd2QEJ Shader system design]
  * AK: texture class(es)
  * AK: backends 
  * AK: full screen aa vs per object aa.
    * Both options available.
    * 2D plotting should use nice per-object AGG by default
    * For better performance / smaller memory footprint, AGG can be disabled
    * For scenes with transparency or where depth is important, FSAA could be the default, at least until something better is available (depth peeling, pre-sorting..)
  * AK: render engine (transparency and all that)
  * AK: the library name
    * pyvis  (but note that 'pyviz' is already in use)
  * LC: coordinate systems (re: [https://groups.google.com/d/msg/pyvis3d/ji-EmUpyuDY/pMHumhNiAyIJ this discussion])
  * LC: Style conventions
    * Follow PEP 8 recommendations
    * Documentation in Sphinx
    * Prefer properties/attributes over get/set style methods