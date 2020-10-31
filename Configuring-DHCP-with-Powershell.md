# Installing DHCP on the server
You can do this one of two ways:
1. Click on the server in [Server Manager](https://github.com/bigbulse/tech-journal/wiki/Installing-DHCP-with-Server-Manager), add roles and features, add the DHCP role and features 

OR

2. Open a powershell and type: `Install-WindowsFeature -Name 'DHCP' –IncludeManagementTools`

## Open up a powershell on the DHCP server 
Do this either through right clicking on the Server in Server Manager or type `start powershell` in cmd


## Configuring DHCP with powershell
After DHCP is installed, run the following command in powershell:

`Add-DhcpServerV4Scope -Name "DHCP Scope" -StartRange x.x.x.150 -EndRange x.x.x.200 -SubnetMask 255.255.255.0`

(Where X is your network address and subnet)

Next, add your DNS and gateway:
`Set-DhcpServerV4OptionValue -DnsServer x.x.x.x -Router x.x.x.x`

Now add your lease duration. This will change depending on the context of the lease
*Note: ScopeID is the DNS

`Set-DhcpServerv4Scope -ScopeId x.x.x.x -LeaseDuration 1.00:00:00`

RESET SERVER:

 `restart-service dhcpserver`

IF THAT DOESN'T WORK JUST REBOOT THE MACHINE