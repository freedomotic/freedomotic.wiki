If enabled Freedomotic logs all messages in a file called _freedomotic.log_ created by log4j and located in _FREEDOMOTIC_ROOT/log_ folder.
It is configured to roll if the size is more than 500Kb

##How to enable logging##

Change the property **KEY_SAVE_LOG_TO_FILE** in _FREEDOMOTIC_ROOT/config/config.xml_ by choosing one of the following values:
**"OFF"** no logging, otherwise it's possible to specify a log level for the freedootic.log as 
KEY_SAVE_LOG_TO_FILE = INFO
KEY_SAVE_LOG_TO_FILE = DEBUG