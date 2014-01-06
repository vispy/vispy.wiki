A **static web backend** is a module that takes a Python script defining a (possibly interactive) visualization with Vispy, and generates a HTML/Javascript/WebGL document that implements the same visualization. All binary data is included in the document (for instance as base64-encoded strings).

NR: An interesting paper on how to load external data using PNG (image) format and optionally store it locally:
http://cg.alexandra.dk/wp-content/uploads/2012/11/optimizing_data_transfer.pdf.

I think that there would be a huge demand for something like this. Python is one of the best languages for data analysis, whereas HTML/Javascript is currently the best platform for sharing interactive documents. Python is definitely not the language you'd choose for sharing stuff. Javascript is definitely not the language you'd choose for analyzing data. Having a system that combines the best of both worlds would be great.

Combined with the IPython notebook, such a system would be extremely powerful and would have a dramatic impact. See the incredible buzz that Jake Vanderplas did with his "quick mpld3 hack" which is becoming less and less a hack (many contributors and pull requests in a few days).

A big advantage of Vispy is that, being based on OpenGL, it can scale to very large datasets (up to a million points in the browser), whereas SVG or canvas-based systems are limited to hundreds to thousands of points.

So, how can we do that?

Python and Javascript being two different languages, we need to define a **common dialect** that can be understood by both. This dialect can be defined at any level.

The conversion is simpler with a high-level dialect, but there is more work to do on the Javascript side (basically reimplementing entire Vispy in Javascript!). This is not an acceptable solution.

Also, *I would strongly suggest we do not restrict ourselves to scientific plotting* (like bokeh). Although this is what *we* are mostly interested in, Vispy can do so much more. Our architecture can be used for so many kinds of applications beyond scientific plotting (3D, maps, animations, demos, games, computer art...). Again, I have d3js in mind: it is much more than just a plotting library. Therefore, our dialect should be more general.

I propose a dialect based on **GLOO**. This layer is quite interesting, because it is lightweight, simple and flexible.

* On the one hand, we have a bunch of GLOO *objects*, coming with different kinds of variables and data (essentially numerical data: tuples, NumPy arrays).
* On the other hand, we have a few *functions*: `initGL()` (initialization of the objects), `paintGL()` (what we draw on screen based on these objects) and various event functions (mouse, keyboard interactions). The event functions are triggered by user actions, and basically modify the variables associated to the GLOO objects.

Not all visualizations may be of this form. The paint and event functions can be arbitrarily complex as they're written in Python (they may use NumPy, SciPy or any Python library). We cannot possibly convert *any* Python function in Javascript (NumPy contains parts of C and FORTRAN code...). Therefore, we'll probably need to *restrict* the kinds of visualizations we support. This has an important implication on Vispy's architecture, as we'll see below.

Now, what we probably need is a **domain-specific language** that describes these two things: the GLOO objects, and the few paint and interactive functions. These functions need to be simple enough to support the conversion to Javascript.

The main conclusion is that **we probably need to think about this architecture *before* writing the Vispy high-level layers on top of GLOO**. I fear that it will be extremely difficult to write such a backend if we create Vispy with Python in mind only. We want a layer in pure Python that is above GLOO, and that lets us build the rest of Vispy (visuals, transforms, plotting, etc.) on top of it. This layer will probably be quite lightweight.

The role of this layer is to serve as a *relay point* between GLOO and all the high-level layers. It will register all GLOO objects, all interactions and updates made on these objects during the event functions, and it will generate the `paintGL` and event functions. Basically, we'll want to have a **serializable object** that contains the whole interactive visualization (what to display, how to display it, and how to make it interact with the user).

There may be corner cases where it won't be possible to use this layer to implement very complex interactions, in which case the Javascript code generation module won't be available. The user should be free to bypass it.

But the idea is that most things can be done with this system.

A quick example about how this system may look like (we need to find a better name than "context" for this layer).

    # This serializable object contains everything we need to 
    # generate Javascript code on top of vispy.js (vispy.js 
    # basically reimplements GLOO in Javascript)
    ctx = vispy.context.Context()
    # Any GLOO object as a unique id
    ctx.add("myVBO1", vispy.gloo.VBO(...))
    ctx.add("myShader1", vispy.gloo.Shader(...))
    ctx.add(...)  # add all GLOO objects
    
    @ctx.event()
    def mouse_move(self, e):
        # The context needs to understand precisely what to update
        # in the GLOO objects, and how these updates relate
        # to the user actions.
        ctx.update("myShader1", "u_myuniform1", "e.position[0]*2")
        
    @ctx.paint()
    def paint(self):
        ctx.bind("myVBO1")
        ctx.draw(...)
        
Basically, the idea is that this context should be aware of all GLOO objects, and what we do with them during painting and during events. Having to specify all these steps manually seems cumbersome. Maybe there's a way to automate that with AST parsing, but we need to specify a small set of functions that we'll support and that we'll be able to use when we write Vispy. A challenging task is to detect the operations performed on the `event` objects passed in the event functions (think about how zoom uniforms are updated with the mouse in a 2D plot, for example).

Also, maybe there's already a way to automatically make a list at runtime of all GLOO objects defined in the script. In this case we would not have to add the objects by hand in the context. The more we can automate this, the better.

Finally, generating Javascript code from this context should be straightforward. We could either convert in JSON, write a JS parser, or directly generate Javascript code from Python based on WebGL vispy.gloo.js.
