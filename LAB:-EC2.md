# LAB: EC2

This lab is the initial configuration of our AWS EC2 environments. It involved configuring and initializing two VM's in AWS.

## RHEL EC2 Configuration
The first EC2 to be configured was a RHEL instance. This was done by finding the Free Tier eligible RHEL instance on the first page of available OS's for the VMs.

We were also required to access the RHEL VM by public/private key instead of a simple username and password combination. This is something I had not done before in the past, although I do have experience initializing and working with VM's in AWS and Azure. 
When configuring the VM, the .pem file must be downloaded in order to access the VM once it is initialized. 
> It is important to download the file and keep it in a safe place. Once the .pem file is downloaded, it cannot be downloaded again from AWS.

To SSH into this new VM, you can use the terminal of your choice. For me, I used Command Prompt on my Windows 10 system because my .pem file was saved to my desktop on this system.
Log into the RHEL system by using the default username `ec2-user` and the .pem file that was downloaded from the AWS console. 
![image](https://user-images.githubusercontent.com/43732437/108397197-b7cc4880-71e5-11eb-907c-462cad5b5796.png)

# Windows Server EC2 Configuration

The second system in this lab is a Windows Server 2019 VM. This is also a relatively simple configuration. 
There are a few things that must be done to ensure the VM is setup smoothly.
1. Make sure RDP port 3389 is open on the newly initialized VM in order to access over RDP
2. Once the VM is configured and initialized, check the checkbox next to Windows Server 2019
2a. Click Actions > Security > Get Windows Password
3. Upload the Key pair you downloaded to your computer in order to access your RHEL VM created above and click Decrypt Password
4. Note the username and password for the Window System

Access the Windows Server VM using RDC or Remote Desktop Connection on a windows 10 machine. 
![image](https://user-images.githubusercontent.com/43732437/108398212-c404d580-71e6-11eb-8770-09df99afcace.png)

The **Computer** field should contain the IP address of the VM. If there is no username field, click on Show Options in the bottom left of the window.

Type in the default username (Administrator). You will be prompted for the password once you connect. 

![image](https://user-images.githubusercontent.com/43732437/108399157-d59aad00-71e7-11eb-9d16-e02620dabba6.png)

## Reflection

I have used AWS in the past. I experimented with it for my SysAdmin 1 Final Project but did not end up using it. Since then, it has been updated to have a different look. I found that I was still able to remember how to most of the things involved in this lab so that made it go very smoothly. 

