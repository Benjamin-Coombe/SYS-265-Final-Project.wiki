[Home page](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/wiki)

## Steps:

sconfig

Select 8 -> then select 1 -> then select 1 -> now input your ip address(172.16.1.6) and subnet(255.255.255.0)

Next select 2 and input DNS server address(172.16.1.12) and then input address for alternate DNS server(172.16.1.13).

Then select 4 to return to the main menu and then select 1 to set the domain(sys265.local) -> enter the user(sys265.local\Administrator) and then enter your top secret password.

When the computer asks if you want to change your computer's name become restarting, say yes and change the name to dfs1 -> then enter the user(sys265.local\Administrator)now you can restart the computer when prompted to.

## Adding the server to server manager

Navigate to management1 and add the server by right clicking all servers on the left side menu bar ->then dns lookup dfs1 and add the server

In order to fix the Kerberos error, right click the server and hit "manage as" then input the domain user(sys265.local\Administrator) and the password

The error should go away and the dfs1 server should be online now