## This page serves as an official acknowledgement of the start of SYS-265 

### Environmental Configuration
 **ALWAYS** change network to the personal LAN unless otherwise specified
* WAN - 10.0.17.103/24
* Default Gateway - 10.0.5.2
* DNS - 10.0.5.2
* fw01-blaise - 10.0.5.2/24
* ad01-blaise - 10.0.5.5/24
* MGMt01-blaise - 10.0.5.10/24
* wks01-blaisenotter - 10.0.5.100/24

### Enumerating A or PTR records

`Get-dnsServerResourceRecord -ZoneName blaise.local -ComputerName ad01-blaise -RRType A`

`Get-dnsServerResourceRecord -ZoneName "5.0.10.in-addr.arpa" -ComputerName ad01-blaise -RRType PTR`
