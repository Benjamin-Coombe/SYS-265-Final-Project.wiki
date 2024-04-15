1.sudo yum install dhcp

2.sudo nano /etc/dhcp/dhcpd.conf

3.Paste the following config and save changes

[DHCP Redundancy Server Config](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/blob/main/dhcpd.conf)

4.Restart DHCPD: sudo systemctl restart dhcpd

5.Enable DHCPD to run automatically: sudo systemctl enable dhcpd

6.Add DHCP rule to the firewall and reload it firewall-cmd --add-service=dhcp --permanent, firewall-cmd --reload

-B.C