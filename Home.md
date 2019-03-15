Welcome to the pi-phone wiki!

# Notes

Follow [Raspberry Pi as a Standalone WiFi Access Point](http://www.umpah.net/raspberry-pi-as-a-standalone-wifi-access-point/) with some modifications:
- Step 3: Use ifconfig to bring up/down interface wlan0:
  - `sudo ifconfig wlan0 down`
  - `sudo ifconfig wlan0 up`

- Add `allow-hotplug` befoore wlan0 config in /etc/network/interfaces (not sure if needed?)
- Step 5: Shut down dnsmasq when trying to reach internet with ethernet
- Run the following before starting/enabling hostapd service:
	- `sudo systemctl unmask hostapd`
	- `sudo systemctl enable hostapd`
	- `sudo systemctl start hostapd`
	- See: [Failed to start hostapd.service: Unit hostapd.service is masked.](https://github.com/raspberrypi)/documentation/issues/1018#issuecomment-471335938)
- resolvconf settings will override dnsmasq nameserver, uncomment no-resolv in /etc/dnsmasq.conf
- Patience. It can take over a minute for WiFi connection to work after rebooting.

Samba:
- Follow [Set up a Raspberry Pi as a File Server for your local network](https://www.raspberrypi.org/magpi/samba-file-server/)
- Connect to shared folder by typing into file browser:
  - smb://DEVICE/FOLDER

Dial tone:
- 350 Hz + 440 Hz pure sine wave
- Generate on the fly or play from audio file (latter seems simpler)

Since this project is an installation, RPi needs to be safely shutdown with a physical button:
- [gpiozero shutdown button](https://gpiozero.readthedocs.io/en/stable/recipes.html#shutdown-button)

Black Magic Telephone Ringing Generator
- Pulls about 180 mA (5V input) when ringing