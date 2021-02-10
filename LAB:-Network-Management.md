# LAB: Network Management (February 10th, 2021)

## Configure fw01's SNMP Service
Figure out how to enable SNMP services on your chosen pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact.

- Login to the web interface for pfSense. SNMP settings can be accessed by going to:
the top right menu > Services > SNMP.
> **Polling port:** 161
**System Location:** Burlington
**System Contact:** Brendan McKenney
** Read Community String:** SYS265
**Interface Binding:** Set to LAN
Hit **SAVE**, then hit the restart button at the top of the SNMP page 

## pfSense Configuration Complete


## Configure nmon01
Give it an IP address of 10.0.5.11 on your LAN, standard gateway, and DNS settings for your network.  Don't forget to add your domain to the search suffix in your network settings.
Give it a hostname of nmon01-yourname
Add nmon01 to DNS on ad01
Add a sudo user, disable root SSH and manage with your sudo account via PuTTY or Powerhell/SSH from mgmt01 (you may need to install PuTTY)




