# Setting up Domain Controller 2

1. Set the password

2. ```sconfig``` 

-  Select 8 for Network Settings then Select 1 for Network adapter 1

- IP address is 172.16.1.13, subnet mask is 255.255.255.0, DHCP false, Default gateway 172.16.1.2, preferred DNS is 172.16.1.12. Alternate DNS is 127.0.0.1.

- Save and navigate back to the main sconfig page
---

3. Select 1 for Domain/Workgroup

- Join the final.local with final-adm credentials. This will prompt you to change the system's hostname. Change it to dc02-final. 

- Restart the VM.

---

### Server Manager (mgmt01-final)

1. Install ADDS Role on dc02-final

- Promote to Domain Controller when prompted. Click "Add a domain controller to an existing domain"

2. Navigate to Additional options and select dc01-final to replicate from.

3. Navigate to Active Directory Users and Computers and verify dc02-final is a domain controller.


