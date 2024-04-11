1. To join a linux system to a windows active directory you need to install realmd. To do this type the following command to install the required packages to join the AD `sudo yum install -y realmd samba samba-common oddjob oddjob-mkhomedir sssd`

2. Next to actually join the domain we used the following command `sudo realm join --user=final-adm@final.local final.local` when done correctly you should be prompted for the accounts password, type that in and hit enter.

3. To check if you are properly domain joined use the command `realm list` It should look something like the following picture.
![Screenshot 2024-04-11 120908](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/assets/113048498/8d0b8e67-2c04-4356-878c-e6e287f345bf)

Also check your active directory users and computers to see if your systems hostname is there similar to this picture


![image](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/assets/113048498/02ea19a2-8635-48da-aad6-1dafdf5d9985)


***

## Issues encountered
For whatever reason when trying to download realmd and its required packages I was getting this error `Could not retrieve mirrorlist http://mirrorlist.centos.org/?release=7&arch=x86_64&repo=os&infra=stock error was 14: curl#6 - "Could not resolve host: mirrorlist.centos.org; Unknown error"`
I did research and from what I found the issue was based around networking, doing basic networking tests like pinging the default gateway, using hostnames to ping local systems and pinging and using `nslookup `against google's ip address and google.com presented no issue. I checked `/etc/resolv.conf` to see if our name servers were there and they were. I then eventually ran the command `yum repolist all` to see if the repositories were installed properly and that somehow fixed the issue.

-B.C