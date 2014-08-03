###NOTE: THIS FEATURE WILL BE AVAILABLE WITH 5.5 VERSION###

##Introduction##
Plugins usually let the user interact with Freedomotic, e.g. by showing dialog boxes, logging messages and so on. I'd be advisable to let plugin use the user's language in order to make them much usable and understendable. If you're a developer and want to add your plugin the capability to 'speak' different languages, just follow this simple guide to adapt your code.

##Adding localization support##
Freedomotic ships a mechanism for easily support localized strings and allows the developer to use a prebuild bag of general purpose strings. Moreover the developer could add custom messages on his/her own

The static function to use, in place of your 'unlocalized' string is:
 [code] i18n.msg(_STRING_KEY_)[/code]
###A quick example###
 [code]
// old code (non localized)
Freedomotic.logger.info("Hello");
// new code
Freedomotic.logger.info(i18n.msg("greeting"));
[/code]
###Behind the scenes - what happens when calling i18n.msg() ?###
Freedomotic reads some system config to automatically guess user locale
it searches proper localization string inside [code]/i18n/Freedomotic locale .properties[/code]
if the current locale is not defined (translation doesn't exist) en_UK is used and Freedomotic.properties is loaded
##Advanced usages##
###Making custom plugin translations###
If global translation strings aren't enough, plugin's developer could write custom strings and save them using the following path, starting from plugin's base folder:
[code]
/ plugin_package_name / i18n / package_last_part .properties for en_UK
[/code]
or
[code]
/ plugin_package_name / i18n / package_last_part - locale .properties
[/code]
e.g.
[code]
/it.freedomotic.jfrontend/i18n/jfrontend.properties

/it.freedomotic.jfrontend/i18n/jfrontend-es_ES.properties
[/code]
###Accessing custom plugin translations###
Just pass the current object as a parameter to i18n.msg()
[code]
Freedomotic.logger.info("Plugin " + i18n.msg(this,"plug_name"));
[/code]
###Composing strings###
Consider the following example: we want to translate "save environment as", "save object as", "save room as" and so on. he translation files looks like this

Key string|	 Default translation|	 it_IT localization
-------------|-----------------------------|---------------------------
save_as	| Save as|	 Salva come
environment	| Environment|	 Ambiente

using a concatenation of strings doesn't work,

[code]
i18n.msg("save_as") + i18n.msg("environment";
[/code]
it'll result in "save as environment" ...

We can then use basic java string format, like that

Key string|	 Default translation|	 it_IT localization
-------------|-----------------------------|---------------------------
save_as|	 Save {0} as...|	 Salva {0} come...
environment|	 Environment	| Ambiente
[code]
 i18n.msg("save_as",new Object[]{i18n.msg(environment)});
[/code]
So the second variable is given as replacement for placeholder {0}. This applies to many placeholders, not only one.