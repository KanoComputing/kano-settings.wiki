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

This script attempts to find an open wireless network and connect to it. Additionally it is capable of reconnecting to secure networks associated to by kwifiprompt.

Usage:
- Case 1: Attempt connection to the strongest wireless non-secure network  
`sudo kanoconnect.py wlan0`

- Case 2: Attempt connection to a specified open network  
`sudo kanoconnect.py wlan0 essidname`

- Case 3: If the last cached network is found during scan, try to connect to it (secure / unsecure)  
`sudo kanoconnect.py -c wlan0`  
  
It might take some time for this script to finalise, depending on the wireless
networks in range, their signal strenght and response times to acquire a DHCP
lease.  
  
Portions of this code are extracted from the project [pywilist](https://code.google.com/p/pywilist/)  

The script needs root permissions. It is good to trigger it from `/etc/network/interfaces` post-up event.  

#### kano-wifi

This script is a guided, interactive step-by-step process to connect to a wireless network. Sets return code to 0 if connected, anything else meaning an error occurred.  

Exit codes:  
 - 1 need root privileges  
 - 2 no wifi dongle connected  
 - 3 a connection attempt is already in progress  

## Overclocking

## Account

## Wallpaper
