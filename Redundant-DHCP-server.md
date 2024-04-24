```sudo yum install dhcp```

```sudo nano /etc/dhcp/dhcpd.conf```

### Paste the following config files to their respective machines and save changes

[dhcp01-final](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/blob/main/dhcp01-final/dhcpd.conf)

[dhcp02-final](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/blob/main/dhcp02-final/dhcpd.conf)


### Restart DHCP service:

```sudo systemctl restart dhcpd```

### Enable DHCPD to run on startup: 

```sudo systemctl enable dhcpd```

### Add DHCP rule to the firewall and reload it

```firewall-cmd --add-service=dhcp --permanent``` 

```firewall-cmd --reload```

