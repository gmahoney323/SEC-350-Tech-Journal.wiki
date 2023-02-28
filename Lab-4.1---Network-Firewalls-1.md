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
