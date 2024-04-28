## Windows

### GUI
1. First login to your system, on the Champlain VM's the default username and password is `champuser` and `Ch@mpl@1n!22`
2. Once you are signed in navigate to the Network and Internet section in the Windows settings, specifically the Ethernet section
3. Click on change adapter options, double click on your ethernet adapter then click on properties
4. Find Internet Protocol Version 4 (TCP/IPv4) click on that and then go to properties
5. Click on the "Use following IP addresses circle and then manually enter all of the information that you want to enter
### No GUI
1. First login to your system, on the Champlain VM's the default username and password is `champuser` and `Ch@mpl@1n!22`
2. Next once you see the command line type the command `sconfig` this will bring up an interface with multiple options, in our case we want to hit 8 to get to network configuration
3. Follow the steps for the desired configuration.

***

## Linux

### Centos
1. First login to your system, on the Champlain VM's the default username and password is `root` and `Ch@mpl@1n!22`
2. Next once you see the command line type the command `nmtui` this will bring up an interface
3. Navigate to edit connection then type in your desired configuration 
### Ubuntu
1. First login to your system, on the Champlain VM's the default username and password is `champuser` and `Ch@mpl@1n!22`
2. Once logged in navigate to the `/etc/netplan` directory 
3. If you do not see any files, you can create one. The name could be anything, but by convention, it should start with a number like 01- and end with .yaml. The beginning number sets the priority of the network configuration the highest priority is 00
4. Enter this code and modify it to your needs. [Base Code for Ubuntu Configuration](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/blob/main/00-network-manager-all.yaml)
5. Save and exit the file and restart your network

***
## Misc

### FreeBSD aka FW
Yada yada

### DHCP
yada yada

-B.C
