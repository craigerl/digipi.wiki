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

The DigiPi has a read-only filesystem. Log files, config files and such are stored in a RAM disk /tmp /run

## Log files
* /run/direwolf.log

## /home/pi

### configuration file directories
* /home/pi/local
* /home/pi/config
* /home/pi/fldigi
* /home/pi/flrig
### config files
* localize.env - info you enterred in the Initialize form

_Need to list config files for audio devices, CAT devices and PTT_

### Direwolf config files
* /home/pi/direwolf.digipeater.conf
* direwolf.node.conf
* direwolf.tnc300b.conf
* direwold.tnc.bt.conf
* direwolf.tnc.conf
* direwolf.tracker.conf
* direwolf.winlink.conf
### Shell scripts
* ardop.sh - startup ARDOP          
* axcall.sh  - start axcall, Using AX.25 and tnc          
* bluetooth.sh - startup uvicorn bluetooth        
* direwolf-dashboard.sh  - startup direwolf dashboard /home/pi/direwolf-dashboard/
* direwolf.digipeater.sh - startup a direwolf digipeater & node - advertise node on aprs.fi
* direwolf.node.sh  - startup direwolf node    
* direwolf.tnc300b.sh  - startup Direwolf tnc
* direwolf.tnc.bt.sh  - startup  Highly experimental Bluetooth TNC connection 
* direwolf.tnc.sh  - startup Direwolf TNC    
* direwolf.tracker.sh  - startup Direwolf Tracker
* direwolf.winlink.sh  - startup Direwolf in WinLink RMS mode
* fldigi.sh - startup Fldigi in a VNC server        
* js8call.sh - startup js8Call in a VNC server
* linpac.sh - startup linpac AX.25 
* localize.sh - edits a bunch of configuration files with info from localize.env (info you set in the Initialize form)
* mercury.sh - startup Mercury service
* online.sh - indicate on LCD screen that digipi is online with network status
* pat.sh - startup pat http email client
* saveconfigs.sh - makes filesystem writeable and stores configs on SDcard
* sstv.sh - startup qsstv app
* webchat.sh - startup aprsd webchat
* wsjtx.sh - startup wsjtx in VNC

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

* direwolf_dashboard - A lightweight, web-based live display of [Direwolf](https://github.com/wb2osz/direwolf) TNC activity. Designed to run on a **Raspberry Pi Zero 2W** — shows a live map of APRS stations and a scrolling packet log in your browser.

### WSJT-X
WSJT-X adi logs are now available for download at http://digipi/logs/

You can also copy them over using scp/sftp, Filezilla, for example,

 `scp pi@10.XX.XX.XX:~/.local/share/WSJT-X/wsjtx_log.adi “C:\Users\NAME\Desktop`

### Direwolf

Direwolf is a software modem/TNC. 

The main user doc for Direwolf (software modem/TNC) is at -> [[text](https://github.com/wb2osz/direwolf/blob/master/doc/User-Guide.pdf)](https://github.com/wb2osz/direwolf/blob/master/doc/User-Guide.pdf) 

You need to look at the running Direwolf config file to see what kinds of beacons are configured and look at the direwolf startup screen to see what it says it's using, etc.

It's an unmolested position beacon just as Craig included in the distro. No changes other than changing path to RF as Craig included in the comment
`#put us on aprs.fi map via internet
#change sendto=IG to sendto=RF to send beacons over RF
PBEACON sendto=RF compress=1 delay=00:15 every=30:00 symbol="igate" overlay=R lat=42.8226 long=-71.6278 comment=" DigiPi http://digipi.org/"`

To see what Direwolf is doing, go to the main DigiPi web interface and click on the "Shell" option.  A new browser window will open and give the password for the "pi" account (raspberry).  Once there, run the command: `tail -f /run/direwolf.log`   Now, back to the main Digipi UI interface, and start your desired APRS service by clicking on it and see the slider turn green. ack in the Shell window, youll see what's happening with Direwolf.

* Go into Shell, you can manually stop direwolf and restart it in calibrate mode.  
`sudo killall direwolf`  

To start Direwolf in calibrate mode, add the -c flag to your usual startup command.  
`direwolf -c`  

* What is Calibrate Mode?
  * Audio Check: It plays a continuous tone or toggles tones.
  * Level Setting: It helps you adjust your radio's volume and input levels.
  * No Decoding: Direwolf will not decode normal packets while this mode is active.

***

# Initialization
When you first run DigiPi, a form is presented for you to enter customization data shuch as your callsign, rig, interface, etc.

[This page](https://github.com/craigerl/digipi/wiki/DigiPi-Initialization-process) gives details on how the initialization works