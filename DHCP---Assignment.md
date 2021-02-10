# DHCP - Assignment 

- This assignment required little research to complete.

I decided to setup DHCP services through Active Directory instead of using pfSense. 

The first step taken was to install DHCP Server feature in Active Directory.
![image](https://user-images.githubusercontent.com/43732437/107579515-3fe99700-6bc3-11eb-93a5-a0af51967f22.png)

In addition to this DHCP Management tools should be installed as well.
![image](https://user-images.githubusercontent.com/43732437/107579422-1f214180-6bc3-11eb-8e05-30c8a782eeb0.png)

After this is completed, configuration of DHCP must occur in order to set scope and other settings. This can be found by right clicking the server in the server list and then clicking DHCP Manager. 

Now, the DHCP Wizard will guide you through the setup. The scope must be set, DNS server(s), and default gateway. 

Once this is set, all of the systems in the domain will be affected by the the addition of DHCP.
On windows systems, the IPv4 config should be changed to automatic for the ip address and for the DNS server. 
To test that the system is obtaining network information from the DHCP server, type:
`ipconfig /all` into the command prompt.

It should indicate the system is using an ip address within the set scope, indicate the correct DNS server, and finally indicate the correct address of the DHCP server. 

