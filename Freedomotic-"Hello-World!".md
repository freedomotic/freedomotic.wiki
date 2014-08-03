Here you'll learn how to add features starting from the "hello-world" plugin. This plugin is made of some boilerplate java code that you can use as foundation to create your own plugin.   

Open the "freedomotic" maven project with your favourite IDE and compile it if not already done. This will build a set of modules; remember the "freedomotic-core" module is the freedomotic runtime, start it from your IDE to have freedomotic running.    
  
Now open the "hello-world" module in your IDE: when you compile it, it will be automatically installed into the freedomotic-core runtime, so any code change you do can be tested just restarting "freedomotic-core" from your IDE.    
    
JetBrains, the devevelopers of the great IntelliJ IDEA, has kindly provided us with a license for the ULTIMATE edition of their amazing IDE. Freedomotic contributors can get one of this licenses for free, instead of paying 179$+VAT. If you are interested write to info@freedomotic.com.     
    
Here are some example changes you can do at the "hello-world" plugin to get used to freedomotic.     

##Write a message to the GUI using a Freedomotic event##
   
in onRun() method of your plugin write:

```java
    protected void onRun() {
      //get and format the current date and time
      DateFormat dateFormat = new SimpleDateFormat("yyyy/MM/dd HH:mm:ss");
      Date date = new Date();
      //create a freedomotic message event
      MessageEvent message = new MessageEvent(null, "Hello world plugins says current time is " + dateFormat.format(date));
      notifyEvent(message);
    }
```

then build your plugin, start Freedomotic, start your plugin, you will see a blue bubble with the current date and time in the upper left side of the environment map.
IMPORTANT: MessageEvent was introduced in current development version (v5.5 Bender) which is available only on GIT repository, it's not yet released

##Make your plugin send emails##

in onRun() method of your plugin write:

```java
    protected void onRun() {
        MessageEvent message # new MessageEvent(this, "The mail text");
        message.setType("mail"); //send this message as an email
        message.setTo("destination@gmail.com"); //the destination mail address
        notifyEvent(message);
    }
```

**this requires the [Mailer plugin](/content/plugins/mailer) to be installed and properly configured.**

##Print the list of objects in the environment##

in onRun() method of your plugin write:

```java
    protected void onRun() {
            StringBuilder buffer = new StringBuilder();
            for (EnvObjectLogic object : EnvObjectPersistence.getObjectList()) {
                buffer.append(object.getPojo().getName() + "\n");
                for (BehaviorLogic behavior : object.getBehaviors()) {
                    buffer.append("  " + behavior.getName() + ": " + behavior.getValueAsString()  + "\n");
                }
            }

            //print the string in the freedomotic log using INFO level
            Freedomotic.logger.info(buffer.toString());
    }
```

then build your plugin, start Freedomotic, start your plugin, with a right click on "Log Viewer" plugin you will see the list of objects printed. NOTE: change logging level to "INFO" using the combobox of log viewer plugin to filter the less important log records.

## Print the list of zones of the environment ##
TODO

## Change an object location on the map ## 
This piece of code iterates over all loaded objects and moves objects of type Person to a random location. The randomLocation() function should be implemented and must return an [code]it.freedomotic.model.geometry.FreedomPoint[/code] type (remember to add freedomotic-model.jar to your classpath)

```java
    protected void onRun() {
        for (EnvObjectLogic anObject : EnvObjectPersistence.getObjectList()) {
            if (anObject instanceof it.freedomotic.objects.impl.Person){
                Person person = (Person)anObject;
                FreedomPoint location = randomLocation();
                person.getPojo().getCurrentRepresentation().setOffset(
                        (int)location.getX(), 
                        (int)location.getY()
                        );
                person.setChanged(true);
            }
        }
    }
```

## Change objects state programmatically## 
This is the case you want an object to change behavior if something happens in the real environment. For example a light turns on in your livingroom and you want Freedomotic frontend to reflect this change visually displaying a bulb on icon.
To do this you have to:

* Make your plugin read a state change from hardware or other webservice
* Notify this change to Freedomotic using a ProtocolRead event
* Define a Trigger in XML in the /data/trg folder of your plugin to filter the event conditions (eg: if temperature < 20). An example https://github.com/freedomotic/freedomotic/blob/master/plugins/devices/phwswethv2/src/main/resources/data/trg/read-status-change.xtrg
* Link this trigger to an object. To do this you can use the Java Frontend plugin for example (right click on an object and change the values in the "Trigger mapping" tab). Doing so you make the object aware that its status is related to the hardware status defined in the trigger which is notified by the event above.

An example

You can create a ProtocolRead event this way. Use this import to make the ProtocolRead event available

```java
 import it.freedomotic.events.ProtocolRead;

 ProtocolRead event = new ProtocolRead(this, "X10", "A01");
 event.addProperty("x10.function", "ON");
 event.addProperty("object.class", "Light");
 event.addProperty("object.name", "My X10 Light");
 notifyEvent(event);
```

Remember that protocol and address must be EXACTLY (read match the case) the same as the onces defined in the target object. The protocol is a string you can freely define to identify your plugin. This will be used in objects to bound it to your plugins, so you are saying "this object is driven by this plugin".

##Interact with users using a dialog box with multiple answers## 
You can take full advantages of other installed modules from your plugin. For example you can use a third party text to speech plugin to make it say something programmatically from your plugin.
You haven't to worry about how the external plugins works, you simply send to it a generic command. The example below uses java frontend plugin to prompt a dialog with three choices.

```
 public void askSomething() {
     final Command c = new Command();
     c.setName("Ask something silly to user");
     c.setReceiver("app.actuators.frontend.javadesktop.in");
     c.setProperty("question", "<html><h1>Do you like Freedomotic?</h1></html>");
     c.setProperty("options", "Yes, it's good; No, it sucks; I don't know");
     c.setReplyTimeout(10000); //10 seconds

    new Thread(new Runnable() {
        public void run() {
           Command reply = Freedomotic.sendCommand(c);
              if (reply != null) {
                 String userInput = reply.getProperty("result");
                     if (userInput != null) {
                     System.out.println("The reply to the test question is " + userInput);
                       } else {
                        System.out.println("The user has not responded to the question within the given time");
                       }
                    } else {
                      System.out.println("Unreceived reply within given time (10 seconds)");
                  }
              }
            }).start();
        }
```

## Add a GUI to the plugin ##
To add a graphical interface you must create a Jframe and link it to the plugin in onStart() with the following code
```java
    gui = new PluginJFrame();
```
To open the GUI right click on the plugin icon.