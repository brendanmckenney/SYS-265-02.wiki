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



## Configure nmon01
Give it an IP address of 10.0.5.11 on your LAN, standard gateway, and DNS settings for your network.  Don't forget to add your domain to the search suffix in your network settings.
Give it a hostname of nmon01-yourname
Add nmon01 to DNS on ad01
Add a sudo user, disable root SSH and manage with your sudo account via PuTTY or Powerhell/SSH from mgmt01 (you may need to install PuTTY)

### Then, Install SNMP on nmon01
`sudo yum install net-snmp-utils`


## Install SNMP Server on web01
Install SNMP Server using the command:
`sudo yum install net-snmp-utils net-snmp`
Backup the snmp configuration file located at /etc/snmp/snmpd.conf and create a blank copy.
Add the following contents to the new snmp configuration file:
![image](https://user-images.githubusercontent.com/43732437/107581461-17af6780-6bc6-11eb-872d-f3ab11bed11d.png)

Enable the snmp service, check the status of it, and debug any errors. SNMP must be allowed through web01's firewall. SNMP uses port 161, which means the required command would be: `firewall-cmd --zone=public --add-port=161/udp --permanent`

Then, reload the firewall by using the command: `firewall-cmd --reload`

## Install SNMP Service on AD01
Add the SNMP Service feature to AD01. Right click on the server, select Add Roles and Features, and then check SNMP Service and install.

![image](https://user-images.githubusercontent.com/43732437/107581880-b50a9b80-6bc6-11eb-9330-b9cfd18dc7e4.png)

## Install SNMP Remote Administration Tools on MGMT01
Right click on the server, select Add Roles and Features > Remote Server Administration Tools > Feature Administration Tools > SNMP Tools 

![image](https://user-images.githubusercontent.com/43732437/107582154-1af72300-6bc7-11eb-8822-b9326f0356d1.png)

## Enable Remote Management on AD01 Through Powershell
Right click on AD01 in the server pool and select Windows Powershell 
![image](https://user-images.githubusercontent.com/43732437/107582594-b8eaed80-6bc7-11eb-84da-ea41d541614b.png)

We are changing the firewall rules on AD01 to allow Remote Management using this command:
![image](https://user-images.githubusercontent.com/43732437/107582790-05cec400-6bc8-11eb-88af-0f8516453619.png)

Right click on Ad01 and select Computer Management.
Go to Services and Applications > Services > SNMP
We need to add SYS265 as the community string and our nmon01 system to the hosts, as seen below:
![image](https://user-images.githubusercontent.com/43732437/107583088-71189600-6bc8-11eb-89c5-b0e5fd8a842b.png)


## Final Note
After these configurations have been made, SNMP should be correctly up and running. Systems with SNMP installed should be able to be queried for information. One way to do this is the following:
![image](https://user-images.githubusercontent.com/43732437/107583666-3fec9580-6bc9-11eb-8ae4-b4ed5eb98da7.png)
> In this example, I'm querying information about AD01-brendan from nmon01-brendan. I specified in the command that I want the OS information and system name.












