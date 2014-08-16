## Autodiscover objects (AKA Join device feature) ##

This feature is used to allow hardware plugins to create objects automatically and place them on the environment map, already configured, like an autodiscover feature. The objects will be created and added to the loaded environment the first time their state change.

### How to make your plugin autodiscover enabled ###

For example: you have some bulbs connected to a relay board; the first time you turn on one of this lights freedomotic generates/autodiscovers a new light object and adds it to the environment, showing it on the map floor. To do so you only need to send a state change notification for an object, if this object doesn't exists (check is made on protocol+address values in the event) the object is generated, configured and placed on the frontend map.

Objects state changes are notified from your plugin to freedomotic sending a ProtocolRead event. To enable the join device feature you just need to add this two properties to your ProtocolRead event:

Property | Example Value | Description
-------------|-----------------------|-----------------
object.class | Light | The type of the object that will be created. It must be a string containing an object type as you see in the objects list menu of java frontend (when you press F6)
object.name | My Light | The name of the new object. If already exist a numeric ID will be added at the end like My Light 1
object.protocol | ProtocolName | The name of the protocol this object is linked (eg: ZWave)
object.address | 1234 | The address string (it is protocol dependent)

NOTE: omitting object.class and object.name propeties makes the ProtocolRead event to be discarded if no such object exists. If the object exists the state change described in the event is applied.

### Examples ###
All the following examples are related to an X10 plugin and the notification of a change from OFF to ON of the x10 device with address A01. Remember to change the values according to your neeeds.

    ProtocolRead event = new ProtocolRead(this, "X10", "A01");
    event.addProperty("x10.function", "ON");
    event.addProperty("object.class", "Light");
    event.addProperty("object.name", "My X10 Light");
    event.addProperty("object.protocol", "X10");
    event.addProperty("object.address", "A01");
    Freedomotic.sendEvent(event);
