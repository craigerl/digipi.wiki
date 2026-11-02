Add a second WiFi adapter. USB AX3000 adapter and MIMO puck antenna. 
Increases WiFi range.

<head></head><blockquote type="cite" style="caret-color: rgb(255, 255, 255); color: rgb(255, 255, 255); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-tap-highlight-color: rgba(26, 26, 26, 0.3); -webkit-text-size-adjust: auto; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid; font-family: UICTFontTextStyleTallBody; font-size: 17px;"><div dir="ltr"><div><h1 dir="ltr">DigiPi Dual-Radio Wi-Fi Setup</h1><p dir="ltr" style="font-size: medium;"><strong>USB AX3000 adapter + MIMO puck antenna for the DigiPi hotspot, onboard Wi-Fi kept for the home network</strong></p><div dir="ltr" style="font-size: medium;">
Radio | Interface | Driver | Role
-- | -- | -- | --
Onboard Pi 3B+ Wi-Fi | wlan0 | brcmfmac | Client on home Wi-Fi (e.g. 192.168.1.224) for SSH and internet
USB AX3000 adapter + ANT-132-S02 puck | wlan1 | mt7921u (MediaTek MT7921AU, USB ID 0e8d:7961) | DigiPi hotspot, 10.0.0.5/24, 2.4 GHz, serves the weather network (GW1200 at 10.0.0.6)

</div><p dir="ltr" style="font-size: medium;">At home both run at once. In the field, home Wi-Fi is simply absent and the hotspot keeps running.</p><p dir="ltr" style="font-size: medium;">Tested on: Raspberry Pi 3B+, DigiPi on Raspberry Pi OS Trixie.</p><hr style="font-size: medium;"><h2 dir="ltr">Important DigiPi rules (read first)</h2><ol dir="ltr" class="MailOutline" style="font-size: medium;"><li><strong>The SD card is read-only.</strong> Run <code dir="ltr">sudo remount</code> before changing anything, and <code dir="ltr">sudo reboot</code> when finished to return to read-only. Do not leave it writable across a power loss.</li><li><strong>Do not use <code dir="ltr">nmcli connection modify</code> on DigiPi.</strong> NetworkManager starts while the card is read-only and keeps that view even after <code dir="ltr">sudo remount</code>, so <code dir="ltr">nmcli modify</code> fails with <em>"Read-only file system"</em>. Edit the <code dir="ltr">.nmconnection</code>files directly with <code dir="ltr">sudo sed</code>, then run <code dir="ltr">sudo nmcli connection reload</code>.</li><li><strong>Use <code dir="ltr">sudo</code> to read NetworkManager files.</strong> <code dir="ltr">/etc/NetworkManager/system-connections/</code> and <code dir="ltr">/var/lib/NetworkManager/</code> are root-only. Wildcards such as <code dir="ltr">sudo ls /var/lib/NetworkManager/dnsmasq-*</code>fail because your shell expands the <code dir="ltr">*</code> before <code dir="ltr">sudo</code> runs; list the folder instead (<code dir="ltr">sudo ls -l /var/lib/NetworkManager/</code>).</li><li><strong>Do not add <code dir="ltr">dtoverlay=disable-wifi</code>.</strong> The onboard radio is needed for the home network.</li></ol><hr style="font-size: medium;"><h2 dir="ltr">0. Hardware</h2><ol dir="ltr" class="MailOutline" style="font-size: medium;"><li>Connect the puck's RP-SMA lead(s) to the USB adapter. Use both leads if the adapter has two antenna ports (2×2 MIMO).</li><li>Plug the adapter into a Pi USB port. It can draw significant current when transmitting, so use a solid 5 V / 2.5 A supply or a powered USB hub; budget an extra 2–3 W on battery/solar systems.</li><li>Mount the puck high and clear of metal. Placement matters as much as gain.</li></ol><hr style="font-size: medium;"><h2 dir="ltr">1. Connect, make writable, back up</h2><p dir="ltr" style="font-size: medium;">From the Mac, join the <strong>DigiPi</strong> network (or use the home network) and SSH in. See section 9 for the Mac SSH config.</p><p dir="ltr" style="font-size: medium;">On the Pi:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">remount</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">tar</span> <span style="color: rgb(0, 128, 0);">czf</span> <span style="color: rgb(0, 128, 0);">/tmp/net-backup-</span><span style="color: rgb(43, 48, 59);">$(</span><span style="color: rgb(0, 81, 194);">date</span> <span style="color: rgb(0, 128, 0);">+%F</span><span style="color: rgb(43, 48, 59);">)</span><span style="color: rgb(0, 128, 0);">.tar.gz</span> <span style="color: rgb(0, 128, 0);">/etc/NetworkManager/system-connections</span> <span style="color: rgb(0, 128, 0);">/boot/firmware/config.txt</span> <span style="color: rgb(0, 128, 0);">/etc/rc.local</span> <span style="color: rgb(0, 128, 0);">/etc/chrony</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">In a second Terminal window on the Mac:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">scp</span> <span style="color: rgb(0, 128, 0);">'digipi-field:/tmp/net-backup-*.tar.gz'</span> <span style="color: rgb(0, 128, 0);">~/</span>
<span style="color: rgb(0, 81, 194);">ls</span> <span style="color: rgb(0, 128, 0);">-l</span> <span style="color: rgb(0, 128, 0);">~/net-backup-</span><span style="color: rgb(129, 0, 194);">*</span><span style="color: rgb(0, 128, 0);">.tar.gz</span></code></pre></div></div><hr style="font-size: medium;"><h2 dir="ltr">2. Identify the radios and record MAC addresses</h2><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">lsusb</span> | <span style="color: rgb(0, 81, 194);">grep</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">0e8d</span>
<span style="color: rgb(129, 0, 194);">for</span> i <span style="color: rgb(129, 0, 194);">in</span> <span style="color: rgb(0, 128, 0);">wlan0</span> <span style="color: rgb(0, 128, 0);">wlan1</span><span style="color: rgb(43, 48, 59);">;</span> <span style="color: rgb(129, 0, 194);">do</span> <span style="color: rgb(0, 81, 194);">echo</span> <span style="color: rgb(0, 128, 0);">"</span><span style="color: rgb(179, 74, 0);">$i</span><span style="color: rgb(0, 128, 0);">  </span><span style="color: rgb(43, 48, 59);">$(</span><span style="color: rgb(0, 81, 194);">basename</span><span style="color: rgb(0, 128, 0);"> </span><span style="color: rgb(43, 48, 59);">$(</span><span style="color: rgb(0, 81, 194);">readlink</span><span style="color: rgb(0, 128, 0);"> /sys/class/net/</span><span style="color: rgb(179, 74, 0);">$i</span><span style="color: rgb(0, 128, 0);">/device/driver</span><span style="color: rgb(43, 48, 59);">))</span><span style="color: rgb(0, 128, 0);">  </span><span style="color: rgb(43, 48, 59);">$(</span><span style="color: rgb(0, 81, 194);">cat</span><span style="color: rgb(0, 128, 0);"> /sys/class/net/</span><span style="color: rgb(179, 74, 0);">$i</span><span style="color: rgb(0, 128, 0);">/address</span><span style="color: rgb(43, 48, 59);">)</span><span style="color: rgb(0, 128, 0);">"</span><span style="color: rgb(43, 48, 59);">;</span> <span style="color: rgb(129, 0, 194);">done</span>
<span style="color: rgb(0, 81, 194);">iw</span> <span style="color: rgb(0, 128, 0);">list</span> | <span style="color: rgb(0, 81, 194);">grep</span> <span style="color: rgb(0, 128, 0);">-E</span> <span style="color: rgb(0, 128, 0);">"^Wiphy|^[[:space:]]+\* AP$"</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Expected:</p><ul dir="ltr" class="MailOutline" style="font-size: medium;"><li><code dir="ltr">lsusb</code> shows <code dir="ltr">0e8d:7961 MediaTek Inc.</code></li><li><code dir="ltr">brcmfmac</code> = onboard radio (MAC usually starts <code dir="ltr">b8:27:eb</code>), <code dir="ltr">mt7921u</code> = USB adapter</li><li>Both phys list <code dir="ltr">* AP</code></li></ul><p dir="ltr" style="font-size: medium;">Record both MACs, <strong>in uppercase</strong>, for the next steps:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);">ONBOARD_MAC=<span style="color: rgb(0, 128, 0);">B8:27:EB:xx:xx:xx</span>    <span style="color: rgb(110, 118, 135);"># brcmfmac radio</span>
USB_MAC=<span style="color: rgb(0, 128, 0);">90:DE:80:xx:xx:xx</span>        <span style="color: rgb(110, 118, 135);"># mt7921u adapter</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">(Type these two lines at the prompt with your real values; later commands use them. If you log out, set them again.)</p><hr style="font-size: medium;"><h2 dir="ltr">3. Set the Wi-Fi country</h2><p dir="ltr" style="font-size: medium;">The default "world" domain (<code dir="ltr">country 00</code>) limits power and channels.</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">raspi-config</span> <span style="color: rgb(0, 128, 0);">nonint</span> <span style="color: rgb(0, 128, 0);">do_wifi_country</span> <span style="color: rgb(0, 128, 0);">US</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">iw</span> <span style="color: rgb(0, 128, 0);">reg</span> <span style="color: rgb(0, 128, 0);">set</span> <span style="color: rgb(0, 128, 0);">US</span>
<span style="color: rgb(0, 81, 194);">iw</span> <span style="color: rgb(0, 128, 0);">reg</span> <span style="color: rgb(0, 128, 0);">get</span> | <span style="color: rgb(0, 81, 194);">head</span> <span style="color: rgb(0, 128, 0);">-3</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Expected: <code dir="ltr">country US: DFS-FCC</code>.</p><hr style="font-size: medium;"><h2 dir="ltr">4. Lease file in RAM for the hotspot on wlan1</h2><p dir="ltr" style="font-size: medium;">DigiPi already redirects the wlan0 lease file to <code dir="ltr">/run</code> (RAM). Add the same for wlan1, because NetworkManager's dnsmasq can't write to the read-only card.</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">ln</span> <span style="color: rgb(0, 128, 0);">-sf</span> <span style="color: rgb(0, 128, 0);">/run/dnsmasq-wlan1.leases</span> <span style="color: rgb(0, 128, 0);">/var/lib/NetworkManager/dnsmasq-wlan1.leases</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">touch</span> <span style="color: rgb(0, 128, 0);">/run/dnsmasq-wlan1.leases</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'s|^  touch /run/dnsmasq-wlan0.leases$|&amp;\n  touch /run/dnsmasq-wlan1.leases|'</span> <span style="color: rgb(0, 128, 0);">/etc/rc.local</span>
<span style="color: rgb(0, 81, 194);">grep</span> <span style="color: rgb(0, 128, 0);">-n</span> <span style="color: rgb(0, 128, 0);">"dnsmasq-wlan"</span> <span style="color: rgb(0, 128, 0);">/etc/rc.local</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">ls</span> <span style="color: rgb(0, 128, 0);">-l</span> <span style="color: rgb(0, 128, 0);">/var/lib/NetworkManager/</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Expected:</p><ul dir="ltr" class="MailOutline" style="font-size: medium;"><li><code dir="ltr">rc.local</code> shows both <code dir="ltr">touch /run/dnsmasq-wlan0.leases</code> and <code dir="ltr">touch /run/dnsmasq-wlan1.leases</code></li><li>Both <code dir="ltr">dnsmasq-wlan0.leases</code> and <code dir="ltr">dnsmasq-wlan1.leases</code> are symlinks to <code dir="ltr">/run/...</code></li></ul><p dir="ltr" style="font-size: medium;">If the wlan0 symlink or <code dir="ltr">touch</code> line is missing on your image, create it the same way.</p><hr style="font-size: medium;"><h2 dir="ltr">5. Move the hotspot to the USB adapter</h2><p dir="ltr" style="font-size: medium;">The stock DigiPi hotspot profile is tied to <code dir="ltr">wlan0</code> and has <code dir="ltr">autoconnect=false</code> (DigiPi's <code dir="ltr">autohotspot.service</code>normally starts it). Tie it to the USB adapter's MAC and let NetworkManager start it at every boot.</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);">F=<span style="color: rgb(0, 128, 0);">/etc/NetworkManager/system-connections/hotspot.nmconnection</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'/^interface-name=/d'</span> <span style="color: rgb(179, 74, 0);">$F</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'/^mac-address=/d'</span> <span style="color: rgb(179, 74, 0);">$F</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">"/^\[wifi\]</span><span style="color: rgb(0, 128, 128);">\$</span><span style="color: rgb(0, 128, 0);">/a mac-address=</span><span style="color: rgb(179, 74, 0);">$USB_MAC</span><span style="color: rgb(0, 128, 0);">"</span> <span style="color: rgb(179, 74, 0);">$F</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'s/^autoconnect=false$/autoconnect=true/'</span> <span style="color: rgb(179, 74, 0);">$F</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">'s/^psk=.*/psk=xxxx/'</span> <span style="color: rgb(179, 74, 0);">$F</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Check the printed file (password masked):</p><ul dir="ltr" class="MailOutline" style="font-size: medium;"><li>No <code dir="ltr">interface-name=</code> line</li><li><code dir="ltr">[wifi]</code> contains <code dir="ltr">mac-address=&lt;USB_MAC&gt;</code>, <code dir="ltr">band=bg</code>, <code dir="ltr">mode=ap</code>, <code dir="ltr">ssid=DigiPi</code></li><li><code dir="ltr">autoconnect=true</code></li><li><code dir="ltr">[ipv4]</code> has <code dir="ltr">address1=10.0.0.5/24</code> and <code dir="ltr">method=shared</code></li></ul><p dir="ltr" style="font-size: medium;"><code dir="ltr">band=bg</code> (2.4 GHz) is required: the GW1200 is 2.4 GHz only, and 2.4 GHz gives the best range.</p><p dir="ltr" style="font-size: medium;">Change the hotspot password if it is still the default or a weak one:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'s|^psk=.*|psk=NEW-HOTSPOT-PASSWORD|'</span> <span style="color: rgb(179, 74, 0);">$F</span></code></pre></div></div><hr style="font-size: medium;"><h2 dir="ltr">6. Set up the home Wi-Fi client on the onboard radio</h2><p dir="ltr" style="font-size: medium;">The stock <code dir="ltr">wlan0.nmconnection</code> may have an <strong>empty <code dir="ltr">ssid=</code> line</strong>. NetworkManager silently ignores such a profile (it won't appear in <code dir="ltr">nmcli connection show</code>).</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);">W=<span style="color: rgb(0, 128, 0);">/etc/NetworkManager/system-connections/wlan0.nmconnection</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">'s/^psk=.*/psk=xxxx/'</span> <span style="color: rgb(179, 74, 0);">$W</span> | <span style="color: rgb(0, 81, 194);">cat</span> <span style="color: rgb(0, 128, 0);">-A</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Look for an empty <code dir="ltr">ssid=</code> or <code dir="ltr">psk=</code>, and for <code dir="ltr">^M</code> at line ends (Windows line endings; remove with <code dir="ltr">sudo sed -i 's/\r$//' $W</code>).</p><p dir="ltr" style="font-size: medium;">Fix and pin it to the onboard radio (replace the SSID and password with yours; keep the single quotes):</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'s|^ssid=.*|ssid=YOUR-HOME-SSID|'</span> <span style="color: rgb(179, 74, 0);">$W</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'s|^psk=.*|psk=YOUR-HOME-PASSWORD|'</span> <span style="color: rgb(179, 74, 0);">$W</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'/^interface-name=/d'</span> <span style="color: rgb(179, 74, 0);">$W</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'/^mac-address=/d'</span> <span style="color: rgb(179, 74, 0);">$W</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">"/^\[wifi\]</span><span style="color: rgb(0, 128, 128);">\$</span><span style="color: rgb(0, 128, 0);">/a mac-address=</span><span style="color: rgb(179, 74, 0);">$ONBOARD_MAC</span><span style="color: rgb(0, 128, 0);">"</span> <span style="color: rgb(179, 74, 0);">$W</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">'s/^psk=.*/psk=xxxx/'</span> <span style="color: rgb(179, 74, 0);">$W</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">If the SSID or password contains <code dir="ltr">|</code>, <code dir="ltr">&amp;</code> or <code dir="ltr">\</code>, put a <code dir="ltr">\</code> before each of those characters in the command.</p><p dir="ltr" style="font-size: medium;">If the file doesn't exist at all, create it (<code dir="ltr">sudo nano $W</code>), then <code dir="ltr">sudo chmod 600 $W</code>:</p><div role="group" aria-label="ini code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>ini</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-ini" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(43, 48, 59);">[</span>connection<span style="color: rgb(43, 48, 59);">]</span>
<span style="color: rgb(129, 0, 194);">id</span><span style="color: rgb(43, 48, 59);">=</span>wlan0
<span style="color: rgb(129, 0, 194);">type</span><span style="color: rgb(43, 48, 59);">=</span>wifi
<span style="color: rgb(129, 0, 194);">autoconnect</span><span style="color: rgb(43, 48, 59);">=</span>true
<span style="color: rgb(129, 0, 194);">autoconnect-retries</span><span style="color: rgb(43, 48, 59);">=</span>0

<span style="color: rgb(43, 48, 59);">[</span>wifi<span style="color: rgb(43, 48, 59);">]</span>
<span style="color: rgb(129, 0, 194);">mac-address</span><span style="color: rgb(43, 48, 59);">=</span>B8:27:EB:xx:xx:xx
<span style="color: rgb(129, 0, 194);">mode</span><span style="color: rgb(43, 48, 59);">=</span>infrastructure
<span style="color: rgb(129, 0, 194);">ssid</span><span style="color: rgb(43, 48, 59);">=</span>YOUR-HOME-SSID

<span style="color: rgb(43, 48, 59);">[</span>wifi-security<span style="color: rgb(43, 48, 59);">]</span>
<span style="color: rgb(129, 0, 194);">auth-alg</span><span style="color: rgb(43, 48, 59);">=</span>open
<span style="color: rgb(129, 0, 194);">key-mgmt</span><span style="color: rgb(43, 48, 59);">=</span>wpa-psk
<span style="color: rgb(129, 0, 194);">psk</span><span style="color: rgb(43, 48, 59);">=</span>YOUR-HOME-PASSWORD

<span style="color: rgb(43, 48, 59);">[</span>ipv4<span style="color: rgb(43, 48, 59);">]</span>
<span style="color: rgb(129, 0, 194);">method</span><span style="color: rgb(43, 48, 59);">=</span>auto

<span style="color: rgb(43, 48, 59);">[</span>ipv6<span style="color: rgb(43, 48, 59);">]</span>
<span style="color: rgb(129, 0, 194);">method</span><span style="color: rgb(43, 48, 59);">=</span>auto</code></pre></div></div><p dir="ltr" style="font-size: medium;">(A <code dir="ltr">uuid=</code> line is optional; NetworkManager generates one if absent.)</p><hr style="font-size: medium;"><h2 dir="ltr">7. Reload and check before rebooting</h2><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">chmod</span> <span style="color: rgb(0, 128, 128);">600</span> <span style="color: rgb(0, 128, 0);">/etc/NetworkManager/system-connections/</span><span style="color: rgb(129, 0, 194);">*</span><span style="color: rgb(0, 128, 0);">.nmconnection</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">nmcli</span> <span style="color: rgb(0, 128, 0);">connection</span> <span style="color: rgb(0, 128, 0);">reload</span>
<span style="color: rgb(0, 81, 194);">nmcli</span> <span style="color: rgb(0, 128, 0);">connection</span> <span style="color: rgb(0, 128, 0);">show</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Expected: both <code dir="ltr">hotspot</code> and <code dir="ltr">wlan0</code> are listed. Until the reboot, the hotspot still runs on the onboard radio and <code dir="ltr">wlan0</code>shows no device. That is normal.</p><h3 dir="ltr">About DigiPi's autohotspot.service</h3><p dir="ltr" style="font-size: medium;"><code dir="ltr">/etc/systemd/system/autohotspot.service</code> runs <code dir="ltr">/usr/local/bin/digihotspot.sh</code> 30 seconds after boot. If <code dir="ltr">wlan0</code> is not connected, it runs <code dir="ltr">nmcli connection down wlan0</code>, then <code dir="ltr">nmcli connection up hotspot</code>, and adds a firewall rule rejecting TCP port 53. It doesn't name an interface for the hotspot, so with the MAC lock the hotspot stays on the USB adapter. Leave it enabled.</p><p dir="ltr" style="font-size: medium;">Quirk: if the home router takes longer than 30 seconds to connect, the script disconnects home Wi-Fi until the next reboot (the hotspot is unaffected). If this happens often, disable it with <code dir="ltr">sudo systemctl disable autohotspot.service</code>; the hotspot still starts via <code dir="ltr">autoconnect=true</code>.</p><hr style="font-size: medium;"><h2 dir="ltr">8. Reboot and verify</h2><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">reboot</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Wait about a minute, rejoin <strong>DigiPi</strong>, <code dir="ltr">ssh digipi-field</code>, then:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">nmcli</span> <span style="color: rgb(0, 128, 0);">device</span> <span style="color: rgb(0, 128, 0);">status</span>
<span style="color: rgb(0, 81, 194);">iw</span> <span style="color: rgb(0, 128, 0);">dev</span>
<span style="color: rgb(0, 81, 194);">ping</span> <span style="color: rgb(0, 128, 0);">-c</span> <span style="color: rgb(0, 128, 128);">3</span> <span style="color: rgb(0, 128, 128);">10.0.0.6</span>
<span style="color: rgb(0, 81, 194);">chronyc</span> <span style="color: rgb(0, 128, 0);">sources</span>
<span style="color: rgb(0, 81, 194);">iw</span> <span style="color: rgb(0, 128, 0);">reg</span> <span style="color: rgb(0, 128, 0);">get</span> | <span style="color: rgb(0, 81, 194);">head</span> <span style="color: rgb(0, 128, 0);">-3</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Expected:</p><ul dir="ltr" class="MailOutline" style="font-size: medium;"><li><code dir="ltr">wlan1</code> connected → <code dir="ltr">hotspot</code>; <code dir="ltr">wlan0</code> connected → <code dir="ltr">wlan0</code> (when home Wi-Fi is in range)</li><li><code dir="ltr">iw dev</code>: wlan1 <code dir="ltr">type AP</code>, <code dir="ltr">ssid DigiPi</code>, channel 11 (2.4 GHz); wlan0 <code dir="ltr">type managed</code> on your home SSID (2.4 or 5 GHz)</li><li><code dir="ltr">ping</code> replies from the GW1200. The first one or two may be slow (1–2 s) while it wakes or rejoins.</li><li><code dir="ltr">chronyc sources</code>: internet servers when home Wi-Fi is up; <code dir="ltr">NMEA</code> becomes active when the GPS has a fix</li><li><code dir="ltr">country US</code></li></ul><h3 dir="ltr">Transmit power reading</h3><p dir="ltr" style="font-size: medium;"><code dir="ltr">iw dev</code> shows <code dir="ltr">txpower 3.00 dBm</code> for wlan1 even with <code dir="ltr">sudo iw dev wlan1 set txpower fixed 2000</code>. This is a known MT7921 reporting quirk, not the real output. Check the actual signal from the Mac while joined to DigiPi:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">system_profiler</span> <span style="color: rgb(0, 128, 0);">SPAirPortDataType</span> | <span style="color: rgb(0, 81, 194);">grep</span> <span style="color: rgb(0, 128, 0);">-m1</span> <span style="color: rgb(0, 128, 0);">"Signal / Noise"</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Around −40 to −60 dBm nearby is normal (measured −52 dBm / −93 dBm noise). Better than about −70 dBm at the point of use gives a solid link. (Option-clicking the Wi-Fi icon may not show RSSI on newer macOS.)</p><hr style="font-size: medium;"><h2 dir="ltr">9. Mac SSH setup</h2><p dir="ltr" style="font-size: medium;">Without <code dir="ltr">IdentitiesOnly</code>, the Mac offers every key it has and the Pi disconnects with <em>"Too many authentication failures"</em>. Keys live in <code dir="ltr">~/.ssh/keys/</code>.</p><p dir="ltr" style="font-size: medium;"><code dir="ltr">~/.ssh/config</code> entries (keep them above any <code dir="ltr">Host *</code> section):</p><div role="group" aria-label="Code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono); white-space: pre-wrap;">Host digipi224 192.168.1.224
    HostName 192.168.1.224
    User pi
    IdentityFile ~/.ssh/keys/id_digipi224
    IdentitiesOnly yes

Host digipi-field 10.0.0.5
    HostName 10.0.0.5
    User pi
    IdentityFile ~/.ssh/keys/id_digipi224
    IdentitiesOnly yes</code></pre></div></div><p dir="ltr" style="font-size: medium;">(<code dir="ltr">AddKeysToAgent yes</code> and <code dir="ltr">UseKeychain yes</code> are set globally at the top of the file.)</p><ul dir="ltr" class="MailOutline" style="font-size: medium;"><li>On the DigiPi network: <code dir="ltr">ssh digipi-field</code></li><li>On the home network: <code dir="ltr">ssh digipi224</code></li></ul><h3 dir="ltr">Installing the key on a fresh Pi</h3><p dir="ltr" style="font-size: medium;">If SSH offers the key but still asks for a password, the Pi doesn't have the key (common after a rebuild). Check with:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">ssh</span> <span style="color: rgb(0, 128, 0);">-v</span> <span style="color: rgb(0, 128, 0);">digipi224</span> <span style="color: rgb(0, 128, 0);">exit</span> 2&gt;&amp;1 | <span style="color: rgb(0, 81, 194);">grep</span> <span style="color: rgb(0, 128, 0);">-iE</span> <span style="color: rgb(0, 128, 0);">"offering|accepted|denied"</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">To install the key: on the Pi, run <code dir="ltr">sudo remount</code>. Then on the Mac:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">ssh-copy-id</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">~/.ssh/keys/id_digipi224.pub</span> <span style="color: rgb(0, 128, 0);">digipi-field</span>
<span style="color: rgb(0, 81, 194);">ssh</span> <span style="color: rgb(0, 128, 0);">digipi-field</span>          <span style="color: rgb(110, 118, 135);"># should log in without a password</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Then on the Pi: <code dir="ltr">sudo reboot</code>. One install covers both host entries (same Pi).</p><hr style="font-size: medium;"><h2 dir="ltr">10. Time (field operation)</h2><p dir="ltr" style="font-size: medium;">The GW1200 gets its time from the Pi (chrony), so the Pi needs good time without internet. Confirm these are in place:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">grep</span> <span style="color: rgb(0, 128, 0);">-nE</span> <span style="color: rgb(0, 128, 0);">"^(allow|local|refclock)"</span> <span style="color: rgb(0, 128, 0);">/etc/chrony/chrony.conf</span> <span style="color: rgb(0, 128, 0);">/etc/chrony/conf.d/</span><span style="color: rgb(129, 0, 194);">*</span> 2&gt;<span style="color: rgb(0, 128, 0);">/dev/null</span>
<span style="color: rgb(0, 81, 194);">systemctl</span> <span style="color: rgb(0, 128, 0);">status</span> <span style="color: rgb(0, 128, 0);">rtc-to-system</span> <span style="color: rgb(0, 128, 0);">--no-pager</span>
<span style="color: rgb(0, 81, 194);">systemctl</span> <span style="color: rgb(0, 128, 0);">status</span> <span style="color: rgb(0, 128, 0);">gpsd</span> <span style="color: rgb(0, 128, 0);">--no-pager</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">Expected:</p><ul dir="ltr" class="MailOutline" style="font-size: medium;"><li><code dir="ltr">allow 10.0.0.0/24</code>: the weather network may query the Pi</li><li><code dir="ltr">local stratum 10</code>: serve RTC-based time when no other source is available</li><li><code dir="ltr">refclock SHM 0 ... refid NMEA</code> (in <code dir="ltr">conf.d/GPS.conf</code>): GPS time via gpsd</li><li><code dir="ltr">rtc-to-system.service</code> ran successfully: DS3231 RTC sets the clock at boot, before WeeWX</li><li><code dir="ltr">gpsd</code> active with <code dir="ltr">-n</code></li></ul><p dir="ltr" style="font-size: medium;">Priority: internet (home) → GPS (field, with a fix) → RTC / <code dir="ltr">local stratum 10</code> (fallback). chrony's <code dir="ltr">rtcsync</code> keeps the RTC corrected whenever it's synced.</p><p dir="ltr" style="font-size: medium;">Note: gpsd is set to <code dir="ltr">/dev/ttyACM1</code>. The audio interface (All-In-One-Cable) may also appear as <code dir="ltr">ttyACM</code>, and the two can swap numbers after a reboot. Pointing gpsd at the GPS's fixed <code dir="ltr">/dev/serial/by-id/</code> name avoids this.</p><hr style="font-size: medium;"><h2 dir="ltr">11. Rollback</h2><p dir="ltr" style="font-size: medium;">If the hotspot doesn't return after the reboot, put the Mac on home Wi-Fi and <code dir="ltr">ssh digipi224</code> (or use Ethernet, or a keyboard and monitor). Then:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">remount</span>
F=<span style="color: rgb(0, 128, 0);">/etc/NetworkManager/system-connections/hotspot.nmconnection</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">sed</span> <span style="color: rgb(0, 128, 0);">-i</span> <span style="color: rgb(0, 128, 0);">'/^mac-address=/d'</span> <span style="color: rgb(179, 74, 0);">$F</span>
<span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">reboot</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">This frees the hotspot to run on the onboard radio again. For a full restore, unpack the backup from step 1 (<code dir="ltr">sudo tar xzf net-backup-YYYY-MM-DD.tar.gz -C /</code> after copying it back to the Pi and running <code dir="ltr">sudo remount</code>).</p><hr style="font-size: medium;"><h2 dir="ltr">12. Finish</h2><p dir="ltr" style="font-size: medium;">When all checks pass:</p><div role="group" aria-label="bash code" tabindex="0" dir="ltr" style="font-size: medium;"><div><div></div></div><div>bash</div><div><pre style="color: rgb(20, 24, 31); background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><code class="language-bash" style="background-image: none; background-position: 0% 0%; background-size: auto; background-repeat: repeat; background-attachment: scroll; background-origin: padding-box; background-clip: border-box; font-family: var(--font-mono);"><span style="color: rgb(0, 81, 194);">sudo</span> <span style="color: rgb(0, 128, 0);">reboot</span></code></pre></div></div><p dir="ltr" style="font-size: medium;">This returns the SD card to read-only.</p><div><div>Scott Sheppard</div><div><span dir="ltr" style="color: currentcolor;">1702 Frazier Park Drive </span></div><div><span dir="ltr" style="color: currentcolor;">Decatur, GA 30033</span></div><div><span dir="ltr" style="color: currentcolor;">732 861 3383</span> </div><div><span dir="ltr" style="color: currentcolor;">ssheppa9@bellsouth.net</span></div><div>KJ4ZZB Call Sign</div></div></div></div></blockquote>DigiPi Dual-Radio Wi-Fi Setup

USB AX3000 adapter + MIMO puck antenna for the DigiPi hotspot, onboard Wi-Fi kept for the home network

Radio	Interface	Driver	Role
Onboard Pi 3B+ Wi-Fi	wlan0	brcmfmac	Client on home Wi-Fi (e.g. 192.168.1.224) for SSH and internet
USB AX3000 adapter + ANT-132-S02 puck	wlan1	mt7921u (MediaTek MT7921AU, USB ID 0e8d:7961)	DigiPi hotspot, 10.0.0.5/24, 2.4 GHz, serves the weather network (GW1200 at 10.0.0.6)
At home both run at once. In the field, home Wi-Fi is simply absent and the hotspot keeps running.

Tested on: Raspberry Pi 3B+, DigiPi on Raspberry Pi OS Trixie.

Important DigiPi rules (read first)

The SD card is read-only. Run sudo remount before changing anything, and sudo reboot when finished to return to read-only. Do not leave it writable across a power loss.
Do not use nmcli connection modify on DigiPi. NetworkManager starts while the card is read-only and keeps that view even after sudo remount, so nmcli modify fails with "Read-only file system". Edit the .nmconnectionfiles directly with sudo sed, then run sudo nmcli connection reload.
Use sudo to read NetworkManager files. /etc/NetworkManager/system-connections/ and /var/lib/NetworkManager/ are root-only. Wildcards such as sudo ls /var/lib/NetworkManager/dnsmasq-*fail because your shell expands the * before sudo runs; list the folder instead (sudo ls -l /var/lib/NetworkManager/).
Do not add dtoverlay=disable-wifi. The onboard radio is needed for the home network.
0. Hardware

Connect the puck's RP-SMA lead(s) to the USB adapter. Use both leads if the adapter has two antenna ports (2×2 MIMO).
Plug the adapter into a Pi USB port. It can draw significant current when transmitting, so use a solid 5 V / 2.5 A supply or a powered USB hub; budget an extra 2–3 W on battery/solar systems.
Mount the puck high and clear of metal. Placement matters as much as gain.
1. Connect, make writable, back up

From the Mac, join the DigiPi network (or use the home network) and SSH in. See section 9 for the Mac SSH config.

On the Pi:

bash
sudo remount
sudo tar czf /tmp/net-backup-$(date +%F).tar.gz /etc/NetworkManager/system-connections /boot/firmware/config.txt /etc/rc.local /etc/chrony
In a second Terminal window on the Mac:

bash
scp 'digipi-field:/tmp/net-backup-*.tar.gz' ~/
ls -l ~/net-backup-*.tar.gz
2. Identify the radios and record MAC addresses

bash
lsusb | grep -i 0e8d
for i in wlan0 wlan1; do echo "$i  $(basename $(readlink /sys/class/net/$i/device/driver))  $(cat /sys/class/net/$i/address)"; done
iw list | grep -E "^Wiphy|^[[:space:]]+\* AP$"
Expected:

lsusb shows 0e8d:7961 MediaTek Inc.
brcmfmac = onboard radio (MAC usually starts b8:27:eb), mt7921u = USB adapter
Both phys list * AP
Record both MACs, in uppercase, for the next steps:

bash
ONBOARD_MAC=B8:27:EB:xx:xx:xx    # brcmfmac radio
USB_MAC=90:DE:80:xx:xx:xx        # mt7921u adapter
(Type these two lines at the prompt with your real values; later commands use them. If you log out, set them again.)

3. Set the Wi-Fi country

The default "world" domain (country 00) limits power and channels.

bash
sudo raspi-config nonint do_wifi_country US
sudo iw reg set US
iw reg get | head -3
Expected: country US: DFS-FCC.

4. Lease file in RAM for the hotspot on wlan1

DigiPi already redirects the wlan0 lease file to /run (RAM). Add the same for wlan1, because NetworkManager's dnsmasq can't write to the read-only card.

bash
sudo ln -sf /run/dnsmasq-wlan1.leases /var/lib/NetworkManager/dnsmasq-wlan1.leases
sudo touch /run/dnsmasq-wlan1.leases
sudo sed -i 's|^  touch /run/dnsmasq-wlan0.leases$|&\n  touch /run/dnsmasq-wlan1.leases|' /etc/rc.local
grep -n "dnsmasq-wlan" /etc/rc.local
sudo ls -l /var/lib/NetworkManager/
Expected:

rc.local shows both touch /run/dnsmasq-wlan0.leases and touch /run/dnsmasq-wlan1.leases
Both dnsmasq-wlan0.leases and dnsmasq-wlan1.leases are symlinks to /run/...
If the wlan0 symlink or touch line is missing on your image, create it the same way.

5. Move the hotspot to the USB adapter

The stock DigiPi hotspot profile is tied to wlan0 and has autoconnect=false (DigiPi's autohotspot.servicenormally starts it). Tie it to the USB adapter's MAC and let NetworkManager start it at every boot.

bash
F=/etc/NetworkManager/system-connections/hotspot.nmconnection
sudo sed -i '/^interface-name=/d' $F
sudo sed -i '/^mac-address=/d' $F
sudo sed -i "/^\[wifi\]\$/a mac-address=$USB_MAC" $F
sudo sed -i 's/^autoconnect=false$/autoconnect=true/' $F
sudo sed 's/^psk=.*/psk=xxxx/' $F
Check the printed file (password masked):

No interface-name= line
[wifi] contains mac-address=<USB_MAC>, band=bg, mode=ap, ssid=DigiPi
autoconnect=true
[ipv4] has address1=10.0.0.5/24 and method=shared
band=bg (2.4 GHz) is required: the GW1200 is 2.4 GHz only, and 2.4 GHz gives the best range.

Change the hotspot password if it is still the default or a weak one:

bash
sudo sed -i 's|^psk=.*|psk=NEW-HOTSPOT-PASSWORD|' $F
6. Set up the home Wi-Fi client on the onboard radio

The stock wlan0.nmconnection may have an empty ssid= line. NetworkManager silently ignores such a profile (it won't appear in nmcli connection show).

bash
W=/etc/NetworkManager/system-connections/wlan0.nmconnection
sudo sed 's/^psk=.*/psk=xxxx/' $W | cat -A
Look for an empty ssid= or psk=, and for ^M at line ends (Windows line endings; remove with sudo sed -i 's/\r$//' $W).

Fix and pin it to the onboard radio (replace the SSID and password with yours; keep the single quotes):

bash
sudo sed -i 's|^ssid=.*|ssid=YOUR-HOME-SSID|' $W
sudo sed -i 's|^psk=.*|psk=YOUR-HOME-PASSWORD|' $W
sudo sed -i '/^interface-name=/d' $W
sudo sed -i '/^mac-address=/d' $W
sudo sed -i "/^\[wifi\]\$/a mac-address=$ONBOARD_MAC" $W
sudo sed 's/^psk=.*/psk=xxxx/' $W
If the SSID or password contains |, & or \, put a \ before each of those characters in the command.

If the file doesn't exist at all, create it (sudo nano $W), then sudo chmod 600 $W:

ini
[connection]
id=wlan0
type=wifi
autoconnect=true
autoconnect-retries=0

[wifi]
mac-address=B8:27:EB:xx:xx:xx
mode=infrastructure
ssid=YOUR-HOME-SSID

[wifi-security]
auth-alg=open
key-mgmt=wpa-psk
psk=YOUR-HOME-PASSWORD

[ipv4]
method=auto

[ipv6]
method=auto
(A uuid= line is optional; NetworkManager generates one if absent.)

7. Reload and check before rebooting

bash
sudo chmod 600 /etc/NetworkManager/system-connections/*.nmconnection
sudo nmcli connection reload
nmcli connection show
Expected: both hotspot and wlan0 are listed. Until the reboot, the hotspot still runs on the onboard radio and wlan0shows no device. That is normal.

About DigiPi's autohotspot.service

/etc/systemd/system/autohotspot.service runs /usr/local/bin/digihotspot.sh 30 seconds after boot. If wlan0 is not connected, it runs nmcli connection down wlan0, then nmcli connection up hotspot, and adds a firewall rule rejecting TCP port 53. It doesn't name an interface for the hotspot, so with the MAC lock the hotspot stays on the USB adapter. Leave it enabled.

Quirk: if the home router takes longer than 30 seconds to connect, the script disconnects home Wi-Fi until the next reboot (the hotspot is unaffected). If this happens often, disable it with sudo systemctl disable autohotspot.service; the hotspot still starts via autoconnect=true.

8. Reboot and verify

bash
sudo reboot
Wait about a minute, rejoin DigiPi, ssh digipi-field, then:

bash
nmcli device status
iw dev
ping -c 3 10.0.0.6
chronyc sources
iw reg get | head -3
Expected:

wlan1 connected → hotspot; wlan0 connected → wlan0 (when home Wi-Fi is in range)
iw dev: wlan1 type AP, ssid DigiPi, channel 11 (2.4 GHz); wlan0 type managed on your home SSID (2.4 or 5 GHz)
ping replies from the GW1200. The first one or two may be slow (1–2 s) while it wakes or rejoins.
chronyc sources: internet servers when home Wi-Fi is up; NMEA becomes active when the GPS has a fix
country US
Transmit power reading

iw dev shows txpower 3.00 dBm for wlan1 even with sudo iw dev wlan1 set txpower fixed 2000. This is a known MT7921 reporting quirk, not the real output. Check the actual signal from the Mac while joined to DigiPi:

bash
system_profiler SPAirPortDataType | grep -m1 "Signal / Noise"
Around −40 to −60 dBm nearby is normal (measured −52 dBm / −93 dBm noise). Better than about −70 dBm at the point of use gives a solid link. (Option-clicking the Wi-Fi icon may not show RSSI on newer macOS.)

9. Mac SSH setup

Without IdentitiesOnly, the Mac offers every key it has and the Pi disconnects with "Too many authentication failures". Keys live in ~/.ssh/keys/.

~/.ssh/config entries (keep them above any Host * section):

Host digipi224 192.168.1.224
    HostName 192.168.1.224
    User pi
    IdentityFile ~/.ssh/keys/id_digipi224
    IdentitiesOnly yes

Host digipi-field 10.0.0.5
    HostName 10.0.0.5
    User pi
    IdentityFile ~/.ssh/keys/id_digipi224
    IdentitiesOnly yes
(AddKeysToAgent yes and UseKeychain yes are set globally at the top of the file.)

On the DigiPi network: ssh digipi-field
On the home network: ssh digipi224
Installing the key on a fresh Pi

If SSH offers the key but still asks for a password, the Pi doesn't have the key (common after a rebuild). Check with:

bash
ssh -v digipi224 exit 2>&1 | grep -iE "offering|accepted|denied"
To install the key: on the Pi, run sudo remount. Then on the Mac:

bash
ssh-copy-id -i ~/.ssh/keys/id_digipi224.pub digipi-field
ssh digipi-field          # should log in without a password
Then on the Pi: sudo reboot. One install covers both host entries (same Pi).

10. Time (field operation)

The GW1200 gets its time from the Pi (chrony), so the Pi needs good time without internet. Confirm these are in place:

bash
grep -nE "^(allow|local|refclock)" /etc/chrony/chrony.conf /etc/chrony/conf.d/* 2>/dev/null
systemctl status rtc-to-system --no-pager
systemctl status gpsd --no-pager
Expected:

allow 10.0.0.0/24: the weather network may query the Pi
local stratum 10: serve RTC-based time when no other source is available
refclock SHM 0 ... refid NMEA (in conf.d/GPS.conf): GPS time via gpsd
rtc-to-system.service ran successfully: DS3231 RTC sets the clock at boot, before WeeWX
gpsd active with -n
Priority: internet (home) → GPS (field, with a fix) → RTC / local stratum 10 (fallback). chrony's rtcsync keeps the RTC corrected whenever it's synced.

Note: gpsd is set to /dev/ttyACM1. The audio interface (All-In-One-Cable) may also appear as ttyACM, and the two can swap numbers after a reboot. Pointing gpsd at the GPS's fixed /dev/serial/by-id/ name avoids this.

11. Rollback

If the hotspot doesn't return after the reboot, put the Mac on home Wi-Fi and ssh digipi224 (or use Ethernet, or a keyboard and monitor). Then:

bash
sudo remount
F=/etc/NetworkManager/system-connections/hotspot.nmconnection
sudo sed -i '/^mac-address=/d' $F
sudo reboot
This frees the hotspot to run on the onboard radio again. For a full restore, unpack the backup from step 1 (sudo tar xzf net-backup-YYYY-MM-DD.tar.gz -C / after copying it back to the Pi and running sudo remount).

12. Finish

When all checks pass:

bash
sudo reboot
This returns the SD card to read-only.

Scott Sheppard
1702 Frazier Park Drive 
Decatur, GA 30033
[732 861 3383](tel:732 861 3383) 
ssheppa9@bellsouth.net
KJ4ZZB Call Sign