Usage examples
==============

We put here several examples that pyvis should support. We should keep these examples in mind while designing the API.


Panning with momentum
---------------------

The API should make it easy to implement the following scenario. When panning, the camera is translated and should continue its course with a deceleration when the mouse or finger is released. This is similar to how scrolling works on touchscreen devices (smartphones, tablets).

This requires the event system to support several frame updates after the end of a user action.


Dynamic sampling
----------------

When displaying a very long, high-resolution time-dependent signal, it should be possible to implement a dynamic undersampling method where only a subset of the samples are displayed if the view is zoomed out. When zooming in, the data is dynamically updated with more samples in the viewport. This particular scenario does not need to be implemented directly in pyvis, but the architecture should make it easy to do (e.g. offer some custom hook in some Plot object which allows to update the data as soon as the view is changed).

This scenario can be used to deal with low-memory graphics cards. Also, it would make possible the following application: visualizing large HDF5 datasets which don't fit in memory and need to be adaptively and dynamically fetched from the hard-drive while navigating.


Custom shaders
--------------

It would be great if any built-in visualization could be customized by adding some shader code at some location. For example, consider an hypothetical ImageVisual which displays an image as a textured rectangle. It could be customized by adding some code that computes a fractal in the fragment shader.



