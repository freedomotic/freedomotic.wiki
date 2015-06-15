# Freedomotic on Ubuntu Snappy #
Freedomotic porting on Ubuntu Snappy. Repository on [GitHub](https://github.com/freedomotic/fd-snappy)

##Setting a Snappy Development System##

1. Download Ubuntu 15.04
2. Install snappy cli with `sudo apt-get install ubuntu-snappy-cli`
3. Snappy checks your app configuration so you need to install **review tools**. For 15.04:
https://launchpad.net/~snappy-dev/+archive/ubuntu/tools/+files/click-reviewers-tools_0.26_all.deb

##Prepare your snap package##

1. `git clone https://github.com/freedomotic/fd-snappy.git `
2. `cd fd-snappy`
3. Download Oracle Java 7 for ARM from http://archive.raspberrypi.org/debian/pool/main/o/oracle-java7-jdk/oracle-java7-jdk_1.7.0+update40_armhf.deb
4. Extract the archive and copy the content of _jre_ folder (_bin_ & _lib_) into _fd-snappy/jre_ folder
5. Download the last available Freedomotic build from [here](http://teamcity.codebetter.com/guestAuth/repository/download/bt1177/.lastSuccessful/freedomotic-5.6.0-%7Bbuild.number%7D.zip) and extract it into _fd-snappy/freedomotic_ 
6. `sudo snappy build .`

![](http://freedomotic.com/sites/default/files/easy_gallery/medium_snappy-freedomotic8.jpg)

##Upload & install the snap to your snappy device##
You have two options:

###from your development system###
Determine the ip address of your snappy device with `ifconfig` then digit

`snappy-remote --url=ssh://<ip-of-your-snappy-core-device> install ./freedomotic_5.6.0_armhf.snap`

###from local###
Upload the app to your snappy device by ssh (using SCP)

![](http://freedomotic.com/sites/default/files/easy_gallery/medium_freedomotic-snappy2.JPG)

then digit in console

`sudo snappy install --allow-unauthenticated freedomotic_5.6.0_armhf.snap `

![](http://freedomotic.com/sites/default/files/easy_gallery/medium_freedomotic-snappy3.JPG)

##Run Freedomotic##
From command line digit

`freedomotic.start`

![](http://freedomotic.com/sites/default/files/easy_gallery/medium_freedomotic-snappy4.JPG)

Point your browser to http://ip-of-your-snappy-core-device:9111 and play with our [API](https://github.com/freedomotic/freedomotic/wiki/Freedomotic-APIs)

##Tested Boards##

[Raspberry Pi2](http://people.canonical.com/~ogra/snappy/raspberrypi2/)