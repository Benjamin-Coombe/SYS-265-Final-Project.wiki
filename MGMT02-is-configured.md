# Set up Connectivity

```cd /etc/neplan``` 

nano [00-installer-config.yaml](https://github.com/tmansfield42/Tech-Journal/blob/main/SYS265/docker01/00-installer-config.yaml)  and paste the linked config in there. Edit the domain name to be final.local

```sudo netplan apply```

```sudo hostnamectl set-hostname <hostname>```

# Join domain

```sudo apt -y install realmd libnss-sss libpam-sss sssd sssd-tools adcli samba-common-bin oddjob oddjob-mkhomedir packagekit```

```sudo realm join -U final-adm final.local```