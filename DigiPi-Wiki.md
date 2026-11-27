
# Getting Started

Absolutely the best place to start! -> [https://digipi.org](https://digipi.org)

# Making an SDcard for the Raspberry Pi 

The latest DigiPi OS image file is on Patreon at [https://www.patreon.com/cw/KM6LYW](https://www.patreon.com/cw/KM6LYW)

Once you have the DigiPi Operating System image file downloaded, you need to create a bootable microSD card for your Raspberry Pi.  

The OS image is 2GB, so large SD cards are not needed. 16GB cards are inexpensive, and DigiPi is designed to reduce the writes to the microSD card to extend the life of the card.

You can use the Raspberry Pi Imager or Balena Etcher app for this.

You can find the Raspberry Pi Imager here:

[https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/)

And Balena Etcher here:

[https://etcher-docs.balena.io/?&](https://etcher-docs.balena.io/?&)

After you have written the DigiPi image file to the card, insert it into the Raspberry Pi.

## Connecting to the DigiPi

1. Attach the LCD display to the RaspberryPi if you have one.

1. Plug in your USB radio/USB interface hardware to a USB port on the Raspberry Pi.

1. Plug in a USB GPS receiver if you have one.

1. Plug a USB power supply into the Raspberry Pi to power it up. Wait a minute for it to boot up.

Once the device boots, the pi will become a hotspot.  You will need to connect your computer/phone/tablet to the hotspot by choosing digipi in your WiFi list (password is abcdefghij) and then you will be able to access the main Digipi webpage at http://10.0.0.5/  instead of your normal home WiFi Access point/router. If you're in the field, obviously, this will be its address.
Later you can configure it to join a local WiFi LAN.

## Initialization Checklist Template

* When it boots the first time, its WiFi network SSID is 'DigiPi' with passphrase: abcdefghij  
Connect a computer/phone to that network so you can do the initial configuration.
* Browse to 10.0.0.5.  Note that digipi.local may also work, but the raw IP address is reliable.
* Go to the WiFi Setup screen and connect it to your home network (entering home network SSID and password) to make the next steps easier...
```
============================
DigiPi Initialization Screen
============================
Callsign: {yours}
Winlink Password: {yours} (You need a Winlink account where your callsign is the username to use WinLink)
APRS Password: {yours} (this is a hash of your Callsign, so it's no secret - there are webpages to calculate this)
Grid Square: {yours}
Lattitude: {yours}
Longitude: {yours}
GPS Device: ttyACM1
AX.25 Node Pass: abc123
Screen Type: ILI9486 320x480
Enable FLRig: {unchecked}
Large Display: {checked}
Radio Interface: DigiRig Mobile
```

## Troubleshooting the hotspot
If you cannot connect to the hotspot, the WiFi country setting may be wrong.

Try these steps:
You need to access the Raspberry Pi command line. Plug a keyboard into the Pi so you can type commands.
You need to login to the Pi so you can type commands. Password is raspberry

1. Make the SDcard writable

`sudo remount`

2. Check the current setting

`iw reg get | head -3`

  country 00 means the "world" default. This is the setting that causes trouble.
  country US: DFS-FCC means it's already set correctly, and you can stop here.

3. Set the country to US

`sudo raspi-config nonint do_wifi_country US`
`sudo iw reg set US`

  The raspi-config line saves the setting so it survives a reboot.
  The iw reg set line applies it right away, without a reboot.

4. Confirm it took

`iw reg get | head -3`

You should see country US: DFS-FCC.

5. Restart the hotspot so it picks up the new setting (or just reboot):

`sudo nmcli connection down hotspot && sudo nmcli connection up hotspot`

# Usage

Use your browser to do everything on the DigiPi. You enable and disable subsystems on the DigiPi menu by setting on/off sliders. Click on the Blue items to access the feature - a window will open. See [this page](https://github.com/craigerl/digipi/wiki/DigiPi-Apps) for details on the apps.
<img src="https://craiger.org/digipi/index.phone.screenshot.2.png" height="500" alt="screenshot">  

# Fun facts and hacks

The screen on the DigiPi shows what's happening in the DigiPi, but the screen cannot be used to control anything.

## Make DigiPi Services Start at Boot

Newer versions of DigiPi allow you to select a service to automatically start at boot. On older versions, from a shell do: `sudo remount` then edit `/etc/systemd/system/digipi-boot.service` to taste.

## Understanding TNC audio

Very detailed info: [Setting Your TNC's Audio Drive Level](https://www.febo.com/packet/layer-one/transmit.html)

[Video: Packet Radio - It's all about the volume levels](https://www.youtube.com/watch?v=A0A7_TLvxEI)


# Accessing internal info

* Detailed info on DigiPi Internals is on the [DigiPi Internals page](https://github.com/craigerl/digipi/wiki/DigiPi-Internals)
* Local login is user: pi password: raspberry - change this after rebooting and updating the OS. You can get to this via ssh from any device on your local WiFi net or the DigiPi Shell menu item.
* "sudo remount" to make the file system writable
* Be careful installing big additional packages without first expanding the file system using the instructions at https://github.com/KD9YQK/digipi_plus/blob/main/extend_filesystem.md
* If using the ILI9468 display, flip the screen by opening a shell, issuing "sudo remount" and editing digibanner.py and direwatch.py. Change LOWER_RIGHT to UPPER_LEFT
* Adjust Audio levels for your Radio and Interface. See the DigiPi Audio menu item.
* If you run more than one DigiPi at the same time, you may wish to rename one or both after they're initialized.  Go to the Console, then issue `sudo remount`, edit `/etc/hostname` and `/etc/hosts` and run any of the GUI apps like WSJT-X once.  This will fix the `.Xauthority` hash.  Finally reboot and test the changes.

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

### Read-only Filesystem 

If you need to edit something on the file system, you must use the following command:

`sudo remount`

Rebooting the Pi will return the file system to read-only.  The `sudo remount` command changes the SD drive from Read-Only to Read-Write.  When you need to make a change to a file, this command will need to be entered first.  Make sure after all changes have been made to reboot or shutdown the pi via the shutdown buttons and not just pull the plug, there is a possibility of drive corruption if the pi isnt shutdown correctly.  There is no risk of this when in read-only mode, which is default on reboot.

### Make Hotspot use 5G instead of 2.4Ghz Wifi

Note: Pi Zero2W does not have 5G hardware, so this is for 3A+, 3B+, 4B, 5, etc.

* Add Country Code for Wifi
```
sudo remount
sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
country=US   # or FR, DE, GB, etc
```
* Change wifi band
```
sudo nano /etc/NetworkManager/system-connections/hotspot.nmconnection
band=a
```


# Radio and Interface Settings

## Hamlib

Hamlib is software that most Linux apps use to control radios. [Documentation](https://hamlib.sourceforge.net/html/rigctl.1.html)

## Interesting Interface Notes

* **Noise Filters** on cabling can reduce common mode noise.  DigiRig cables come with them, but USB cables between the Pi and audio interfaces like the DigiPi, AIOC, etc. may not.  Wrapping wires in [these](https://www.amazon.com/dp/B07PVKZ9PX?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1) can go a go a long way towards avoiding sound card disconnections when your radio keys up.  You may also have to keep them a few inches away from radio antenna signal paths.
* **Multiple DigiPi Installations**: If you run more than one DigiPi at the same time, you may wish to rename one or both after they're initialized.  Go to the Console, then issue `sudo remount`, edit `/etc/hostname` and `/etc/hosts` and run any of the GUI apps like WSJT-X once.  This will fix the `.Xauthority` hash.  Finally reboot and test the changes.
* **DigiRig Mobile vs. Lite**: The 'Lite' version is pretty much a modified CM108 sound card with PTT.  The 'Mobile' version is similar, but with an additional serial port that provides for CAT control capabilities.  That means that if your radio supports CAT control, get the Mobile.  It not, then the Lite edition should do nicely.  Alternatively modify your own $6 CM108 USB sound card to act like a DigiRig Lite if you don't mind making a project of it, but you'll need a steady soldering hand!

The following combinations and settings have been reported as successful by DigiPi users wishing for good starting points.

## Yaesu FTM-3100R and DigiRig Mobile
* Scott/KE8SAU suggests the following...
* Digirig cable for Yaesu 6-pin mic cable fronts and speaker port backs
* **Radio**: Turn the FTM-3100R speaker volume to 75% (3 o'clock)
* **Alsamixer**: From DigiPi's main menu, select `Audio` to bring up Alsamixer. Hit `F5`, set speaker to -4db, mic to -20db, capture to -9db, 00 AGC.  Exit to the main DigiPi menu then click `Save Configuration`

## Yaesu FTM-400DR and DigiRig Mobile
* Craig_AZ says that the "Digirig Mobile Cable for Yaesu MiniDin10 9600-baud Data and CAT" from Amazon works but audio levels are a bit high by default (perhaps adjust Alsamixer inputs?)
* LeeMcC/KI5YPR also suggests that the Digirig cable for an older Yaesu FT2600M attaches to the 9600 pin on the radio. This attaches to the discriminator, not the audio. The output was higher than Direwolf wants, like 200, so he cut the trace in the Digirig to reduce gain by 20db, and now it reports around 25 for most APRS stations.  See DigiRig's online documentation for additional info

## Icom IC-705
* Craig/KM6LYW suggests the following...
* **Radio**: Disable noise reduction, notch, and noise blanker [Function] key; use FM-D; double check Setup->Connectors, USB using "AF" (audio frequency)

## Icom IC-7000 and DigiRig Mobile
* DigiPi Initialization, Radio Interface: DigiRig Mobile: _DigiPi does not properly configure rigctld for IC-7000_
* In the radio's Set Mode: OTH, set CI-V Baud Rate 19200, CI-V Address 70h and CI-V Transceive OFF
* `sudo nano /etc/systemd/system/rigctld.service` Update the ExecStart= line to:  
`ExecStart=/usr/bin/rigctld -m 3060 -r /dev/ttyUSB0 -s 19200 -C serial_handshake=None -C rts_state=OFF -C dtr_state=OFF`  
Save the file. (3060 is the Hamlib radio profile number for IC-7000, CAT is used for PTT, not RTS). 
* Reload and restart the service:  
`sudo systemctl daemon-reload`   
`sudo systemctl start rigctld`
* Testing rigctl from the command line:
`rigctl -m 2`
  * You get a Rig command: prompt
  * commands are:
    * f returns current radio freq
    * F 144390000 set radio freq
    * T 1 engage PTT
    * T 0 release PTT
    * q exit
* If those tests work, you have properly configured rigctld

## Icom IC-7300
Has a built-in USB sound card. Use a quality USB cable with ferrite beads. IC-7300 Data Mod must be set to USB, not Accessory. In direwolf, I believe PTT has to be set to RIG rig 3073

Although the initialization suggests a CI-V baudrate of 19200, it works better to set it to 115200, as this is the default rate for most of the software packages.

qSSTV will work adequately if (in Options/Configuration/CAT) Hamlib is enabled, and the radio chosen is `2 Hamlib,NET rigctl`, with the appropriate USB address (usually ttyUSB0). PTT control via CAT (data port).  Add some frequencies in and you are up and away.  Probably works for other rigs too.

Another useful trick is to edit the shell files to add a rigctl line to setup for APRS. e.g. in direwolf.tnc300b.sh

`rigctl -m 3073 -r /dev/ttyUSB0 M USB -1 F 10147600`

just before direwolf runs.  Also works to setup VHF APRS on the IC-7000 in direwolf.tnc.sh to set FM, repeater tone and offsets off. e.g.

`rigctl -r /dev/ttyUSB0 -m 3060 F 145175000 M FM 0 R 0 U TONE 0`

## Xiego G90 and DigiRig Mobile
* Bob/KD9YQK suggests the following...
* **WSJT-X/JS8Call/flrig**: On the Transceiver tab, select your serial card. Baud is 19200. Select 1 stop bit.  Uncheck Echo, RTS/DTS, and the 2 12v boxes.  2 retries, 2 timeout, 2 CMDs, 200 poll, 0 byte interval. On the PTT Tab, Select CAT, Data/Pkt, and Fake it.  If you use flrig, then in js8call, wsjtx, qsstv, etc. select FLrig as the rig

## Yaesu FT-991
Craig/KM6LYW suggests the following...

* 028 GPS/232C SELECT   RS232C
* 029 232C RATE         38400bps
* 031 CAT RATE          38400bps
* 038 MIC SCAN RESUME    PAUSE
* 062 DATA MODE          OTHERS
* 064 OTHER DISP (SSB)   1500Hz
* 065 OTHER SHIFT (SSB)  1500Hz
* 066 DATA LCUT FREQ     OFF
* 068 DATA HCUT FREQ     OFF
* 072 DATA PORT SELECT   USB
* 073 DATA OUT LEVEL     50
* 075 FM OUT LEVEL       100
* 077 FM PKT PORT SELECT USB
* 078 FM PKT TX GAIN     4

Here's a great video that more fully explains the process: https://www.youtube.com/watch?v=MwygYBBgCcw&t=1129s

## Yaesu FT-857D and DigiRig Mobile
* Scott/KE8SAU suggests the following...
* **Radio**: The 857 is capable of CAT control, so be sure to set the radio up for digital modes.  WC0O has a good video on this at https://www.youtube.com/watch?v=zVUVYwo0Eh0
* **WSJT-X/JS8Call/flrig**: On the Transceiver tab, select FT-857D and your serial card. Baud must match the radio (I set all mine to 9600). Select 1 stop bit, no parity and uncheck flow control and power up line boxes.  On the PTT Tab, Select CAT, Data/Pkt, and Fake it.  If you use flrig, then in js8call, wsjtx, qsstv, etc. select FLrig as the rig
* **Direwolf**: Use this to override PTT control in your direwolf.*.conf files: `PTT RIG 1022 {your serial port}`
* Minitechnicus shares that the FT-857/FT-817 also works like a charm with DRA HAT. You need a cable (mini DIN 6) and everything works out of the box. Initialize will add the HAT automatically where you need. Bonus: the same cable and DRA HAT will work w/o any configuration change with Kenwood TM-V71/ICOM 208H/Alinco 135.

## Yaesu FT-817/818 and DigiRig Mobile
* K9BDH suggests the following...
* **Radio**: The 817 is capable of CAT control, so be sure to set the radio up for digital modes.  KM1NDY describes how at https://km1ndy.com/yaesu-818-digital-modes-wsjt-x-digirig-setup/
* **WSJT-X/JS8Call/flrig**: On the Transceiver tab, select FT-817 or 818 and your serial card. Baud must match the radio (38400 if you follow KM1NDY's guide). Select Default stop bit, Default handshake.  On the PTT Tab, Select RTS, Data/Pkt, and Fake it.  If you use flrig, then in js8call, wsjtx, qsstv, etc. select FLrig as the rig
* **Direwolf**: Use this to override PTT control in your direwolf.*.conf files: `PTT RIG 1020 {your serial port}`
* Minitechnicus shares that the FT-857/FT-817 also works like a charm with DRA HAT. You need a cable (mini DIN 6) and everything works out of the box. Initialize will add the HAT automatically where you need. Bonus: the same cable and DRA HAT will work w/o any configuration change with Kenwood TM-V71/ICOM 208H/Alinco 135.

## Yaesu FT-817 alternative info
* Using a DigiRig Mobile, unable to change frequencies in Pat nor use qSSTV.  This rig uses serial RTS for PTT which DigiPi uses, but it also does hamlib/cat commands on the serial port.
* Edit /etc/systemd/system/rigctld.service
* ExecStart=/usr/bin/rigctld -m 1020 -r /dev/ttyUSB0 -s 38400 -P RTS

## General HT aka Handy-Talkie Tips
* HT operation with DigiPi isn't optimal, but can be made to work with adjusted expectations
* Strongly consider an AIOC (All In One Cable) and a separate antenna, because rubber ducks can freeze up the AIOC through its vertical USB cable.  Install ferrite chokes on USB cables. In WSJT-X and JS8Call, select the "plughw" entry for the AIOC.
* DigiRig interfaces also work - they cost a little more but can be reused for other radios with the appropriate cables
* VOX is strongly discouraged due to slow triggering of PTT
* UV5R style radios are touch-and-go.  Some work and some don't due to poor receiver audio quality.  You're better off working with a beefier Yaesu, Icom, Kenwood, AnyTone, Tidradio, etc.  Just recognize that cheaper HTs will always have lesser receiver quality than the primo stuff, and that can really affect your digital receive performance
* You'll want to disable squelch, turn off roger beeps and tweak settings to remove the squelch tail

## Tidradio H3/H8 and AIOC
* Scott/KE8SAU suggests the following...
* **Radio**: Turn the radio's speaker volume just a little under full and turn off squelch
* **Alsamixer**: From DigiPi's main menu, select `Audio` to bring up Alsamixer. Hit `F5`, set `AIOC Audio In` to 70, `AIOC Audio In 1` to 70, `AIOC Audio Out Volume` to 84 and `AIOC Audio Out Volume 1` to 84, then exit back to the main menu and click `Save Configuration`
* Edit your `direwolf.*.conf` files to include `ARATE 48000`
* In WSJT-X and JS8Call, select the "plughw" entry for the AIOC
* Note that transmissions through a rubber duck antenna may cause the AIOC to freeze or reset, so an external antenna is strongly recommended

## Yaesu FT-710 (and possibly FTDX10)

The FT710 transmit crackles/pops with a Raspberry Pi when using 48000 audio sample rates.  So, everything needs to be forced to use 44100. 
To switch your DigiPi to 44100, click *Shell* on the DigiPi home page, login:pi, password:raspberry  and Make the following edits to the files on your DigiPi from the command line:

```
sudo remount

sudo nano /usr/share/alsa/alsa.conf
""""""""""""""""""""""""""""""""""""
defaults.pcm.dmix.rate 44100            
""""""""""""""""""""""""""""""""""""

nano ~/.asoundrc
""""""""""""""""""""""""""""""""""""
pcm.ARDOP {
   type plug
   slave.pcm "dmix"
}

# force 44100
pcm.!default {
type rate
slave {
       pcm "plughw:0,0"
       rate 44100
      }
}
""""""""""""""""""""""""""""""""""""

nano direwolf.tnc300b.conf
"""""""""""""""""""""""""""""""""""""""
#PTT RIG RIGNUMBER DEVICEFILE 38400      ## append 38400, to this line
"""""""""""""""""""""""""""""""""""""""

nano ardop.sh   
"""""""""""""""""""""""""""""""""""""""""""""""""""""
cd /tmp && /usr/local/bin/piardopc 8515 default ARDOP
"""""""""""""""""""""""""""""""""""""""""""""""""""""
```


# Unsuitable Hardware
* **Radioditty DB20G/UV** aka **AnyTone AT-779UV** - Bob/KD9YQK determined there is no dedicated PTT pin in the Mic connection. VOX is undesirable.  You'd probably have to solder directly into the microphone so that a letter A was sent to the radio to trigger PTT.
* **IQaudio Codec Zero** boards have been problematic according to some users.  It's worth a try if you already own one, but the others listed on digipi.org are recommended for new builds
* **Baofeng UV-5R** style radios are touch-and-go. Some work and some don't due to poor receiver audio quality. You're better off working with a beefier Yaesu, Icom, Kenwood, AnyTone, Tidradio, etc. Just recognize that cheaper HTs will always have lesser receiver quality than the primo stuff, and that can really affect your digital receive performance

# Display Screen Compatibility

DigiPi supports several (optional) display screens.  Note that not all suppliers are equal, i.e. they don't all work, especially the ones outside the Americas.  The following have been confirmed to work - please add to the list, especially from international suppliers.
* 1.3" small screen ST7789 (240x240) PiZero2W TFT display [Adafruit](https://www.adafruit.com/product/4484) and [Amazon](https://amazon.com/gp/product/B08F9XTKGK)  ($15)
* 2.8" medium screen ILI9341 (240x320) touch display:  [Adafruit](https://www.adafruit.com/product/2423)  ($45)
* 3.5" large screen ILI9486 (320x480) display:  [Amazon](https://www.amazon.com/gp/product/B07V9WW96D)  ($25)

# WiFi wont connect, Spectrum routers
It's still not clear why, but some Spectrum wifi/router environments will not work with Pi/DigiPi, this article may help,
https://unix.stackexchange.com/questions/420640/unable-to-connect-to-any-wifi-with-networkmanager-due-to-error-secrets-were-req

Additionally appending this to /etc/NetworkManager/NetworkManager.conf may help
```
[device]
wifi.scan-rand-mac-address=no
```

Spectrum manages their WiFi access points. The SSID (network name) for both 5 GHz and 2.4GHz are the same. Spectrum won't let you name the 2.4 GHz network to something unique so your 2.4 GHz only devices like DigiPi (or m1ke) can properly find and connect. Spectrum's solution is to call support and they will turn off the 5 GHz side for 30 minutes so you can connect. Still a bad idea since their router tries to steer the devices back to 5 GHz once the 30 minutes expires. 

# Web Browser support
**Tested / Working**
* ipadOS / Safari 18.1.1
* ipadOS / Safari 18.0.1
* ipadOS / Safari 18.4.1
* ipadOS / Brave 1.73.97
* Ubuntu / Brave 1.74.51
* Ubuntu / Firefox 137.0
* MacOS / Safari 18.3.1
* MacOS / Brave 1.75.181
* MacOS / Chrome Browser 153.0.8010.36
* Android / Brave 1.62.123
* Android / Brave 1.68.128
* Amazon / Silk Browser 134.3.25.6998.207.10 
* Windows / Chrome Browser 152.0.7977.84

**Unsupported / Broken**
* x
* x
* x

** Note: Safari Browser on/off sliders don't "slide" when clicked, click and wait three seconds for them to move and turn green.

# Supplemental Projects

* Thanks to Scott for building a DigiPi/WeeWx weather station:
https://github.com/sonoaltercocker/Scott-weewx-aprs/blob/master/Aug%205%20Markdown%20Augmenting%20a%20DigiPi%20build%20with%20WeeWx%20and%20Ecowitt%20Weather%20Station%20WBGT%20measurements_04-08-2026_03%3A18%3A11.md

* [INA226 Battery Monitor](https://github.com/craigerl/digipi/wiki/INA226-Battery-Monitor) – monitor battery voltage, current and charge level, with automatic safe shutdown and optional APRS telemetry. Scripts: https://github.com/sonoaltercocker/Scott-weewx-aprs/tree/main/ina226

* [Automatic GPS position updates](https://github.com/craigerl/digipi/wiki/Adjusting-GPS-after-initialization): updates DigiPi's and WeeWX's position from a GPS at every boot, for stations that move. Scott Sheppard, KJ4ZZB

* [Power System Check](https://github.com/craigerl/digipi/wiki/Power-System-Check): one-command check that a battery or solar station's power system is working, for new deployments and after any power change. Scott Sheppard, KJ4ZZB

# Contributing


You guys are much better at documentation than I (KM6LYW) am, so please feel free to contribute early and often!

