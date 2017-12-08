# Status:
Runs at 147.231.24.73.

# Install log
1. Created user odroid. 
1. Add write-enabled SSH deploy key.
1. Cloned git@github.com:ODZ-UJF-AV-CR/moussala.git.
1. Added odroid to sudoers.
1. Added odroid to dialout group, so it can access serial ports.
> usermod odroid -G dialout