API Transforms
==============

The package vispy.transform handles all the transformation logic used to go from one coordinate system to another, on both CPU and GPU. Both linear and non-linear transformations should be supported.

## Coordinate systems

A coordinate system represents a particular numerical representation of the data. A given coordinate system is specified by some parameter(s). For instance, a cartesian system is specified by an origin and a non-singular matrix containing the vectors of its base.

    class CoordinateSystem(object):
        pass
    class CartesianSystem(CoordinateSystem):
        def __init__(self, origin, base):
            # origin is a d-long vector, base is a d*d matrix
    class PolarSystem(CoordinateSystem):
        pass

## Transformations

A Transformer defines how data are changed when they're represented in a new coordinate system.

    class Transformer(object):
        direct_glsl
        direct_python
        inverse_glsl
        inverse_python
    
        def __init__(self, system1, system2):
            pass
            
        def __call__(self, data):
            pass
            
    class CartesianTransformer(Transformer):
        pass
    class CartesianPolarTransformer(Transformer):
        pass

    import vispy.transform as vt
    transformer = vt.transform(system1, system2)
    data_new = transformer(data)

A Transformer object contains direct and inverse Python functions to transform a NumPy n*d array from the old to the new coordinate system. The same functions can be obtained in GLSL too so that transformations can be done either on the CPU or GPU.

## Defining a transformation

We can specify a transformation with two equations: the direct and indirect formulas, which should be provided in Python and GLSL. For example, the transformation from the canonical base to a cartesian system:

    origin + np.dot(pos, base)  # Python
    origin + base * pos  # GLSL

All transformation should occur in double-precision floating points.

The transformer contains the transformation from system 1 to base, and from base to system 2, unless the direct transformation from system 1 to system 2 is already implemented.

We could have a dictionary where keys are tuples (system1_class, system2_class), and values are Transformer classes.

## Plotting-related systems

We define the following cartesian systems:

    data: original data, arbitrary coordinates
    gpu: should be close to the origin
    viewport: -1 to 1, includes zoom/pan
    window: 0 to width/height pixels

LC: This is how I organize coordinate systems:

* **data**: original data, arbitrary coordinates (possibly non-cartesian).
* **viewport**: position of data within a scale/zoomable viewport. Usually this has cartesian coordinates which are offset relative to the document coordinate system, but shares the same scaling. In the case that a single viewport fills the entire canvas (such as in most of the examples we have written), the offset will be (0,0) and the viewport coordinates are exactly the same as document coordinates.
* **document**: cartesian coordinate system. Scaled such that values are expressed in physical units (px, cm, etc.). In most cases, the "document" is the Canvas we are drawing into, the origin is at one of the corners of the canvas, and units are in pixels. This is the coordinate system in which line widths, marker sizes, and tick lengths are specified. It is also the coordinate system in which we specify the position and size of viewports (imagine a figure with multiple plots). For export to SVG / PDF, etc., this is the final coordinate system; once data coordinates are mapped to this system, they may be written out to disk.
* **normalized device coordinates**: (cartesian; -1 to 1). When drawing with openGL, this is the final coordinate system (the values which are ultimately returned by the vertex shader). Usually, the corners of this box (at -1 or 1) will map exactly to the corners of the document. However, extra scaling / translation may take place if the entire document is placed inside a zoomable viewport (for example, imagine writing an application like inkscape/illustrator in which the user may zoom and pan over the document.)
* **device coordinates**: actual pixel locations on the window. We never deal directly with this coordinate system; OpenGL handles the transformation from normalized device coordinates based on calls to glViewport(). In most (but not all!) cases, the device coordinate system will be the same as the document coordinate system (it is somewhat irritating that we need to convert to normalized device coordinates first).

Even though we conceptualize all coordinates as being expressed in one of these coordinate systems, all of the work is in transforming _between_ the systems. Between each system is one or more transformations, and to map a coordinate from one system to another requires mapping through each transformation in the chain, one at a time (although it is often possible to merge together adjacent transformations for efficiency). 

