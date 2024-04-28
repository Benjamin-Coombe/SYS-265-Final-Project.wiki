# Setting up Domain Controller 1

1. Set the password

2. ```sconfig``` 

-  Select 8 for Network Settings then Select 1 for Network adapter 1

- IP address is 172.16.1.12, subnet mask is 255.255.255.0, DHCP false, Default gateway 172.16.1.2, preferred DNS is 127.0.0.1 (loopback address). No alternate DNS.

- Save and navigate back to the main sconfig page
---

3. Select 1 for Domain/Workgroup

- Change the system's hostname to dc01-final. 

- Restart the VM.

---

1. ```powershell```

2. ```Install-WindowsFeature AD-Domain-Services-IncludeMangementTools```

3. ```Install-ADDSForest -DomainName sys265.local```