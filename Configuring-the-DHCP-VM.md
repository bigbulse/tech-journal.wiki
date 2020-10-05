**Configuring Network Settings**
1. Open your dhcp01-name vm
2. Login with Root user and default password
3. Run "ifconfig" to verify you have no ip
4. Run "nmtui" 
5. Click "edit connection"
6. Select "ens192" - You can use the tab key to naviagte
7. Change Ipv4 from "automatic" to "manual"
8. Show configuration
9. Address: `10.0.5.3/24`
10. Gateway `10.0.5.2`
11. DNS: `10.0.5.5`
12: Domain: `yourname.local`

13: Double check that "automatically connect" is checked

14. Select "okay"

15. Select "back"

16. Set system hostname: `dhcp01-yourname`

17. Select "ok" then "quit"

18. `systemctl restart network` or `systemctl restart networking` on Ubuntu

19. Type `exit` to reload host



