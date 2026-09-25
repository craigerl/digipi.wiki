Info about hardware to connect a DigiPi to a radio

## Digirig
There are two Digirig models: [Digirig Mobile]((https://digirig.net/product/digirig-mobile/) ) and [Digirig Lite](https://digirig.net/product/digirig-lite/). Mobile includes CAT control for rigs that can be remote controlled. Lite is for rigs without CAT, it just provides the audio interface and PTT.   Note that the "lite" version isn't specifically supported on Raspberry Pi, possibly due to power concerns.  Get the "mobile" to be sure.

* [Budget HT article](https://digirig.net/vhf-uhf-digital-modes-with-budget-hts/)

## AIOC

AIOC shows up as two device classes: an audio interface and a serial port. PTT method DTR Port  /dev/ttyACMO

[AIOC details on Github](https://github.com/skuep/AIOC)

Sources: 

* [NA6D](https://na6d.com/)

* [G1LRO](https://g1lro.uk/?p=85l) [Video](https://youtu.be/Ic_y4Mof8ME?si=1biRasgFdQpHi_jJ)

[AIOC firmware update video](https://youtu.be/ptxnvyS-UmM?si=wCDxaoV67XOnkpob)

#### AIOC with Baofeng rigs
Try volume on the radio at almost max, then head into the Audio settings (alsamixer)...
Hit F5, set AIOC Audio In to 70, AIOC Audio In 1 to 70, AIOC Audio Out Volume to 84 and AIOC Audio Out Volume 1 to 84, then "Save Configuration" on the main screen or `sudo alsactrl store` if you are in Shell.

#### Kenwood (Baofeng) Accessory Jack
![alt](https://cdn.discordapp.com/attachments/911719493951164467/1495261040760459314/BMmRJ.png?ex=6aad551c&is=6aac039c&hm=b783e54e04f14b0b79263e460f480b6298ef655d8c7ea31452cd17b7ae97f984&)

The AIOC thingies are super sensitive to RF.  The issue is that most HTs use your body as the counterpoise through the frame.  Unfortunately the aioc couples far better even if you are holding the HT since it is directly grounded to the frame.  Good antenna and lower power tends to help but it's still kind of hit or miss for me and since the whole thing plugs directly into the radio there's no way to get ferrites between the radio and the stm32.  It does help to put ferrites on the USB cable and use one with a right angle connector to prevent induced current in the USB line (ie don't have it parallel to the antenna) but the real issue for me seems to be the combination of a quarter wave whip and no counter.  I can take the same setup that is latching the ptt, throw about a dozen ferrites at the USB cable and make no difference the just unhook the whip and hook it to a roll up j pole and it works great.  Some people have made little extensions to go between the aioc and radio so they could choke it there and seem to have good luck too but I haven't tried that.
I've also noticed it tends to happen less frequently on UHF than vhf

## TOADS board

* [TOADS board](https://temporarilyoffline.com/products/toads-digital-interface)

## DigiPi Hat

* [DigiPi Hat](https://elekitsorparts.com/product/new-digipi-hat-ham-radio-digi-modes-aprs-ft8-ft4-winlink-from-raspberry-pi-km6lyw-digipi-image/)

## FE-PI hat

* [fe-pi audio sound card](https://wb7fhc.com/fe-pi.html)

## Nexus DR-X

* [Nexus DR-X](https://wb7fhc.com/intro.html)

## SignalLink USB
* [SignalLink USB](https://tigertronics.com/slusbmain.htm)