Welcome to the Headless-C.H.I.P. wiki!

How to set up C.H.I.P. with minimal tools.

My main computer is a Mac and I tried to set up C.H.I.P. over USB but that didn't work for me, so I tried to find a way to do it without a powered USB hub.

Tools needed:

- a composite vide cable that works with C.H.I.P. (mine came with the C.H.I.P.)
- a USB mouse
- a USB keyboard

Connect the mouse to the C.H.I.P. and connect C.H.I.P. to the TV screen, then boot up C.H.I.P.

Once boot is complete, click on the network connection icon in the upper right corner and select the wireless network you want to use.

Now you have to provide a password. Disconnect the mouse and connect the keyboard. Type your password, then remove the keyboard and connect the mouse and finish the procedure.

Power off C.H.I.P., remove the mouse and the composite cables and boot C.H.I.P. up again.

C.H.I.P. will now connect to your wireless network.

Now you have headless access to C.H.I.P.:

    ssh chip@chip.local

The default password is chip.

You can change the password by following other tutorials.

### Set time zone

    sudo dpkg-reconfigure tzdata

