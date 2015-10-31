# I have had only one user need to disable this since I recoded the installer.app. Please note this method is no longer required (except in rare occasions) but I am leaving it here for reference. SIP does not need to be disabled anymore when using 10.11.x+ versions of OS X (except in rare occasions).

SIP (System Integrity Protection) also known as rootless is a new feature for El Capitan (10.11.x) and beyond that disables OS X system files from being altered which is a great way to protect against malicious code that could harm your OS. Unfortunately for power users and users that need read/write access into the system directories this is a nuisance to deal with but there is a pretty straightforward way to get access (In all older versions of OS X SIP didn't even exist).

You must disable it for the OpenPlex-installer.app to work properly since it needs to modify OS X system files and update python systemwide. You can easily do this by holding Command+R at boot to enter recovery mode. Enter a terminal while in Recovery mode and type this:

csrutil disable; reboot

This will disable SIP and reboot OS X and now you can run the OpenPlex-installer.app. You can reactivate SIP (if desired) by entering recovery mode again and typing this:

csrutil enable; reboot

There was an old (much simpler) way to do this using an app on (10.11.x beta 1) but in newer builds of OS X 10.11.x it does not work anymore:

http://1i0ny.de/apps/rootlesstoggler/