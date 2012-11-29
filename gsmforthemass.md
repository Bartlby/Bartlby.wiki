# Notifications via SMS

## Requirements

-   a GSM modem (we'll use a huawei E220 wich is available for
    cheap on ebay and other usual places)





you may get in trouble with the signal strength if your server room
is built like a 'bunker' so maybe you ll need to get one of those
GSM modems with external antenna's
-   “smstools” package, the package is available in debian and
    many other distributions.

## Installation

    apt-get install smstools





if you are not using a apt-get-able distro, look at the manual of
your package system
-   **Identify your Modem's Serial Port**, normaly it should be
    something like /dev/ttyUSB0 (see dmesg)

-   just do a default configuration, or use the one here:

    # Global configuration
    devices = huawei
    logfile = /var/log/smstools/smsd.log
    infofile = /var/run/smstools/smsd.working
    pidfile = /var/run/smstools/smsd.pid
    outgoing = /var/spool/sms/outgoing
    checked = /var/spool/sms/checked
    failed = /var/spool/sms/failed
    incoming = /var/spool/sms/incoming
    sent = /var/spool/sms/sent
    stats = /var/log/smstools/smsd_stats
    # You can specify here an external program that is started whenever an alarm occurs.
    # alarmhandler = /path/to/an/alarmhandler/script
    # Specifies what levels start an alarmhandler. You can use value between 2 and 5.
    # alarmlevel = 4
    #eventhandler = 
    #blacklist = /etc/smstools/blacklist
    #whitelist = /etc/smstools/whitelist
    autosplit = 3
        
    # Modem configuration
    [huawei]
    #init = 
    device = /dev/ttyUSB0
    incoming = no
    pin = 1984
    baudrate = 19200

-   set permissions on the queue

      chmod a+rw /var/spool/outgoing/





a better way is to add your bartlby user to the smsd group
## Integration into bartlby

### Trigger

to get the trigger working you have to modify the trigger script.

trigger normaly located in ”/usr/local/bartlby/trigger/sms.sh”

you have to configure the variable “BARTLBY\_HTDOCS” to point
to your document-root + your bartlby sub-directory the default
value should work if you used the installation guide in here

### Configuring Cell phone numbers

In Bartlby-UI click on

-   Core→Extensions

and enable the “SMS” extension (extension is shipped since 1.4
but never was documented or tested with easy available gsm modems)

after that go to

-   Workers→Modify

select your worker and add the number in the new profile-field

like 43676xxxxxxxxxxx (Country-Code without + operator code and the
number)

after you selected the sms.sh trigger for your selected worker you
should receive sms from now.

## Security

you should use smstool's **whitelist** feature to only send
messages to whitelisted numbers, see man **smsd(8)**

## References

[http://smstools.meinemullemaus.de/](http://smstools.meinemullemaus.de/ "http://smstools.meinemullemaus.de/")
- SMS Tools homepage



