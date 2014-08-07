##What is a plugin##
Freedomotic is an application extensible through plugins. Plugins are simple classes within a .jar java package. Each plugin is deployed in the /FREEDOMOTIC_ROOT/plugins/ folder and loaded and initialized automatically at Freedomotic startup.

The communication between the plugin and Freedomotic is automatically managed via a Message Oriented Middleware. Plugins in addition to the 'Manager of the messages' have direct access to Freedomotic data structures. In a plugin, you can create, read, update, or delete data and use them to accomplish your goals.

![Freedomotic architeture layers](http://freedomotic.com/images/wiki/architecture-layers.png)

## Create a new plugin from template ##

1. **Copy and paste the hello-world example you can find in GIT_ROOT/plugins/devices/hello-world**. Open this project along with freedomotic-core in your favourite IDE and start to do the changes. Any time you compile, the plugin will be installed into freedomotic-core, so you can simply start freedomotic-core to see your plugin running.
1. Implement the HelloWorld.java class methods and rename the class and the [path to manifest](/content/plugins-manifest) in the class Constructor according to the new name of your plugin. Soon this step will be substituted with a Maven Archetype.
1. Compile the plugin and start freedomotic to testi it.
1. Add commands, triggers and resources in the _src/main/resources/data/_ folder of this plugin (take a look at the folder diagram above)

##Plugins features##

* plugin configuration management
* user interface accessible by right click in plugins list
* simplyfied access to freedomotic data structures
* automatic management of plugin lifecycle (loaded, running, stopped,...)
* access to the messaging system (read/write events and commands)
* installation and upgrade of plugins from a marketplace
* simplified programming implementing events (onCommand(), onRun(), onStart, onStop(), ...). 

## Plugin's folder structure ##
```
frontend-java/
├── pom.xml                                                                  //THE MAVEN POM FILE
└── src
    ├── main
    │   ├── java
    │   │   └── it
    │   │       └── freedomotic
    │   │           └── jfrontend
    │   │               └── JavaDesktopFrontend.java         //THE PLUGIN SOURCE CODE
    │   └── resources
    │       ├── data (PLUGIN DATA FOLDER)
    │       │   └── i18n
    │       │       ├── jfrontend_it_IT.properties                //ITALIAN TRANSLATION
    │       │       ├── jfrontend.properties                        //DEFAULT LANGUAGE
    │       │   └── cmd                                                    //PLUGINS COMMANDS XML FILES
    │       │   └── rea                                                     //PLUGINS REACTIONS XML FILES
    │       │   └── trg                                                      //PLUGINS TRIGGERS XML FILES
    │       │   └── resources                                           //PLUGINS IMAGES FILES
    │       └── desktop-frontend.xml                              //THE PLUGIN MANIFEST
    └── test
        └── java
            └── it
                └── freedomotic
                    └── jfrontend
                        └── JavaDesktopFrontendTest.java     //UNIT TEST FILE
```

##How to make a non-Java application communicate with Freedomotic##

Till now we talked about how to extend Freedomotic with Java plugins. However is possible to make non-Java application communicate with Freedomotic (http://freedomotic.com/wiki/freedomotic-api-external-softwares). Freedomotic uses ActiveMQ for messaging. So it's possibile to make other software written in an ActiveMQ supported language ( (for instance PHP, C, C++, AJAX, Python, ...)  communicate with Freedomotic. You can have an idea visiting this link http://activemq.apache.org/connectivity.html