This page provides technical details on the internals of DigiPi. DigiPi runs on a RaspberryPi, which is a computer running Linux. 

# Commands on the DigiPi menu
## SysInfo
Basic info on the system

## SysLog
Listing of details of actions occurring

## Packet Log
View the log of DireWolf, the software modem

## Shell
Access the Linux command line

To access the Linux software, You use the Shell on the DigiPi menu or you can ssh into the Raspberry Pi. The login user is Pi and the password is Raspberry

# Interesting files

## /home/pi

### configuration file directories
* /home/pi/local
* /home/pi/config
* /home/pi/fldigi
* /home/pi/flrig
### Direwolf config files
* direwolf.digipeater.conf
* direwolf.node.conf
* direwolf.tnc300b.conf
* direwold.tnc.bt.conf
* direwolf.tnc.conf
* direwolf.tracker.conf
* direwolf.winlink.conf
### Shell scripts
* ardop.sh              
* axcall.sh            
* bluetooth.sh           
* direwolf-dashboard.sh  
* direwolf.digipeater.sh 
* direwolf.node.sh       
* direwolf.tnc300b.sh     
* direwolf.tnc.bt.sh      
* direwolf.tnc.sh      
* direwolf.tracker.sh  
* direwolf.winlink.sh  
* fldigi.sh           
* js8call.sh
* linpac.sh
* localize.sh
* mercury.sh
* online.sh
* pat.sh
* saveconfigs.sh
* sstv.sh
* webchat.sh
* wsjtx.sh
### Python code
* digibanner.py  - This will display a splash screen on the LCD screen
`Usage:`
`    digibanner.py --big="big text on top" --small="small text under that"  --tiny="tiny text at bottom" --graphic="icon.png" --display="st7789"`
* digibuttons.py - start/stop tnc and digipeater with gpio buttons
* direwatch.py - shows the latest info from the direwolf log file on the display screen
`Usage:`
  `  direwatch.py --log="/run/direwolf.log" --fontsize="30" --title_text="DigiPi"  -o`
  `  (-o option displays one station at a time, full screen)`
* ILI9486.py - support for ILI9486 RPi Displays
* MHS35.py - support for MHS-3.5inch RPi Display
* temp.py - display DigiPi Tracker temperature