# Firewall Setup 

### Below are numbered steps in order of how to set up a pfSense firewall.


1. Take a snapshot of the VM

2. Connect VM to 2 Network adapters, one for the WAN and the other for the LAN
---
3. On the main screen, press 1 to Assign Interfaces.

- Do not configure VLANs now

- The WAN interface name should have the same MAC address as the WAN network adapter

- The LAN interface name should have the same MAC address as the LAN network adapter
---
4. Once finished, Select 2 to Set interface IP addresses.

5. For WAN:
- Do not use DHCP for the WAN IPv4 address, the static IP is 10.0.17.126

- We are using a 24 bit subnet mask

- For the WAN, our upstream gateway is 10.0.17.2

- Use the gateway as your IPv4 name server as well

- We will not be using IPv6, respond no when asked about DHCP.

- Press to bypass IPv6 configuration

- When asked about HTTP for the GUI, respond no

---
6. Select 2 to configure IP addresses

7. Select 2 again to pick LAN

- We are not using DHCP

- Our LAN IP Address is 172.16.1.2 

- We are using a 24 bit subnet mask

- You do not have an upstream LAN gateway (you are the gateway for the LAN).

- Press to bypass IPv6 configuration

- Do not enable a LAN DHCP Server

- Do not revert to HTTP

---

8. On wks01-final, give a static IP within the 24 bit subnet

9. Navigate to the router's default page (type 172.16.1.2 in browser). Default login creds are admin pfsense

--- 
### THE FOLLOWING ARE SCREENS WHICH MUST BE EDITED/CHANGED FROM DEFAULT VALUES, IF A PAGE IS NOT MENTIONED IT DOES NOT NEED TO BE CHANGED

- Skip over the wizard and leave the setting checked to override the DNS server on PPP/WAN

- System Wizard General Information:

- Hostname: fw01-final

- Domain: final.local

- Primary DNS: 8.8.8.8

- System Wizard: Configure WAN Interface > RFC1918 Networks: Uncheck "Block private networks from entering via WAN"

- System / User Manager: Set Root Password > Up to you. If you set it, then you need to remember it!


