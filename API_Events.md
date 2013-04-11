Event system API
================

This document describes the full specification of the event system API which is a generic callback registration system. It is most commonly used to process user and window-system events. 


Overview
--------

The event system allows some basic callback management with features inspired by Qt's signal/slot mechanism and pyglet's event system:
  - When events occur such as user interaction, windowing system changes, or anything else that may be of global interest, an instance of the Event class is generated with information about the event.
  - There is a subclass for each kind of event (e.g. mouse, key, resize). Among other things, this ensures that an event is always complete.
  - Each visual has several EventEmitter attributes, for instance "mouse_down" and "key_down". Each of these EventEmitter objects has an Event class associated with it. These objects take the role of connecting/unconnecting handlers and also for emitting the events. 
  - The mouse_down, mouse_up and mouse_motion emitters all emit MouseEvent instances.
  - The application is notified that the event has taken place by calling an event emitter on any appropriate objects. For example, a visual object that is clicked on might be informed by calling `visual.events.mouse_down(x, y, button)`. This causes a MouseEvent instance to be created. 
  - Callbacks may be registered with the EventEmitter object to be invoked whenever events of that specific type are generated. For example: 

        def mouse_event(ev):
            print ev.pos
        visual.mouse_down_event.connect(mouse_event)

  - Similarly to pyglet, callbacks may also be registered with a decorator:
    
        @visual.mouse_down_event.connect
        def mouse_event(ev):
            print ev.pos

  - Objects that contain EventEmitters are encouraged to register their own event handler methods. This provides a third mechanism for customizing event handling behavior--by reimplementing class methods. 

        class Visual:
             def __init__(self):
                 # construct the emitter and simultaneously connect it to 
                 # a default handler method
                 self.mouse_down = EventEmitter(self.mouse_down_handler)

             def on_mouse_down(self, ev):
                 print ev.pos             

  - To allow the possibility of manually assigning a new event handler method without creating a subclass, EventEmitters can also be given 'symbolic' connections--rather than connect directly to a callable object, we specify a tuple (object, method_name) which will be retrieved every time the emitter is invoked. For Example:

        class Visual:
             def __init__(self):
                 # construct the emitter and simultaneously connect it _symbolically_ 
                 # to a default handler method
                 self.mouse_down = EventEmitter((self, 'on_mouse_down'))

             def on_mouse_down(self, ev):
                 print ev.pos
        
        vis = Visual()
        def new_handler(v, event):
            print "new:", event.pos
        vis.mouse_down_handler = new_handler
    
    [AK] Would it not be much simpler to let the emitter call ``getattr(visual, 'on_' + emitter_name.lower())``?

  - Callbacks may be disconnected individually or in batches:          
        
        visual.events.mouse_down.disconnect(mouse_event)  # remove a single callback
        visual.events.mouse_down.disconnect()  # remove all callbacks for this event type
        visual.events.disconnect()  # remove all callbacks on this visual

  - Registered callbacks may modify the event and mark it as being handled.
  - Callbacks may be temporarily blocked/unblocked:

        # move a visual but make sure nobody receives notification that this has happened
        with visual.events.moved.blocker():
            visual.set_pos(x, y)
        # later, we can send a different move event manually:
        visual.events.moved(...)

    This is useful in a couple of situations: 1) An event would normally be emitted multiple times but only needs to be handled the last time. 2) A loop of connected events needs to be temporarily broken to prevent infinite looping.

Thus far, the system described is sufficient to handle basic window-system events, user input, and other custom events (for example, visuals may wish to be notified when global settings like stylesheets are changed, or if the position of a parent visual has changed).

## Some choices we have to make

### Group event emitters or not?

`visual.events.mouse_down` vs `visual.mouse_down_event`. 

Pros for grouping events:
- Particularly useful for objects that have a large number (10-20) of event emitters.
- Makes code more readable because emitter objects can be easily distinguished from other methods. (alternatively, a usage like `visual.mouse_down.emit()` or `visual.mouse_down_event()` provides the same benefit)
- All emitters for an object can be handled together (blocking all emitters, removing all callbacks, etc). This is particularly helpful for cleaning up references when you want objects to be garbage-collected.

Cons:
- May add unneeded complexity
- Adds an extra level of attribute lookup, which may slow down event processing.

### Who sets the action attribute on Event instances?

MouseEvent objects have an ``action`` attribute that is 'press', 'release', 'motion', etc. Who is going to set that? I suppose the emitter can do that.

    visual.events.mouse_press(MouseEvent(x, y, button))
    # or
    visual.events.mouse_press(MouseEvent('press', x, y, button))


Event generation
----------------

Some events only make sense at the widget level (such as resize events). For mouse events, however, the event should be emitted at the object that the cursor is over. 

To detect what object is under the mouse, we need a picking mechanism. OpenGL has a built in picking system, but it has some limitations (I can't remember what exactly). You can also have a pre-render pass, in which all objects draw themselves in a specific color. During mouse interaction, you can then query the pixel color and look up the corresponding object. Other approaches may be possible (especially in 2D).

When you know the object that the mouse is over, you can emit the event from that object. The event will then propagate (see below) and have the effects that it should have.

There are some details to take into account. Firstly, an object should detect a mouse release for every time that it received a mouse press, even if the mouse is not over the object anymore. You could even say that an object receives a mouse release *only* if it received a mouse press first (not sure about this though).

Secondly, it is important to distinguish dragging from clicking. Therefore, a click consists of a mouse down followed by a mouse up event, with little motion in between. Pyvis could define a MouseClick event for convenience. Similarly, mouse dragging can be defined as a mouse press followed by a predefined minimum motion. 

In other words: the MousePressEvent is rather primitive, and in most use cases you should use the MouseClick or MouseDrag event; a mouse action is either a drag or a click (or something else), but not both. Although both start with a mouse press.


Generation of high level events
-------------------------------
(From discussion between LC and AK on G-chat)

Custom EventEmitters may be created to generate new events based on raw events. They listen to the raw events and may generate (and emit) a new event if a certain situation occurs. For instance the ClickEventEmitter may listen to mouse down and mouse up, and generate mouse click.

These high level emitters can be added per visual. To do so call:

    visual.events.mouse_click = ClickEventEmitter(visual)

This approach makes for a very simple yet flexible approach to adding custom events.


Event propagation
-----------------
Following the Qt way of thinking, we can distinguish two kind of events: 1) real events, that need to be handled; 2) signals, which is just a way of notifying different listeners that are interested in something that occurred. Qt uses two separate mechanisms for this, we want to have just one, but the above patterns are still relevant, and making them work in one system requires careful design.

The current idea is that an event is passed to all registered handlers. After that, the event is propagated to the parent object, etc. In other words, all handlers are always called. This behavior corresponds with the signal-mechanism. Further, a handler can say that it has "handled" the event (i.e. taken appropriate action on it) by calling event.accept(). Other handlers that want to take action on the event (which is different from being just interested in it as a signal) should check whether the event is already handled before taking action.

The event object allows storing useful information, such as who handled the event. Such information may be convenient to allow creating advanced event mechanisms. Although it might also make things overly complex :)


Example use cases
-----------------

- Basic Canvas event handling. We have 1) a Canvas backend which generates window-systm and input events, such as resize notifications, 2) a Canvas instance that receives these notifications, and 3) other objects that which to receive and respond to these notifications as well.

        class Canvas(object):
            def __init__(self):
                self.resize_event = EventEmitter()

                # use symbolic connections so the handler methods can be 
                # easily re-assigned:
                self.resize_event.connect((self, 'on_resize')) 
                self.paint_event.connect((self, 'on_paint')) 

            def on_resize(self, event):
                """This method is called when the Canvas is resized. The *event*
                argument will have a 'size' attribute indicating the new size."""

            def on_paint(self, event):
                """This method is called when all or part of the Canvas needs to be 
                repainted. The *event* argument will have a 'region' attribute 
                indicating the sub-region of the canvas needing a repaint."""

        class ScenegraphCanvas(object):
            """Class encapsulating a Canvas which automatically renders the contents of
            a scenegraph."""
            def __init__(self):
                Canvas.__init__(self)
                self.scenegraph = Scenegraph()

                # directly connect the resize event to the corresponding event on the 
                # scenegraph
                self.resize_event.connect(self.scenegraph.resize_event)

            def on_paint(self):
                glClear(GL_COLOR_BUFFER, ...)
                self.scenegraph.render()


        canvas = ScenegraphCanvas()

        @canvas.resize_event.connect
        def my_resize_handler(event):
            print "Canvas was resized"

- The EventEmitter class can be reimplemented to provide a modified event stream (such as smoothing mouse input events)

        class SmoothEventEmitter(EventEmitter)
            def input_event(self, event):
                # A raw motion event has occurred; move the 'target' position 
                # and re-start the timer if needed

            def on_timer(self):
                # emit new event with modified position

        canvas = Canvas()
        canvas.smooth_mouse_move_event = SmoothEventEmitter()
        canvas.mouse_move_event.connect(canvas.smooth_mouse_move_event.input_event)

- Zoomable ViewBox: A ScenegraphCanvas (see above) is used with a ViewBox visual contained inside the scenegraph. The job of the ViewBox is to provide a coordinate transformation for its child visuals and allow the user to modify that transformation by mouse interaction (panning / zooming). Dragging with the left mouse button pans the view, while dragging the right button scales the view (the exact button bindings are just an example; this must be made user-configurable). 

  In this example, mouse events pass from the backend to the Canvas, then from the Canvas to the SceneGraph. The Scenegraph then makes some decision about which object(s) in the scene should be notified of the mouse events and in what order (traditionally, the visual under the mouse pointer at the time of button-press receives all mouse events until the button is released again). 

  The ViewBox visual, just like Canvas, has its own set of EventEmitters connected to default handler methods. One of these methods handles mouse events and determines when a mouse drag is occurring and which button(s) are pressed. The event handler updates the transformation of the ViewBox, then requests a repaint via the scenegraph.

- A ViewBox (as above) contains an Image visual which just displays an image. Since the view is zoomable, it is possible to zoom such that the image occupies the entire view. Right-clicking on the Image raises a contex menu, defined by Image.on_mouse_click. When _dragging_ over the Image with the right mouse button, the mouse events are instead handled by the ViewBox to keep the expected zooming behavior. (Please note this is not a trivial example--deciding which visuals should be event recipients requires a lot of organization and communication between visuals and the scenegraph) 

- A ViewBox (as above) contains two orthogonal lines which can be moved by dragging with the left mouse button. When the mouse hovers over a line (with a margin of 5px or so), it changes color to indicate to the user that it can be dragged. If the mouse hovers over the intersection between the two lines, two different outcomes are possible: 

    - Both lines hilight, and dragging will accordingly move both lines. 
    - Only one line will hilight, and the one that is hilighted will be the only one that responds to mouse drag events (not this is also not trivial--we must guarantee that, as long as one line is hilighted, it will be the recipient of future left-drag-events). 

  Regardless of the position of the cursor, right-dragging the mouse _always_ causes the view to zoom. This is particularly tricky because the scenegraph needs to deliver left-drag events to the line(s) and right-drag events to the view.



Interface
---------


Examples
--------

    ## Three different ways to respond to mouse events. 
    class Visual(BaseVisual):
        def mouse_down_handler(self, event):
            print "Received a mouse event (%s) at position: (%s)" % (event.action, event.pos)

    vis = Visual()
    
    def callback1(event):
        print "mouse event occurred"
    vis.mouse_down_event.connect(callback1)

    @vis.mouse_down_event.connect
    def callback2(event):
        print "mouse event occurred"
        ## by calling event.accept(), we mark the event as handled.
        if event.button == 0:
            event.accept()

Full specification
------------------