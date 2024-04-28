# Set up DHCP secondary server


1. Using ```nmtui```, change IP to 172.16.1.11/24, default gateway is 172.16.1.2 with DNS servers being 172.16.1.12 & 172.16.1.13. Search domain is final.local

2. Save & change hostname to dhcp02-final

3. ```systemctl reboot```

---

### Install DHCP service

1. ```sudo yum install dhcp```

2. ```sudo nano /etc/dhcp/dhcpd.conf```

3. paste [dhcpd.conf](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/blob/main/dhcp02-final/dhcpd.conf) and save the file.

---

1. ```systemctl restart dhcpd```

2. ```sudo systemctl enable dhcpd```

3. ```firewall-cmd --add-service=dhcp --permanent```

4. ```firewall-cmd --reload```
