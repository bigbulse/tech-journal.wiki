### On start up
Press `e` over whatever you normally boot from

On the next screen, locate where it says "root ro" and change "ro" to "rw"

Then add the line:

` init=/sysroot/bin/sh`

Then do a 'Ctrl + X' to enter the console

Type:

`chroot /sysroot`

`passwd root`

(Enter a password)

`touch /.autorelabel`

`exit`

`reboot`
