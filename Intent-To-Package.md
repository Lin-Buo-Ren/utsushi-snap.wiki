## Intent To Package: Snaps are Universal Linux Packages
Dear maintainer(s), 

[Snaps are universal Linux packages](https://snapcraft.io) that can be installed and run on many GNU+Linux distributions with ease.  I've been following the [Snapcrafters](https://forum.snapcraft.io/t/join-snapcrafters/1325) instructions and [have built a runnable snap on the Snap Store](https://snapcraft.io/utsushi), you may try it by running the following commands after [installing snapd](https://docs.snapcraft.io/core/install):

    # Install Snap #
    sudo snap install --channel=edge --devmode utsushi
    
    # Connect the Snap to Required Interfaces #
    ## hardware-observe: For reading information of the scanner ##
    sudo snap connect utsushi:hardware-observe
    
    ## raw-usb: For write access to USB scanner devices
    sudo snap connect utsushi:raw-usb
    
    # Connect the Snap to Optional Interfaces #
    ## removable-media: For saving scanned files to /media/* and /run/media/* ##
    sudo snap connect utsushi:removable-media

Currently, the application is launchable, but in order to make the scanning possible for some scanners(e.g. Perfection V39) device-specific, non-free, likely non-redistributable files must be placed into the snap.

I'm also looking forward to working with you to make the packaging work upstream (if you're interested).  You may want to check out the current [packaging recipe](https://github.com/Lin-Buo-Ren/utsushi-snap), the [documentation](https://forum.snapcraft.io/c/doc), registering a developer account on the [Snap Store](https://snapcraft.io/store), and [get in touch with us](https://forum.snapcraft.io) to transfer the work under your control.

Thanks for your time and attention.