# DHCP - Assignment 

- This assignment required little research to complete.

I decided to setup DHCP services through Active Directory instead of using pfSense. 

The first step taken was to install DHCP Server feature in Active Directory.
![Seen here](https://imgur.com/PMCXX92)

In addition to this DHCP Management tools should be installed as well.
![Which can be viewed here!](https://imgur.com/rmnf7KS)

After this is completed, configuration of DHCP must occur in order to set scope and other settings. This can be found by right clicking the server in the server list and then clicking DHCP Manager. 

Now, the DHCP Wizard will guide you through the setup. The scope must be set, DNS server(s), and default gateway. 

Once this is set, all of the systems in the domain will be affected by the 

