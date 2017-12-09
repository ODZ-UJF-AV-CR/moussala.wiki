# Status:
Runs at 147.231.24.73.

# Todo:
* Station monitor.
* Pamatuje si C1 cas? Jestli ne, mame tu CR, co to zalohuje?
* Aby fungovalo i2c, asi bude treba zkompilovat tu novou verzi, viz [Installog](https://github.com/ODZ-UJF-AV-CR/balon/wiki/Install-log-(F%C3%ADk-2))
* Zkusit s odpojenou siti, jak probehne startup a ze se spravne nasypou data na Space.

# Install log
## System setup
Created user odroid. 

Add write-enabled SSH deploy key.

Created target storage SSH account - moussala@space.astro.cz .

Cloned git@github.com:ODZ-UJF-AV-CR/moussala.git.

Added odroid to sudoers.

Added odroid to dialout group, so it can access serial ports.
> usermod odroid -G dialout

Verified by attaching GPS and reading from the port. 

Enabled unattended-upgrades for security updates.

Installed ntpdate and ntpd. Checked that with network connectivity the time is correctly assigned after reboot.

## Adapted Mrakomer.py for AIRDOS detectors and ensure fixed port assignment

Mrakomer skript queried the i2c sensors plus was reading from serial. Since we want multiple devices, I've separated this to three scripts - two for each of the AIRDOS devices, one for altimet.

The 5 sec timeout needs to be longer than readout frequency for AIRDOS, I've changed that to 25 s.

Each AIRDOS device uses USB to UART converter with specific serial number, this can be used to identify them.
Therefore, instead of '/dev/ttyUSB0' we are using '/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A9GZB15L-if00-port0'

I've started the airdos1 and airdos2 scripts in screen, do screen -r to see output (nothing) or cat the data from ~/data/ files.