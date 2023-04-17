## Wireguard Installation

### Linux installation (firewall edge01):

`sudo apt install wireguard`

* Create the VPN interface on the firewall

`set interfaces wireguard wg0 address 10.0.99.1/24`

`set interfaces wireguard wg0 peer [system] allowed-ips 10.0.99.100/32`

`set interfaces wireguard wg0 peer [system] public-key [public-key]`

`set interfaces wireguard wg0 port 51280`

`run generate pki wireguard key-pair install interface wg0`

* Make sure to save the public key
* Commit and save
