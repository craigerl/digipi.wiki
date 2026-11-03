The Digipi is designed to be managed with the SSID Digipi. Many users have noticed that with Apple I Phones and Tablets (and perhaps other brands) that one can connect to the SSID but not be able to use local web browsers to manage the Digipi. 
 
# Wi-Fi Country Setting: Global vs US

The Wi-Fi country setting (the "regulatory domain") tells the Raspberry Pi's radios which channels and power levels are legal where it is operating. "Global", shown as `country 00`, is a cautious one-size-fits-all default meant to be legal everywhere. "US" applies the FCC rules.

Set it on the Pi with:

```bash
sudo raspi-config nonint do_wifi_country US
sudo iw reg set US
iw reg get | head -3
```

Expected: `country US: DFS-FCC`.

## What changes with US set

- **Transmit power limits.** The global default caps 2.4 GHz at 20 dBm; the US allows up to 30 dBm. Most radios can't reach 30 dBm (the Pi's onboard chip tops out around 18–20 dBm), so the practical gain is small, but the adapter is no longer held below what it can do.

- **Which channels are used.**
  - 2.4 GHz: the US allows channels 1–11. The global default also lets the radio listen on 12–13, but only passively.
  - 5 GHz: under global, many channels are "passive scan only", so the Pi can join a network there but may be slow to find it, and can't start an access point there. US unlocks the normal US 5 GHz channels.

- **Running an access point (the DigiPi hotspot).** This is the big one for DigiPi. Under the global default, some drivers refuse or restrict hotspot operation on channels where they aren't sure it's legal. With US set, a USB adapter can run the DigiPi hotspot without those limits. Phones and tablets that couldn't reach the hotspot before may connect once the country is set.

- **How quickly the Pi finds networks.** On passive-scan channels the radio has to wait to hear a router's beacon instead of asking for it, so finding and joining networks can be slower.

Once this change is made on the users I Phone or table using a browser with http://digipi.local should give access to the normal Digipi menus and commands. 





