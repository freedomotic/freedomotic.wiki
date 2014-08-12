##General##
###What platforms are supported?###
Freedomotic can run on any OS with Java support (Linux, Windows, Mac, …).

###Can I run Freedomotic on Raspberry PI?###
Sure, follow this instructions http://www.freedomotic.com/content/install-freedomotic-raspberry-pi

###What version of Java do I need to run Freedomotic?###
Freedomotic can run on JDK version 6 or higher. 

###What tecnologies / tools are used?###
Freedomotic adopts open source tecnologies for development and project management.
  
###I need help.<div>[toc hidden:1]</div><!--break-->[toc]

##General##
###What platforms are supported?###
Freedomotic can run on any OS with Java support (Linux, Windows, Mac, …).

###Can I run Freedomotic on Raspberry PI?###
Sure, follow this instructions [/content/install-freedomotic-raspberry-pi](/content/install-freedomotic-raspberry-pi)

###What version of Java do I need to run Freedomotic?###
Freedomotic can run on JDK version 6 or higher. 

###What tecnologies / tools are used?###
Freedomotic adopts open source tecnologies for development and project management.
  
###I need help. How?###
First of all consult our online documentaton. You can post on the groups (http://www.freedomotic.com/og).
If you are a developer you can subscribe our technical mailing list (https://groups.google.com/forum/#!forum/freedom-domotics)

###How can I contribute?###
We are looking for people to grow the project. You can contribute in many ways:

1. Develop: join the development team. Start a personal project with Freedomotic or integrate one you have already coded. We are interested in remote control, media streaming, mobile develop, fuzzy logic, artificial intelligence, device control (such as X-10, KNX/EIB, OpenWebNet, Arduino, Z-Wave, Zigbee, EnOcean, Insteon PLC) just to name some... Please visit our wish list to apply as developer of one of these projects.
2. Join the Freedomotic translation team
3. Help us to improve our documentation or publish written tutorials/videos about something you can do with Freedomotic
4. Use and test the software and plugins
5. Design user interfaces, icon packs, and anything related to design the project branding
6. Promote: talk about Freedomotic in your blog or help us to write better documentation.
7. Give ideas of possible use cases in which freedomotic can be applied
8. Sponsor your personal project joining as Affiliate Project.
9. If you are an ITC Company please consider our Partnerships&Supporters program.

###Can I use Freedomotic in commercial projects?###
Yes you can, and we encourage it!
Freedomotic is released under GNU GPL 2 license, both for core and for java plugins so any right/restriction of this license is applied. You can even sell Freeedomotic copies or get paid to develop plugins for third parties.
You can also fork Freedomotic, modify it and sell it. About this last case if you have some use cases that are not currently covered, before forking the project we suggest to start a discussion and let us know your needs, this way we can plan the implementation of new features into freedomotic-core and maintain the development effort on a single direction. You can partecipate in first person to change the freedomotic-core if you want it, we are glad to have new core developers. However the plugins system allows you to extend Freedomotic in a very flexible/powerful way, also using not Java languages, so rerely core changes are needed, even for complex extensions.
Here the GNU GPL2 FAQ http://www.gnu.org/licenses/old-licenses/gpl-2.0-faq.html#GPLCommercially

##Users##

### How to run Freedomotic headless (server mode with no GUI) ###
In Freedomotic also GUIs are plugins. Freedomotic is shipped with a basic desktop GUI plugin installed into plugins/devices/frontend-java folder. Just move the "java-frontend" folder away from there and restart Freedomotic without any GUI.

##Developers##
###What IDE can I use for developing?###
Freedomotic code is based on Maven (http://maven.apache.org/) so you can use any IDE supporting it: for example Netbeans, IntelliJ,  Eclipse.

###Getting started with Netbeans###
In Netbeans, after cloning the GIT repository, do this:

*  File -> Open project and search for the folder in which you cloned Freedomotic. It should appear with a red and gray "ma" icon, meaning it is a maven project. Open this one.
*  Then right click on the Freedomotic project and to "clean and build"
*  Click on the triangle near to Freedomotic project to see what's inside. You should now see a "modules" folder, open it and start the "freedomotic-core" project with the big green play button on the Netbeans toolbar. If asked the main class is in "com.freedomotic.app.Freedomotic.java" but should be detected automatically.


###I need a lib for my plugin. How to add it?###
Freedomotic code is based on Maven (http://maven.apache.org/) so you must add a dependency for the lib in your plugin pom.xml file. First visit the official Maven repository (http://mvnrepository.com/) and search your lib. If it's not included please send a mail to our team with all the details. We'll make it available on our own Maven repository. 