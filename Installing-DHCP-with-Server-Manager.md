### Determine the Server you wish to make into a DHCP server
-Make note of it's IP address
-Make note of DNS server and default gateway

## Installing
1. Right click on the server in server manager
2. Click "Add Roles and Features" 
3. Select the DHCP Server role
4. Select the DHCP Server Tools Feature, under Remote Server Administration Tools
5. Install
6. Click "Complete DHCP configuration" 
7. Add Authorized Domain Admin
8. Commit

## Configuring
1. Click 'Tools'-> DHCP
2. Expand 'IPv4'
3. Add a new scope
4. Click 'Action'-> 'New Scope'
5. Name the Scope
6. Specify the address range and add subnet mask
7. Add exclusions if needed
8. Enter the lease duration. This changes depending on the context. Use 1 day if you are unsure
9. Click "Yes, i want to configure DHCP options"
10. Enter the Default Gateway
11. Add the DNS 
12. Enter the WIN server if you have it
13. Activate the scope



