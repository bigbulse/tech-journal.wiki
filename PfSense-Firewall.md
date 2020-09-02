**Assigning Interfaces**
1. Double check that within vSphere, fw01 Network adapter 1 is set to SYS255-02-WAN and adapter 2 is set to SYS255-02-LAN-name
2. Enter "1" in fw01 virtual machine
3. Verify that the MAC address listed for em0 matches the MAC for WAN and the MAC address listed for em1 matches the MAC for LAN.
4. Proceed. If correct, should read as:
> WAN -> em0
>
> LAN -> em1

**Setting interface IP address**

WAN:
1. Enter "2" in fw01 virtual machine
2. Select the WAN interface
3. DO NOT configure DHCP.
4. Configure IPv4. Address: 10.0.17.100 /24
5. Gateway: 10.0.17.2. Use this as IPv4 name server.
6. Do not use  HTTP for the GUI. 

LAN:
1. Enter "2" in fw01 virtual machine
2. Select the LAN interface
3. DO NOT configure DHCP.
4. LAN IP address: 10.0.5.2.
5. Select "no" on everything else.