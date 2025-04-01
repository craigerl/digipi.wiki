
## Getting Started

[https://digipi.org](https://digipi.org)

## Initialization

## Usage

## Fun facts and hacks

## Radio and Interface Settings

The following combinations and settings have been reported as successful by DigiPi users which may be helpful as starting points.

### Yaesu FTM-3100R and DigiRig Mobile
* Scott/KE8SAU suggests the following...
* **Radio**: Turn the FTM-3100R speaker volume to 3 o'clock / 75%
* **Alsamixer**: Hit F5, set speaker to -4db, mic to -20db, capture to -9db, 00 AGC, then "Save Configuration" on the main screen or "sudo alsactrl store"

### Tidradio H3 and AIOC
* Scott/KE8SAU suggests the following...
* **Radio**: Turn H3's speaker volume just a little under full
* **Alsamixer**: Hit F5, set AIOC Audio In to 70, AIOC Audio In 1 to 70, AIOC Audio Out Volume to 84 and AIOC Audio Out Volume 1 to 84, then "Save Configuration" on the main screen or "sudo alsactrl store"
* Edit your direwolf.*.conf files to include "ARATE 48000" based on the maker's recommendations
* Note that transmissions through a rubber duck antenna may cause the AIOC to freeze or reset, so an external antenna is strongly recommended by the maker

## Contributions

You guys are much better at documentation than I (KM6LYW) am, so please feel free to contribute early and often!

