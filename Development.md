## Dev environment
1. Make sure you install and start [Kano DevBox](https://github.com/KanoComputing/kano-debber/wiki/Kano-DevBox)
2. Install *kano-settings* using the icon on the desktop
![Imgur](http://i.imgur.com/8ompygB.png?1)
3. Now you will be able to run and develop *kano-settings* on Kano DevBox! 
4. Open a terminal and type `sudo kano-settings`


## Keyboard

This setting configures the keyboard given a layout and variant. 

#### Files
[set_keyboard.py](https://github.com/KanoComputing/kano-settings/blob/master/kano_settings/set_keyboard.py): UI class  
[keyboard_config.py](https://github.com/KanoComputing/kano-settings/blob/master/kano_settings/set_keyboard.py): The keyboard settings are stored in `/etc/default/keyboard`.  
[keyboard_layouts.py](https://github.com/KanoComputing/kano-settings/blob/master/kano_settings/keyboard/keyboard_layouts.py): List of layouts and variants per continent  

## Mouse

Configuration of the mouse speed: low (1), normal (default), high (10). The command to apply this change is `xset m [value]`  

#### Files
[set_mouse.py](https://github.com/KanoComputing/kano-settings/blob/master/kano_settings/set_mouse.py): UI class  

## Audio

Audio output can be set to Analog or HDM using 

#### Files
[set_audio.py](https://github.com/KanoComputing/kano-settings/blob/master/kano_settings/set_audio.py): UI class  

## Display

## Email

## Wifi

#### kano-connect



#### kano-wifi

Check the [WiFi wiki page](https://github.com/KanoComputing/kano-settings/wiki/WiFi)  

## Overclocking

## Account

## Wallpaper
