When you create a new command you can choose two different ways, the first is the creation of an xml file deployed in the FREEDOMOTIC_ROOT/data/cmd folder, the second option is to use the AutomationEditor plugin. The first choice is the better for developers because it guarantees full control of the values.

A Freedomotic command is a container of customizable parameters in the form of [code]parameter = value[/code].

##Introduction
When you create a new command you can choose two different ways, the first is the creation of an xml file deployed in the FREEDOMOTIC_ROOT/data/cmd folder, the second option is to use the EventEditor plugin. The first choice is the better for developers because it guarantees full control of the values because the EventEditor is still under development.

A Freedomotic command is a container of customizable parameters in the form of [code]parameter = value[/code]. Standard parameters are name, description and receiver to guarantee the correct routing of the message to the actuator that can execute the task.

The commands xml files are messages used to instruct the actuators on which action must be performed. Some commands are created at runtime, the same way the sensors creates events, however commands can be created at "design" time by the developer, to have this command embedded in the plugin (in PLUGIN_NAME/data/cmd folder), or they can be created at runtime by the user/configurator (and it will be saved in FREEDOMOTIC_ROOT/data/cmd folder).

## Commands fields ##

### Properties received by a [driver plugin](/wiki/communicate-hardware-devices-driver-plugin) ###
* @owner.*: all object properties and behaviors with the value they had before automation execution. If an automation rises the light brightess values, the property @owner.object.behavior.brightness **contains the starting value not the target value**. **This is received only by driver like plugins.**
* +Any plugin specific property, defined in the xml command in data/cmd folder of the plugin itself.

#### An example (turn on X10 device) ####
This are the properties received by a driver plugin which implements communicaton with X10 hardware.

* owner.object.protocol=X10
* owner.object.address=A01
* owner.object.name=Light one
* owner.object.type=EnvObject.ElectricDevice.Light
* owner.object.behavior.brightness=100
* owner.object.behavior.powered=false
* x10.gateway=PMIX35
* x10.function=ON

### Properties received by a [service plugin](/wiki/communicate-web-services-service-plugins) ###
* @event.*: contains all events properties
* @current.*: contains the properties of the event after the evaluation of the previous commands of this automation. If an automation rises the light brightess values, the property @current.object.behavior.brightness **contains the target value not the starting value**.
* +Any plugin specific property, defined in the xml command in data/cmd folder of the plugin itself.

#### An example (say ElectricDevice current state) ####
This are the command properties received by a text to speech plugin when the automation _IF [a light turns on] THEN [say ElectricDevice current state]_ is performed

* event.sender=Light
* event.date.day=4
* event.date.day.name=Thursday
* event.date.month=10
* event.date.month.name=October
* event.date.year=2012
* event.time.hour=18
* event.time.minute=15
* event.time.second=15
* event.object.type=EnvObject.ElectricDevice.Light
* event.object.currentRepresentation=1
* event.object.name=Light one
* event.object.protocol=X10
* event.object.address=A01
* event.object.behavior.powered=true
* event.object.behavior.brightness=100
* current.object.name=Light one
* current.object.type=EnvObject.ElectricDevice.Light
* current.object.protocol=X10
* current.object.address=A01
* current.object.behavior.powered=true
* current.object.behavior.brightness=100
* say=Light one is on with brightness at 100%.

## The structure of a command ##

Field|	Description
-------|-------------------
name         |  A short string that identifies the effect of the command execution (eg: turn on light in the kitcken)
description |  An extended description of the effect of the command execution. Write it in form "IF anEvent OCCURS THEN THE SYSYEM ... yourDescription
receiver     |  The Channel on which the target plugin is listening to
delay         |  Not Yet Implemented, let this parameter to 0
properties | A set of properties in form "key = value". Read the section below to know more about properties received by plugins

## Commands for the BahaviorManager ##
This commands can be used to change objects state in "if this then that" automations, like "if it's dark then turn on garden lights".
Here some example of commands sent to the freedomotic internal BehaviorsManager. It accepts a predefined set of properties keys. Any plugin can have is own set of keys, what decides the keys a plugin respond to is just the code you write in the onCommand() method implementation.

###Turn on object named "livingroom light"
```xml
<com.freedomotic.reactions.Command>
  <name>Turn on livingroom light</name>
  <receiver>app.events.sensors.behavior.request.objects</receiver>
  <description>turns on an object called livingroom light</description>
  <editable>true</editable>
  <properties>
    <properties>
      <property name="behavior" value="powered"/>
      <property name="value" value="true"/>
      <property name="object.name" value="Livingroom light"/>
    </properties>
    <tuples/>
  </properties>
</com.freedomotic.reactions.Command>
```

####Switch power of all Light type objects in all environments####
```xml
<com.freedomotic.reactions.Command>
  <name>switch power for all lights</name>
  <receiver>app.events.sensors.behavior.request.objects</receiver>
  <description>switch power for all lights</description>
  <editable>true</editable>
  <properties>
    <properties>
      <property name="behavior" value="powered"/>
      <property name="value" value="opposite"/>
      <property name="object.class" value="EnvObject.ElectricDevice.Light"/>
    </properties>
    <tuples/>
  </properties>
</com.freedomotic.reactions.Command>
```

####Switch power of all Light type objects in room named 'Kitchen'####
```xml
<com.freedomotic.reactions.Command>
  <name>switch power for all kitchen lights</name>
  <receiver>app.events.sensors.behavior.request.objects</receiver>
  <description>switch power for all lights</description>
  <editable>true</editable>
  <properties>
    <properties>
      <property name="behavior" value="powered"/>
      <property name="value" value="opposite"/>
      <property name="object.class" value="EnvObject.ElectricDevice.Light"/>
      <property name="object.room" value="Kitchen"/>
    </properties>
    <tuples/>
  </properties>
</com.freedomotic.reactions.Command>
```


####Increase brightness (one step) of all Light type objects in the environment####
```xml
<com.freedomotic.reactions.Command>
  <name>Increase lights brightness</name>
  <receiver>app.events.sensors.behavior.request.objects</receiver>
  <description>increases light brightness</description>
  <editable>true</editable>
  <properties>
    <properties>
      <property name="behavior" value="brightness"/>
      <property name="value" value="next"/>
      <property name="object.class" value="EnvObject.ElectricDevice.Light"/>
    </properties>
    <tuples/>
  </properties>
</com.freedomotic.reactions.Command>
```

####Decrease brightness (one step) of all Light type objects in the environment####
```xml
<com.freedomotic.reactions.Command>
  <name>Decrease lights brightness</name>
  <receiver>app.events.sensors.behavior.request.objects</receiver>
  <description>decreases lights brightness</description>
  <editable>true</editable>
  <properties>
    <properties>
      <property name="behavior" value="brightness"/>
      <property name="value" value="previous"/>
      <property name="object.class" value="EnvObject.ElectricDevice.Light"/>
    </properties>
    <tuples/>
  </properties>
</com.freedomotic.reactions.Command>
```

## Command Scripting ##

Commands parameters can be scripted using javascript syntax like this:
```xml
<com.freedomotic.reactions.Command>
  <name>Say the current temperature converted in fahrenheit</name>
  <receiver>app.actuators.media.tts.in</receiver>
  <delay>0</delay>
  <timeout>2000</timeout>
  <description>say the current temperature using TTS engine</description>
  <hardwareLevel>false</hardwareLevel>
  <persistence>true</persistence>
  <executed>false</executed>
  <properties>
    <properties>
      <property name="say" value="= say="The current temperature in @event.zone is " + Math.round(((@event.temperature+40)*1.8)-40) + " fahrenheit degrees. In celsius is @event.temperature degrees"/>
    </properties>
    <tuples/>
  </properties>
</com.freedomotic.reactions.Command>
```

This command uses text to speech to say the current temperature in a zone and makes a on the fly conversion fron celsius to fahrenheit degrees. The property key of the is a variable in the scripting context that can be evaluated. To make a value scriptable it must start with an "=" just like Excel. Value that not start with "=" are the same as the previous freedom versions.

Here other example of scripting:
```xml
<property name="myVar" value="= myVar=0; for (i=0; i<10; i++) myVar+=i;"/> //sums the first 10 integer and store the value in myVar property
<property name="myVar" value="= if (1==1)  myVar=1; else myVar="AREYOUJOKING?";"/> //if one is one myVar property is one
<property name="myVar" value="= myVar=!@event.object.powered;"/> //negate the powered value of on envobject; if is true becomes false, if is false become true
```