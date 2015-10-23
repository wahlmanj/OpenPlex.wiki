SIP (System Integrity Protection) also known as rootless is a new feature for El Capitan (10.11.x)

You must disable it for the OpenPlex installer to work properly since it needs to modify OS X system files and update python systemwide. You can easily do this by holding Command+R at boot to enter recovery mode. Enter a terminal while in Recovery mode and type this:

csrutil disable; reboot

This will disable SIP and now you can run the installer. You can reactivate SIP (if desired) by entering recovery mode again and typical this:

csrutil enable; reboot

There was an old way to do this using an app on (10.11.x beta 1) but in newer builds of OS X 10.11.x it does not work anymore:

http://1i0ny.de/apps/rootlesstoggler/


