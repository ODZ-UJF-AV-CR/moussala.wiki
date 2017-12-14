# Status:
Runs at 195.96.235.19:4081.

# Todo:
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

Connected RTC battery backup.

## Adapted Mrakomer.py for AIRDOS detectors and ensure fixed port assignment

Mrakomer skript queried the i2c sensors plus was reading from serial. Since we want multiple devices, I've separated this to three scripts - two for each of the AIRDOS devices, one for altimet.

The 5 sec timeout needs to be longer than readout frequency for AIRDOS, I've changed that to 25 s.

Each AIRDOS device uses USB to UART converter with specific serial number, this can be used to identify them.
Therefore, instead of '/dev/ttyUSB0' we are using '/dev/serial/by-id/usb-FTDI_FT232R_USB_UART_A9GZB15L-if00-port0'

I've started the airdos1 and airdos2 scripts in screen, do screen -r to see output (nothing) or cat the data from ~/data/ files.

## On-site changes

There were periodic bursts of electromagnetic interference in the data from both devices, namely A1.
The interference does not come from power grid (we've tested this by powering the device from notebook USB port). So we suspect the USB cables - Martin has therefore moved all A1 electronics into the housing of logger unit. The A1 electronics is now connected to ttyS2 on the logger odroid.

## Amplification change on A1
Martin removed C8 capacitor at B8 position, so the range is decreased.  
