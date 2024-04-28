# Firewall Setup 

### Below are numbered steps in order of how to set up a pfSense firewall.


1. Take a snapshot of the VM

2. Connect VM to 2 Network adapters, one for the WAN and the other for the LAN

3. On the main screen, press 1 to Assign Interfaces.

- Do not configure VLANs now

- The WAN interface name should have the same MAC address as the WAN network adapter

- The LAN interface name should have the same MAC address as the LAN network adapter

4. Once finished, Select 2 to Set interface IP addresses.

5. For WAN:
- Do not use DHCP for the WAN IPv4 address, the static IP is 10.0.17.126

- We are using a 24 bit subnet mask

- For the WAN, our upstream gateway is 10.0.17.2

- Use the gateway as your IPv4 name server as well

- We will not be using IPv6, respond no when asked about DHCP.

- Press to bypass IPv6 configuration

- When asked about HTTP for the GUI, respond no

