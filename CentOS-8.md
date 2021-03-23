This lab for SYS-265 focuses on features of CentOS 8., which is an OS I have little experience with.

## 1st
The first task in this lab was to disable root login via SSH and prove that this was done. I found this to be simple because it is a task that is included in many of the other labs I have done in the past.

This only takes one command to complete and editing one word in a file.
`sudo vi /etc/ssh/sshd_config` Scroll down and change the value of **Permit Root Login** from "yes" to "no".
Then save the sudoers file. 
![image](https://user-images.githubusercontent.com/43732437/112200986-31d95e00-8be6-11eb-9266-ce6a64a94940.png)

## 2nd
The second goal of this lab was to be able to correctly configure the IP address of the CentOS machine using **nmcli**. In the past, I have only used nmtui to configure the network settings of CentOS machines, so this was something I did not have any experience with. 
To configure the static IP address of the box, there are only a few step. 
1. `nmcli con mod (_interface_) ipv4.addresses 10.0.5.253/8`
2. Restart the network for any changes to take effect using `systemctl restart NetworkManager`

## 3rd
The third goal of this lab was to enable cockpit, which is a new built-in feature in CentOS. 
To enable it, type: `sudo systemctl enable --now cockpit.socket`
Then to access cockpit, type in your Cent machine's ip address into a web browser on the local network, with port 9090. Then login with an account that already exists on the system.

## 4th
The 4th step in the lab was to join the CentOS 8 to the AD domain. This is something I have had to do in previous labs so I am familiar with the process.
**(These steps assume that all of the systems networking information is correctly configured, like DNS server and Default Gateway)**
The first step is to install the necessary packages.
`sudo dnf install realmd sssd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation authselect-compat`
After these tools have been installed, join the domain. `realm join brendan.local -U brendan.mckenney-adm`
It will then ask you for a password, which should be your Domain Admins password.
To verify that the domain was successfully joined, type: `realm list`
It should now display your local domain as the systems domain. 
****

## 5th
The 5th task in this lab was to enable the dashboard feature in Cockpit a join a CentOS 7 machine in order to monitor it through the dashboard. 
First, enable dashboard through your CentOS 8 machine: `dnf install -y cockpit-dashboard && systemctl restart cockpit.socket`
Then, install cockpit on the CentOS 7 machine because CentOS 7 does not come pre-installed with Cockpit.
`sudo yum install cockpit`
Then enable cockpit: `sudo systemctl enable --now cockpit.socket`
Allow cockpit through the system firewall if need: `sudo firewall-cmd --permanent --zone=public --add-service=cockpit`
`sudo firewall-cmd --reload`

Now, go to cockpit through a web browser and click on dashboard. Under the "Servers" section and click the "+" button and type in the IP address of your CentOS 7 machine. If Cockpit was successfully installed and enabled, it should automatically begin displaying information about the CentOS 7 machine in addition to your CentOS 8 machine. 
![image](https://user-images.githubusercontent.com/43732437/112200561-bb3c6080-8be5-11eb-94cc-99e103962243.png)

Fin!