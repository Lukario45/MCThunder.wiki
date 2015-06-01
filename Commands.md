# How to make a command for MCThunder


This page is for making command for MCThunder.


## Making a command without a plugin


You can make commands for MCThunder without any need to install any plugins. Making a command for a plugin and a non plugin is overall the same process except a few steps that differ. 

For commands without a plugin you *should* be able to open the MCThunder jar and throw the commands in the package for commands, regardless of whether this works or not we will be adding a commands folder and loading them from that folder.


## Making commands for plugins


This process will be simple, there will be no silly registering commands in a plugin.yml you will take all of your plugin's commands and put them in your.plugins.package.commands package. This will either be automatically registered upon plugin load or we will have you say the package somewhere in your plugins main class.