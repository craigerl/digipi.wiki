### Go into shell:

login

### Run these commands:

`sudo remount`  
`mkdir -p "$HOME/digipi-backups"`  
`nano ~/backup-digipi.sh`

### Copy the following and paste it into nano:

`#!/bin/bash`  
`set -euo pipefail`  
`BACKUP="$HOME/digipi-backups/digipi-backup-$(date +%Y%m%d-%H%M%S).tar.gz"`  
`HOME_DIR="$HOME"`  

`PATHS=(`
    `"$HOME_DIR/config"`
    `"$HOME_DIR/local"`
    `"$HOME_DIR/localize.env"`
    `"$HOME_DIR/fldigi"`
    `"$HOME_DIR/flrig"`
    `"$HOME_DIR/.config"`
    `"$HOME_DIR/.local/share/pat"`
    `"$HOME_DIR/.wl2k"`
    `"$HOME_DIR/.fldigi"`
    `"$HOME_DIR/.flrig"`
    `"$HOME_DIR/.pat"`
    `"$HOME_DIR/.ssh"`
    `/etc/ax25`
    `/etc/systemd/system`
    `/etc/default`
    `/etc/udev/rules.d`
    `/etc/NetworkManager/system-connections`
    `/etc/wpa_supplicant`
    `/usr/local/etc/rmsgw`
    `/usr/local/bin`
    `/var/lib/ax25`
`)`

`# Include customized Dire Wolf files`  
`shopt -s nullglob`  
`for f in "$HOME_DIR"/direwolf*.conf; do`  
 `   PATHS+=("$f")`  
`done`

`# Include only locations that exist`  
`EXISTING=()`  
`for p in "${PATHS[@]}"; do`  
`   if [ -e "$p" ]; then`  
`      EXISTING+=("${p#/}")`  
`   fi`  
`done`  

`echo "Creating backup..."`  
`sudo tar -czpf "$BACKUP" -C / "${EXISTING[@]}"`  
`sudo chown "$(id -u):$(id -g)" "$BACKUP"`  
`echo "Backup complete: $BACKUP"`  
`ls -lh "$BACKUP"`

**Save and close the file.**

### Then run:

`chmod +x ~/backup-digipi.sh`  
`~/backup-digipi.sh`

Your backup will be stored in /home/pi/digipi-backups/.  You can then shutdown the DigiPi, put the sd card into your computer, and save them to another computer.

I would probably first make an image of the sd card and save it on my computer so I could do a full backup.  It might be possible here to then copy some settings back over to the new installation, but the with the way features are added it'll probably never be fool-proof.