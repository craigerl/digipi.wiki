# Welcome to the digipi wiki!

DigiPi is an easy-to-use amateur radio data transceiver hotspot for Raspberry
Pi.  All radio data modes are easily accessible over wifi via your phone or web
browser.  Make FT8, JS8Call, APRS and packet modes work like any other mobile
phone app.   Hookup a DigiPi to your rig and instantly have access to radio
SMS, EMail, and texting.   Ultra-light, low-power makes it indispensable for
Summit and Park operations.   Let's make Ham radio relevant in the information
age!  DigiPi implements all the data modes we talk about at [KM6LYW Radio YouTube](https://youtube.com/@KM6LYW) 
channel and is available to [Patrons of the channel](https://patreon.com/KM6LYW)!  A radio license is generally 
required to use DigiPi, please lookup a local Ham Radio club and get licensed today!

# What you need
* a ham radio
* a Raspberry Pi micro computer   (Pi Zero 2 Wireless, Pi3, Pi4, Pi5)
* A USB cable for radios which support cat/rig control and audio over USB OR an interface -- to connect to radio to the Raspberry Pi 
* The latest DigiPi image file burned onto a microSDcard [https://www.patreon.com/cw/KM6LYW](https://www.patreon.com/cw/KM6LYW)
* an optional USB GPS receiver
* an optional LCD display

There are two different DigiPi builds.  A USB-connected build (type A), and
a PTT-circuit build (type B).

## Type A 
[Radio's with USB ports](http://digipi.org/riglist.txt) (ic7300, yaesu991, ic705, Xiegu  etc) are type A,
Just get a Raspberry Pi and a USB cable.

### DigiPi Type A Bill of Materials (USB-connected/hamlib radios)

A Raspberry Pi, ideally a Pi 3A+ or better [Adafruit](https://www.adafruit.com/product/4027), [PiShop](https://www.pishop.us/product/raspberry-pi-3-model-a-plus-512mb-ram/) ($25)
Watch http://rpilocator.com/ during the global supply chain crisis and chip shortage.
Single-core Pi's like the Zero, 3A, 2B are unsupported (3B+, 3A+, Pi4, Pi5 and Zero2W are fine)

USB cable that fits your Pi and radio.  A Zero2W will also require a USB adapter/cable [Amazon $2](https://www.amazon.com/Ksmile%C2%AE-Female-Adapter-SamSung-tablets/dp/B01C6032G0)


## Type B
If your radio doesn't have a USB port (Yaesu FTM400/300/200, dual band rigs,
Baofeng, HT's, Retevis, etc) are type B.  You'll need a radio interface adapter
board for push-to-talk, audio in, audio out and ground.  You'll need to procure
or fabricate a cable for your particular rig which includes these four wires.
DigiRig sells prefabricated cables which can be used with TRRS jacks.


### DigiPi Type B Bill of Materials (dual-band rigs with speaker, mic and ptt)

A Raspberry Pi, ideally a Pi 3A+ or better [Adafruit](https://www.adafruit.com/product/4027), [PiShop](https://www.pishop.us/product/raspberry-pi-3-model-a-plus-512mb-ram/) ($25)
Watch http://rpilocator.com/ during the global supply chain crisis and chip shortage.
Single-core Pi's like the Zero, 3A, 2B are unsupported (3B+, 3A+, Pi4, Pi5 and Zero2W are fine)

#### Radio Interface board, one of: [Radio Interface Hardware](https://github.com/craigerl/digipi/wiki/Radio-Interface-Hardware)
 
* AIOC "All in One Cable" for Baofeng/Kenwood two-prong rigs [temporarilyoffline.com](https://temporarilyoffline.com/DIGIPI), [na6d.com](https://na6d.com/products/aioc-ham-radio-all-in-one-cable) $25
* Masters Communications DRA-Pi-Zero [masterscommunications.com](https://www.masterscommunications.com/products/radio-adapter/dra/drapizero.html) $75
* DigiPi Hat [elekitsorparts.com](https://elekitsorparts.com/product/new-digipi-hat-ham-radio-digi-modes-aprs-ft8-ft4-winlink-from-raspberry-pi-km6lyw-digipi-image/) $40
* DigiRig Mobile (not Lite) with proper cable [digirig.net](https://digirig.net/store/)
* Fe-Pi Audio Z v2  [x] 1 Fe-Pi Sound Card without kit [WB7FHC](https://www.wb7fhc.com/order-nexus-now.html)  ($34) with [N7EBB RIB](http://n7ebb.org/) ($25) and GPIO stacking header [Adafruit](https://www.adafruit.com/product/2223)(best)  [Amazon](https://www.amazon.com/Geekworm-Stacking-Raspberry-Specifications-Extender/dp/B0827THC7R/ref=sr_1_2?dchild=1&keywords=pi+zero+stacking+header&qid=1629238427&sr=8-2)  ($3)

**_This is necessary for all cables! [Ferrite Bead](https://amazon.com/gp/product/B07CWCSNW9) around all the wires between the radio and the audio board  ()_**


### Optional displays for either build

* 5"/7" DSI display (must be 800x480) [Amazon](https://www.amazon.com/dp/B0F1D5LNPD) ($35) (Unsupported on PiZero2W)
* 720p HDMI display 720p or greater resolution 
* 1.3" TFT small screen ST7789 (240x240) PiZero2W TFT display [Adafruit](https://www.adafruit.com/product/4484),  [Amazon](https://amazon.com/gp/product/B08F9XTKGK)  ($14) (Best for Zero2W)
* 3.5" TFT large screen ILI9486 (320x480) display:  [Amazon](https://www.amazon.com/gp/product/B07V9WW96D)  ($25)  (Best TFT)
* 3.5" TFT large screen [MHS35](https://www.lcdwiki.com/MHS-3.5inch_RPi_Display) (320x480) display:  [Amazon](https://www.amazon.com/dp/B0D7VDWBBC)  ($25)
* 2.8" TFT medium screen ILI9341 (240x320) display:  [Adafruit](https://www.adafruit.com/product/2423)  ($45)

_(Do NOT install the factory drivers)_

# Next steps
[Getting Started](https://github.com/craigerl/digipi/wiki/DigiPi-Wiki)
