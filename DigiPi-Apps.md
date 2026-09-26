This page is intended to collect documentation on the various apps that are included in a DigiPi. Please contribute to this page - write a paragraph describing what an app does. Write a getting started tutorial for an app. Add links to documentation, videos, etc. Editing a Wiki page is not very difficult. Click the Edit button... 

# Here's a list of apps included in the DigiPi:

- Packet Radio Terminal Node Controller
  - KISS Interface (via Wi-Fi or Bluetooth)
  - Use with xastir, yaac, woad, aprsdroid, and any open-standard KISS apps
  - PacketLog - Direwolf log of all packet traffic
- APRS Packet Radio Network Digipeater
  - Repeat packets heard on 144.390 and 144.800(europe)
  - For email, SMS, and other online services...
  - Webchat - Send instant messages over the APRS packet network via your web browser
  - APRS Map/Dashboard - Real-time animated tactical map of local APRS objects and traffic
- APRS Packet Radio network IGate
  - Bridge APRS Network to the Internet for email, sms, and other online services
- Winlink Server
  - Listen for Winlink radio clients requesting to send/recieve email
- Winlink Client
  - PatEmail - Web-based inbox/outbox email interface
  - ARDOP - Sound modem to connect to Winlink Servers around the globe over HF
  - Mercury - High data-rate software modem to connect to Winlink Servers around the globe over HF and FM
  - Supports [WoAD](https://woad.sumusltd.com/) Android app - Connects to DigiPi wirelessly via TNC/KISS Interface (Wi-Fi or Bluetooth)
- AX.25 Networking
  - Radio connected network protocol used for Winlink/node services
  - IP Tunnel - legal Internet IP address on [AMPRnet](https://www.ampr.org/) (44.x.x.x/8 - Reserved for Ham Radio)
- Node Services
  - Run your own Bulletin Board Service (BBS) or messaging service
  - Connect to other nodes via intermediate nodes
- WSJTX - Communicate using FT8 digital text mode. Ultra low signal-to-noise ratio contacts via web-browser/wifi/phone
- SSTV - Slow Scan TV -  Send/receive images via web-browser/wifi/phone
- JS8Call Improved - keyboard to keyboard chatting. Ultra low signal-to-noise ratio keyboard-to-keyboard via web-browser/wifi/phone
- FLDigi - Communicate using legacy HF digital modes, starting with CW, PSK31, RTTY, Contessa, FSQ, Hell, IFKP, MFSK MT63, Olivia, PSK
   QPSK, 8PSK, PSKR, THOR, Throb, WeatherFax
- GPS - view detailed GPS info from satellites
# System tools
- WiFi - configure DigiPi to connect to a local WiFi network
- SysLog - detailed log of the DigiPi system activity
- Audio - set audio levels
- Bluetooth Pairing - Web-based bluetooth pairing for phone/tablet.       
  Use with aprsdroid, radiomail, woad, serial-over-bluetooth TNC
- Shell - access the Linux shell command line while in a browser window
- Screen - mimics the LCD screen within the browser window
- SysInfo - display a page of basic information about your DigiPi

# Pre configured software on DigiPi Rapberry Pi SD card image:
*  APRSd WebChat Server
*  Direwolf sound modem and TNC
*  Direwatch display driver, GPIO TFT, HDMI, and mipi/DSI displays
*  Direwolf Dashboard tactical map
*  LinuxRMS Winlink server
*  Pat web-based winlik email client
*  Web-based mangement interface
*  Bluetooth rfcomm serial port
*  Wifi autohotspot 
*  AX.25 Networking, IP, ax25d services
*  Virtual display driver to use interactive apps via web-browser/wifi/phone
*  WSJTX FT8
*  JS8Call Improved
*  FLDigi 
*  qSSTV
*  Hamlib support, including newest rigs, FTX-1, 7300mkII
*  Linux Node service, netrom, bulletin board, Infocom games
*  Audio driver and mixer settings for audio hats
*  MERCURY modem WinLink OFDM(VARAHF-like) E-Mail transport - Experimental
*  ARDOP modem WinLink E-Mail transpot
*  Rig Control (rigctld) for CAT/audio on USB-connected radios
*  Web-based wifi setup, log viewers, 
*  AX.25 utilities, axcall, LinPac
*  Web-based ssh command prompt
*  BT-Hub Bluetooth pairing/phone management web interface