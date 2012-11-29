-   download the .ISO image
-   burn it to a normal CD-R
-   and boot it
-   wait till firefox apears

root user password: **bartlby**

# VMWare Player:

create a file call it ‚Äúbartlby-live.vmx‚Äù:

      # VM Machine Info
      guestOS = "linux"
      displayName = "bartlby-live"
    config.version = "7"
      memsize = "512"
    †
      # CDROM Info
      ide1:0.present = "TRUE"
      ide1:0.fileName = "bartlby-livecd.iso"
      ide1:0.deviceType = "cdrom-image"
    †
      #Floppy Info
      floppy0.present = "FALSE"
    †
      #Ethernet Info
      Ethernet0.present = "TRUE"
      ethernet0.addressType = "generated"
    †
      # Audio Settings
      sound.present = "TRUE"
      sound.autodetect = "TRUE"
    †
      # Host USB
      usb.present = "TRUE"
    †
    virtualHW.version = "3"
    sound.fileName = "-1"
    extendedConfigFile = "bartlby-live.vmxf"
    virtualHW.productCompatibility = "hosted"
    tools.upgrade.policy = "manual"
    †
    ethernet0.generatedAddress = "00:0c:29:61:15:5f"
    uuid.location = "56 4d b3 f5 65 fe cc 6f-1a 54 63 ec c5 61 15 5f"
    uuid.bios = "56 4d b3 f5 65 fe cc 6f-1a 54 63 ec c5 61 15 5f"
    ethernet0.generatedAddressOffset = "0"
    †
    tools.remindInstall = "TRUE"
    †
    usb.autoConnect.device0 = ""





it has also been testet with MS virtual PC 2004/2007 ‚Üí wich is
free
![8-o](/var/www/htdocs/bartlby.januschka.com/wiki.bartlby.org/dokuwiki/bin/lib/images/smileys/icon_eek.gif)
also works with VirtualBox-OSE


