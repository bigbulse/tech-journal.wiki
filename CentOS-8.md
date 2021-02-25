### Differences 
Centos 8 uses `dnf`instead of `yum`

Supports both OpenJDK 11 and 8

Network manager isn't set up by default.

In order to run `systemctl restart network` you must first set it up

1.`systemctl enable NetworkManager`

2. `systemctl start NetworkManager`

3. `yum install network-scripts`

4. Now you should be good to go