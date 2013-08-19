 To more or less structure our discussions

Current phase: oogl layer is converging, work on visuals layer is starting


## Priority

These layers should be handled in priority (by decreasing order):

  * review oogl layer implementation + testing
  * low-level visuals
  * shader chaining
  * high-level visuals

Also: building a unit testing framework for the low-level layers.

## Topics to discuss and work at during EuroScipy

(more or less in order of importance)

  * [AK] Scope:
      * Should vispy be pure Python?
      * Integration with our respective toolkits
      * -> Or focus on the visuals layer and beyond?
  * OOGL layer:
    * [CR] How to write unit tests for the OOGL layer?
    * [AK] Review / cleanup
    * [AK] Work on remaining tasks
    * [AK] Collection class
    * [AK] Fix incompatibilities of OpenGL vs ES 2.0
  * [NR] Code review and good practice
  * [NR] Start organizing examples/data/etc
  * [AK] Website, docs, examples, domain names: where to put and host
  * [NR] Many questions around corner cases for shader/VBO
  * [AK] Visuals layer
  * [NR] High-level API "a la matplotlib" (compatible ?)
  * [AK] Git repo cleanup
  * [AK] Where does the scenegraph go?
  * [AK] Shader chaining/templating
  * [AK] vispy and skimage (skimage people also have a sprint):
      * Data types for pointset, aarray, mesh? 
      * What would be needed to make Vispy a visalization tool for skimage?
  * [CR] What would be needed to make Vispy a visalization tool for matplotlib? 
  * [AK] How can we make use of ANGLE (on Windows)?
  * [AK] How can we move towards a browser backend?


## List of topics to discuss over time

Here's a lot of topics to discuss (more or less in order). Please add topics to this list (please put your initials in front).

After we have reached some form of agreement on a certain topic, the summary (decision+motivation) should be written down in the wiki for reference.

  * LC: Library architecture. The library consists of several sub-components in hierarchical layers:
      * Low-level object-oriented GL wrapper. Provides classes for textures, VBO, shaders, uniforms, etc. 
      * Mathematics library -- vector/matrix math, mesh geometry, etc. (possibly provided by Pyrr)
      * Visuals library -- primitive visual components (plot lines, scatter plots, 3D meshes, volumes, etc) built on #1 and #2). Each visual defines methods of rendering to OpenGL, SVG, WebGL, etc.
      * Scenegraph
      * Functional interface

  * AK: hierarchy of the visual class
  * AK: cameras and viewports (view_box)
  * AK: shaders (and making them flexible) see: [https://groups.google.com/d/msg/pyvis3d/brtjFa2fWIA/S0WNO_wd2QEJ Shader system design]
  * AK: full screen aa vs per object aa.
    * Both options available.
    * 2D plotting should use nice per-object AGG by default
    * For better performance / smaller memory footprint, AGG can be disabled
    * For scenes with transparency or where depth is important, FSAA could be the default, at least until something better is available (depth peeling, pre-sorting..)
  * AK: render engine (transparency and all that)
  * LC: coordinate systems (re: [https://groups.google.com/d/msg/pyvis3d/ji-EmUpyuDY/pMHumhNiAyIJ this discussion])
  * LC: Style conventions
    * Follow PEP 8 recommendations
    * Documentation in Sphinx
    * Prefer properties/attributes over get/set style methods

## Who works on what

  * [AK] scenegraph, cameras, oogl++
  * [LC] visuals, scenegraph, stylesheets
  * [NR]
  * [CR] unit tests, code quality, examples, web backend

