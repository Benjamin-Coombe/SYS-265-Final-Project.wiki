[Home page](https://github.com/Benjamin-Coombe/SYS-265-Final-Project/wiki)

## User Configuration


1. When turning on your machine, you will be prompted to create a password for the built-in administrator.

2. Once you have set up the password, use that account to proceed with further configurations.

## Address Configuration

1. Use the GUI and navigate to the network symbol located in the bottom right corner of the screen.

2. Select your network and access the IPv4 properties/settings.

3. Modify the addresses and DNS servers according to your requirements.




## Adding Active Directory

1. Right-click on "All Servers" and select "Add a Server."

2. Perform a DNS lookup for your DC server's IP address, then add the server.

3. To resolve the Kerberos error, right-click on the server, choose "Manage As," and input your user credentials. This should bring the server online.

4. Ensure to installation of necessary tools and features on the management system such as AD tools.

## Configuring DNS Records

### Steps:

1. Right-click on DNS in the left side menu bar and select "DNS Manager."

2. Within the DNS Manager, navigate to the forward lookup zone.

3. Begin adding AAA records for all your boxes.

4. Create a reverse zone and proceed to create all the PTR records.


## How to Configure Wallpaper GPO through Mgmt1:

### Setting up the shared folder with your wallpaper:

1. Navigate to File Explorer -> Click on "This PC" -> Create a new folder and name it "NewWallpaper".

2. Paste the desired corporate wallpaper into the newly created folder and name it "GPOWallpaper".

3. After placing the image in the folder, exit the folder and right-click on the "NewWallpaper" folder. Select "Properties".

4. Click on the "Sharing" tab -> Click "Advanced Sharing".

5. Check "Share this folder" -> Set the share name as "NewWallpaper" -> Click "OK".

6. After clicking "OK", the Network path should now be set to: `\MGMT1\NewWallpaper`.

### Setting GPO:

1. Navigate to Group Policy Management -> Right-click on `sys265.local` -> Select "Create a GPO in this domain, and Link it here...".

2. Name the new GPO "NWallpaper" -> Click "OK".

3. Your new GPO should now be created.

4. Right-click on "NWallpaper" -> Click "Edit".

5. Click on "User Configuration" -> Click "Policies" -> Click "Administrative Templates" -> Click "Desktop" -> Click "Desktop Wallpaper" on the main panel.

6. Once the new window opens -> Click "Enabled" -> Type in the Wallpaper Name box: `\MGMT1\NewWallpaper\GPOWallpaper` -> Select "Fill" in the Wallpaper Style option.

7. Click "Apply" and then "OK".

8. Close the Group Policy Management Editor and link the GPO to the appropriate organizational unit (OU) that contains the user accounts you want to apply the wallpaper to.

9. Wait for the group policy to propagate to the client computers, or force the update by running `gpupdate /force` on the client computers.

## How to Configure a GPO for Remote Desktop

1. Navigate to Group Policy Management -> Right-click on `sys265.local` -> Select "Create a GPO in this domain, and Link it here..."



2. Name the new GPO "Remote Desktop Policy" -> Click OK



3. Right-click on the new GPO and select "Edit" to open the Group Policy Editor.



4. Navigate to Computer Configuration > Administrative Templates > Windows Components > Remote Desktop Services > Remote Desktop Session Host > Connections. Double-click on "Allow" users to connect remotely using Remote Desktop Services" policy.


5. 
    a. Select the "Enabled" option, and then click on "Show" under "Options."
    b. In the "Show Contents" dialog box, select the "Add" button and add the user or group that should be allowed to connect remotely.
    c. Click OK to save the changes and close the dialog boxes.
    d. Close the Group Policy Editor and link the GPO to the appropriate OU or domain.
    e. Restart the computers you applied the GPO to and now you should be able to remote desktop between the computers.

### Trouble-shooting:

#### Change Firewall Settings

1. Type "allow an app through windows firewall" in the search box and then click the best match one.

2. Click "Change settings" on the top right corner.

3. Find "Remote Desktop" and then check the box under the Private tab. Click OK to save changes.

4. The GPO should now be in effect and the remote desktop connection should work.

#### Allow Remote Desktop Connections If Not Allowed to Computer

1. Press the Win and I key at the same time to open Settings.

2. Click "Update & Security" and then go to the "For developers" section.

3. Find "Change settings to allow remote connections to this computer" in the right panel and then click "Show settings" next to it.

4. Click on the "Remote" tab

5. Check the box next to "Allow Remote Assistance Connections to this Computer." Click Apply and OK to save changes.

6. The remote desktop issue should be fixed now and the GPO can take place.

## Setting up DFS Share:

### Installing roles and features for DFS on mgmt1:

1. Navigate to the Server Manager and then go to the "Add Roles and Features" wizard.
   - Select DFS1 as your server.
   - In server roles, select DFS Replication and DFS Namespaces under File and Storage Services and File and iSCSI Services.
   - Also, install DFS Management Tools.

2. After installation, verify that both DFS Namespaces and Replication, as well as DFS Management Tools, have been successfully installed.

3. Open the DFS Manager -> Create a Namespaces -> Type "mgmt1" into the server section and click Next.


4. In the Namespace Name and Settings option, create a new share and name it "dfsshare" -> Select "Edit settings."

5. In the edit settings popup:
   - Write "mgmt1" in the namespace server box.
   - Select "dfsshare" as the shared folder and note the local path.
   - Select the "All users have read and write permissions" option.


6. Click Next, and then ensure that the Namespace Type is set to "Domain-based namespace" and note the path -> Click Next.


7. Under DFS Management, you should now see that under the Namespaces tab, there is one called `\sys265.local\dfsshare`, and it should be enabled.


8. Click "New Folder..." and then name it "SYS-265 Final" and add the targets "\dfs1.sys265.local\dfs1" and "\dfs2.sys265.local\dfs2" -> then click Add.


9. You should see the following pop up, then click "Yes."


10. Next, go to the "Replicate Folder Wizard." In the Replication group name box, it should be `sys265.local'dfsshare'sys265Final`, and the folder name should say "SYS 265 Final."

12. When selecting your Primary member, you should select DFS1 and select Full mesh.


13. Under Confirmation, you should see that everything says "Success."


14. In DFS Management under Replication, you should now see `sys265.local\dfsshare\sys-265final`.


## Adding User Profiles and Home Directories

### Configure the Group Policy:

1. Create a GPO and then open the Group Policy Management Editor.

2. Navigate to the policy setting "User Configuration > Policies > Windows Settings > Folder Redirection."

3. Right-click the "Documents" folder and select "Properties." -> In the "Target" tab, select "Redirect to the following location."

4. Enter the UNC path to the DFS share as the target path. For example, `\dfs1.sys265.local\dfs1`.

5. Check "Create a folder for each user under the root path."

6. Repeat steps 3-5 for other folders such as Desktop, Downloads, Favorites, etc.

7. After applying all these changes, close out of your tabs. -> then link that GPO to the correct OU that has the right users in it.

8. Apply the Group Policy by going onto the correct accounts on w1 and w2 and then open PowerShell with admin privileges. -> Complete the GPO update by using the command, `gpupdate /force`. Then the computer will ask you if it can logoff, say yes.

9. Log back in and go to File Explorer -> Right-click a folder like Desktop and you should see that the path will now point to the DFS share. You should also see at the bottom of File Explorer once you click on a folder you will see "State: Online" which signifies that it is connected to the DFS share.

10. Another form of verification is to see the user profiles and directories on the DFS share "Explorer". -> Here you can actually see the user's directories and their folders and you can have access to whatever is in those folders.

11. It should be noted that you need to make sure the security privileges are set correctly so the users have access to the DFS share and so the user that you are using on mgmt1 can see and access what is inside the user's directory folder on the DFS share "Explorer".

### Add linux-admins security group & user.

1. Open Server Manager.

2. Open Tools > Active Directory Users and Computers.

3. Navigate to users.

4. Add the user "linuxadmin".

5. Add the security group "linux-admins".

6. Add "linuxadmin" to the "linux-admins" group (go to properties tab of "linux-admins" group).

