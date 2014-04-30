## Settings

This widget displays a menu with the most common settings. The user can launch a specific setting from it.   
File: [kano_settings.c](https://github.com/KanoComputing/kano-settings/blob/master/lxpanel-plugin/kano_settings.c)  

## Internet

This widget informs the user about the current internet status. If internet is not available then the WiFi setting can be launched from here.  
File: [kano_internet.c](https://github.com/KanoComputing/kano-settings/blob/master/lxpanel-plugin-internet/kano_internet.c)

## How to build
* Build dependencies: build-essential, pkg-config, libgtk2.0-dev, libmenu-cache1-dev, lxpanel, libfm-gtk1, libfm-dev  
* Run `make` command inside the folder with the .c file and Makefile.  
* Copy the output file (.so) to `usr/lib/arm-linux-gnueabihf/lxpanel/plugins/`  