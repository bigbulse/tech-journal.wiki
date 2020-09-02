**Assigning Interfaces**
1. Double check that within vSphere, fw01 Network adapter 1 is set to SYS255-02-WAN and adapter 2 is set to SYS255-02-LAN-name
2. Enter "1" in fw01 virtual machine
3. Verify that the MAC address listed for em0 matches the MAC for WAN and the MAC address listed for em1 matches the MAC for LAN.
4. Proceed. If correct, should read as:
> WAN -> em0
>
> LAN -> em1
