Event system API
================

This document describes the full specification of the event system API which is a generic callback registration system. It is most commonly used to process user and window-system events. 


Overview
--------

The event system allows some basic callback management with features inspired by Qt's signal/slot mechanism and pyglet's event system:
  - When events occur such as user interaction, windowing system changes, or anything else that may be of global interest, an instance of the Event class is generated with information about the event.
  - The application is notified that the event has taken place by calling `some_event(...)` on any appropriate objects. For example, a visual object that is clicked on might be informed by calling `visual.mouse_down_event(...)`. This causes a MouseDownEvent instance to be created. 
  - Callbacks may be registered with the EventEmitter object to be invoked whenever events of that specific type are generated. For example: 

        def mouse_event(ev):
            print ev.pos
        visual.mouse_down_event.connect(mouse_event)

  - Similarly to pyglet, callbacks may also be registered with a decorator:
    
        @visual.mouse_down_event.connect
        def mouse_event(ev):
            print ev.pos

  - The object itself may opt to handle the event by defining an appropriately named method:

        class Visual:
             def mouse_down_handler(self, ev):
                 print ev.pos
             # or perhaps:
             def on_mouse_down(self, ev):
                 print ev.pos

  - Callbacks may be disconnected individually or in batches:
    
        visual.mouse_down_event.disconnect(mouse_event)  # remove a single callback
        visual.mouse_down_event.disconnect()  # remove all callbacks for this event type
   
  - Or, alternatively (we have to decide on this) all eventEmitters are in one events object.
        
        visual.events.mouse_down.disconnect(mouse_event)  # remove a single callback
        visual.events.mouse_down.disconnect()  # remove all callbacks for this event type
        visual.events.disconnect()  # remove all callbacks on this visual

  - Registered callbacks may modify the event or prevent it being delivered to any further callbacks.
  - Callbacks may be temporarily blocked/unblocked.

Thus far, the system described is sufficient to handle basic window-system events, user input, and other custom events (for example, visuals may wish to be notified when global settings like stylesheets are changed, or if the position of a parent visual has changed).

The rest of the event system specification will detail how events propagate from the window system into a scenegraph. This has some non-trivial problems to be solved:

  - The input event types need to be defined. What does a mouse Event look like? A touch Event? 
  - How do we know which objects should react to mouse/stylus/touch input? We can use OpenGL's picking mechanism, but it is often the case that the 'pickable' area for an object is not the same as its visual area. 
  - How can this be implemented efficiently? Should we require visuals to declare a bounding rectangle to facilitate fast collision detection? 
  - If multiple visuals are stacked over one another, then there must be a protocol for determining which visual(s) will receive mouse/stylus/touch events. For example, visuals must be able to exclude one another from receiving future events. This makes it possible to have visuals respond to mouse hover events (eg, by changing their color) and then be guaranteed to receive click/drag events as long as they are still hilighted. 

Interface
---------


Examples
--------

    ## Three different ways to respond to mouse events. 
    class Visual(EventReceiver):
        def mouse_event(self, event):
            print "Received a mouse event (%s) at position: (%s)" % (event.action, event.pos)

    vis = Visual()
    
    def callback1(event):
        print "mouse event occurred"
    vis.connect('mouse', callback1)

    @vis.connect('mouse')
    def callback2(event):
        print "mouse event occurred"
        ## by calling event.accept(), no other callbacks
        ## will receive this event.
        if event.button == 0:
            event.accept()

Full specification
------------------
