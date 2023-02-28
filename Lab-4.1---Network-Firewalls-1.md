## Updating VYOS
* Create new firewall zones for each of the interfaces on your network

`set zone-policy zone [WAN/LAN/DMZ] interface [ethx]`

* Enable default drop and default logs

`set firewall name [WAN/LAN/DMZ]-to-[WAN/LAN/DMZ] default-action drop`

`set firewall name [WAN/LAN/DMZ]-to-[WAN/LAN/DMZ] enable-default-log`

* Set zones for each firewall

`set zone-policy zone [WAN/LAN/DMZ] from [WAN/LAN/DMZ] name [WAN/LAN/DMZ]-to-[WAN/LAN/DMZ]`

## Creating new firewall rules
* New rules can be created for each firewall
* rule 1 is usually reserved for allowing established connections back out again
* rules numbered in intervals of 10

`set firewall name [name] rule [n] [rule]`

## Debugging firewall rules
* Make sure the rules are assigned to the proper firewall
* Important: Make sure the firewalls are assigned to the proper interfaces
* Useful links:
* https://docs.vyos.io/en/equuleus/configuration/firewall/index.html

## Exporting VYOS configurations
* Run this command:

`show configuration commands | grep -v "syslog global\|ntp\|login\|console\|config\|hw-id\|loopback\|conntrack" > output.txt`

* use scp to send the output.txt file to the desired system

`scp output.txt user@127.0.0.1:home/user`
