I see an application as a collection of:
  * Canvas class
  * Timer class 
  * functions to start/stop event loop, process events, call_later, ...
  * The above function can be collected in an App class.

If you create a Canvas, you also need the event loop to keep it running. Also, users are unlikely to use the event loop without a Canvas. Therefore it makes sense to put them thogether. The Timer class might also belong here, but perhaps also in event.py.

Example use case:

    from pyvis import app
    class MyCanvas(app.Canvas):
       def on_paint(self):
           ...
     canvas = MyCanvas()
     app.run()


``pyvis.app`` is a module/package that would look something like this:

    class App:
        @property
        def backend_module(self):
            return self._backend_module  # Is None initially
        
        def use(backend_name=None):
            """ Select a backend. Select automatically if backend_name is None.
            It is an error to specify a backend if one is already selected.
            """
            ...
            self._backend_module = ...
            self._backend_app = self._backend_module.AppBackend(self)
       
        def run(self):
            self._backend_app._pyvis_run()
        
        etc.
     
     class Canvas:
         def __init__(self, *args, **kwargs):
             ...
             app = kwargs.pop('app', defaultapp)
             app.use()  # Ensure that a backend is selected
             self._backend_canvas = app.backend_module.CanvasBancked(*args, **kwargs)
    
    class Timer:
         ... rather similar to Canvas I suppose
     
    def use(backend_name):
        return defaultapp.use(backend_name)
    
     def run():
        return defaultapp.run()
    
    defaultapp = App()

