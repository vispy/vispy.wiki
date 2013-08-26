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


