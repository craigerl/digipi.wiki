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
* digibanner.py  
* digibuttons.py  
* direwatch.py  
* ILI9486.py   
* MHS35.py  
* temp.py