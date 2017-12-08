# Status:
Runs at 147.231.24.73.

# Install log
Created user odroid. 

Add write-enabled SSH deploy key.

Cloned git@github.com:ODZ-UJF-AV-CR/moussala.git.

Added odroid to sudoers.

Added odroid to dialout group, so it can access serial ports.
> usermod odroid -G dialout

Verified by attaching GPS and reading from the port. 