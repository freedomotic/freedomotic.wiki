# Overview #
Implementation of p2p synchronization of different Freedomotic instances.
If you turn on a light in instanceA the change is reflected in instanceB. Also moving an object changes its location in both instances. 

## Roadmap ##
To reach this goal we made some changes
* identified a single Freedomotic instance using an unique id and appended this id to each generated message 
* changed the messaging broker url to **peer://freedomotic/INSTANCE_UUID**
* changed broker websocket and stomp endpoint to run on the first available port, otherwise it couldn't start two different Freedomotic instances on the same machine as the port would be already in use

This means the port for ws and stomp endpoint will change at each run.

## Todo ##
* implement a "fix port number" in the **config.xml** file to make it static when needed
* add a SynchManager component (already developed in its first raw version)
* get startup data from another already running Freedmotic instance

## How to use ##
Workaround for now is sharing the **data** folder on Dropbox and make both instances to read from the same folder to start. No problem if you run both instances from the same PC because they already share a common **data** folder.

**NOTE:** The restapi3 port is still static (9111) so the second Freedomotic instance will not be able to start this plugin. 