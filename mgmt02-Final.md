[Home page](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/wiki)


## User Configuration

### Steps: 
1. Once logged in using default credentials, create a sudo user with the following commands:
   - Creates user: `adduser <name>`
   - Creates password: `<enter password>`
   - Adds sudo privileges to the user: `usermod -aG sudo <name>`
   - Switches the user to your newly made sudo user: `su - <name>`
   

## Hostname Configuration:

1. Use vi editor to locate and open the file, "/etc/hostname".
   - Open this with sudo permissions and then edit the hostname there to the one you want: `sudo vi /etc/hostname`
   - Quit and save file: `:wq`


## Netplan File Configuration:

1. Use the vi editor and locate the file "/etc/netplan/00-installer-config.yaml".
   - Change and configure the netplan file with the addresses and information that you have.


2. After you finish editing the netplan file, make sure to save and quit(:wq) and then use the command: "sudo netplan apply", so the changes will be applied.

## Ansible Controller and Nodes Configuration

1. First, make a deployer account on all machines you want to control with the same account name and password.
2. Create a /etc/sudoers.d/sys265 file on all these machines, in there you will make sure that all deployer accounts do not need passwords.


3. Next, as your deployer user on our controller box (MGMT2) we want to create an RSA keypair with a passphrase private key and using ssh-copy-id we will add this public key just generate to the accounts we want to control.


4. After running that command it will ask you if you would like to connect to whatever box you are moving the key onto and then ask for a password for that key.

5. Once you are done that all you have to do is run the following command:
   "ssh-add -t 14400" enter in your password that you entered when you created your keys and from there you can ssh passwordless into the boxes on which you sent your public key to.

## Ansible Service Installation

1. First thing to do is download a package in your roles sub directory we created inside of our ansible directory

2. From there we have to create our .yml playbook for this to be configured to a server

3. Now we have to run this playbook 

This will install the server onto your target host and from there you can go to our windows workstation and browse to the server through the ip address.

Here's the documentation formatted in GitHub Markdown:


## Installing apt-packages with ansible

1. First thing we want to do is create our playbook in the same directory as before and configure it (watch out for syntax errors).


2. Now we want to run this playbook so that it will install the apt package to our intended destination.

## Installing Yum Packages with Ansible

1. Same thing as before we want to create another playbook in the same directory for our target host

2. From there you do the same thing as before when running a playbook just make sure you specify the playbook you want to run

3. To make sure that it was installed go to your box or SSH into it either one will work and do the following command. `yum info`


## Adding new user with Ansible

1. Again, add this new .yml file into the same directory as before and configure it.


2. Now to run it we would do the same thing as before.


3. Now to check for the new user we are going to head over to util 1 and type the command "cat /etc/passwd" and at the very bottom you will see your new user.


## Add new Windows domain user with Ansible

1. First, we want to download a certain module to use and that is called the "ansible.windows" ansible module. From there we can configure our .yml file in the same directory as before.
   ```yaml
   - name: Windows Domain User Creation
     hosts: windows
     gather_facts: no
     tasks:
       - name: Create User testuser
         win_shell: New-ADUser -Name "testuser" -AccountPassword (ConvertTo-SecureString "SYS265Admin" -AsPlainText -Force) -Enabled $true -UserPrincipalName "testuser@sys265.local" -PasswordNeverExpires $true -Path "CN=Users,DC=sys265,DC=local"
   ```

2. Then you have to install ansible on the windows box that you are targeting which is mgmt1 for us. All you have to do is install chocolatey then from there use the choco command to install ansible.
   ```
   choco install ansible
   ```

3. Now once both systems have ansible you can run the playbook as we do before.
   ```
   ansible-playbook -i inventory.txt specific_file.yml
   ```

4. Now you can check your OU and your user will be added.

