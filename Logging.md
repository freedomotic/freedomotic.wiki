If enabled Freedomotic logs all messages in a file freedomotic.log created by log4j and located in log folder.
It is configured to roll if the size is more than 500Kb

##How to enable logging##

Change the property KEY_SAVE_LOG_TO_FILE in config/config.xml by choosing one of the following values:
"OFF" no logging, otherwise it's possible to specify a log level for the freedootic.log as 
KEY_SAVE_LOG_TO_FILE = INFO
KEY_SAVE_LOG_TO_FILE = DEBUG