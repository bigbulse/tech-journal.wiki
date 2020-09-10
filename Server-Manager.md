**Configuring the Local Server:**
Assign the IP Address, Netmask, Gateway, and DNS. Then make sure that the PC is discoverable for other systems on the LAN. (This should pop up in a window). Then set the computer name for ease of access.Then reboot. 


**Checking Connectivity**
1. Open powershell
2. Type "whoami"
3. ping google.com


**Setting up ADDS Role**
1. Open the server manager. (top right, labeled "manager")
2. Select Active Directory Domain Services->Add Features.  Pick Active Directory Domain Services
3. Choose the restart destination server option and select yes on the confirmation dialog.  
4. Installation may take some time


**Role Promotion**
1. Select the link to Promote this server to a domain controller.  Make sure a hostname is set.
2. Create a new forest. Name it name.local
3. Enter a DSRM password. This is for recovery usage.


