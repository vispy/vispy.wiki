Just some notes for alternatives for some parts of the event system. Consider these ideas for further discussion.

### A class for each kind of event

Event objects are instantiated when "something" occurs and have a short lifetime. There is a subclass for each kind of event. Among other things, this ensures that an event is always complete.

    >> ev1 = MouseDownEvent(x, y, button)
    >> ev2 = KeyDownEvent(key)
    >> ev3 = MouseUpEvent(key)
    Traceback (most recent call last):
    File "<console>", line 1, in <module>
    ValueError: invalid event arguments


### How to connect to events (and emit them)

We also have EventEmitter objects. There is one EventEmitter class. Each visual has several EventEmitter attributes, for instance "mouse_down_event" and "key_down_event". Each of these EventEmitter objects has an Event class associated with it. These objects take the role of connecting/unconnecting handlers and also for emitting the events. They are thus similar to the EventReceiver class in the API_Events doc, but in this case there is one such object for each kind of event.

    vis = Visual()
    
    # connect a handler to an event
    def visual_clicked(event):
        event.owner.color = 'r'  
    vis.mouse_down_event.connect(visualClicked)
    
    # ... or via a decorator    
    @vis.mouse_up_event.connect
    def visual_unclicked(event):
        event.owner.color = 'b'  
    
    # or by implementing a handler (or monkey-patching the object)    
    class MyVisual(Visual):
        def mouse_down_handler(self, event):
            pass
    
    # somwehere in the scenegraph ...
    
    vis.mouse_down_event.emit(x, y, button)
    # or ...
    vis.mouse_down_event.emit(MouseDownEvent(x, y, button))

The EventEmitter objects are not really events themselves, so they probably should be named differently.

The EventEmitter objects should also be dynamically accessable. For now, the following will do (but a more friendly approach would perhaps be better):

    getattr(visual, 'mouse_down_event').connect(mycallback)

    