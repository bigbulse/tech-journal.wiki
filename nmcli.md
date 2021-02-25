### Network Configuration
Run a quick `ip addr` and determine what your Ethernet is labeled as (ex: ens192, enp0s3, etc)

To add an IP address:
`nmcli con mod ens192 ipv4.addresses ypur_ip_address/24`

Gateway:
` nmcli con mod ens192 ipv4.gateway gw_ip_address`

DNS:
`nmcli con mod ens192 ipv4.dns “address_goes_here”`

DHCP:
`nmcli con mod ens192 ipv4.method manual`

**SAVE**
`nmcli con up ens192`