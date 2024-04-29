[Home page](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/wiki)

## **util1 Configuration**
1. Our Util box is a CentOS 7 Operating System so we are pretty familiar with it
2. First we want to create a named user “useradd final”
3. Then give it a password “passwd final”
4. Then add it as a sudo user “usermod -aG wheel final”
5. Then we need to set up our internet connection and we will do this through nmtui
6. “Nmtui”
7. “Edit Connection”
8. Change IPv4 to manual then go to show
9. Ip address = 172.16.1.15/24
10. Gateway = 172.16.1.2
11. Add two DNS servers
12. DNS server 1 = 172.16.1.12
13. DNS server 2 = 172.16.1.13
14. Add search Domain = final.local
15. Hit ok then change system hostname in our case we changed it to util1
16. “Systemctl restart network”
17. “Systemctl status network” to see if it is running
18. Then we add our records into our dns manager on mgmt1 and we are then connected to the internet

## Domain Join Util
[How to domain join Util](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/wiki/Util-is-Domain-Joined)
