## Differences in adding users

**Ubuntu** - 

```adduser <user>```

```usermod -aG sudo <user>```

**CentOS 7 & Rocky** -

```useradd <user>```

```usermod -aG wheel <user>```


**Create users 'deployer' on all systems with the same password, I used 'ansible' for the password.**

refer to my [00-installer-config.yaml](https://github.com/tmansfield42/Tech-Journal/blob/main/SYS265/docker01/00-installer-config.yaml) file for Ubuntu setup, CentOS & Rocky just uses nmtui for network setup.


## Installing Ansible

**On controller-yourname type:**

```sudo apt install ansible sshpass python3-paramiko```

## Preparing Hosts for Automation

- ```ssh-keygen -t rsa -C "sys265"``` - **Generates an RSA keypair. Make sure to include a passphrase.** Do this on the controller

- ```ssh-copy-id user@hostname.example.com``` - **Copies the public key over to ansible1 and ansible2 machines**

- ```eval $(ssh-agent)``` - **Tests to see if ssh-agent is running, and if not, it will run it.**

- ```ssh-add -t 14400``` -  **Adds a lifetime of 14400 seconds to not have to use RSA passphrase**