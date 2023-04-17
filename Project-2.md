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

### Windows
* Download and install the exe from the wireguard website
* Open program, create a blank tunnel
* Change the body of the tunnel to be the following:
```[Interface]
ListenPort = 51820
PrivateKey = (private key here)
Address = 10.0.99.100/32
[Peer]
PublicKey = (peer's public key here)
AllowedIPs = 10.0.99.1/32, 172.16.200.0/28
Endpoint = 10.0.17.115:51820
```
## Creating the Firewall rules
### edge01
### VPN-to-LAN
```
default-action drop
enable-default-log
rule 1 {
  action accept
  destination {
    address 172.16.200.11
  }
  source {
    address 10.0.99.100
  }
}
```

### LAN-to-VPN
```show firewall name LAN-TO-VPN
default-action drop
enable-default-log
rule 1 {
  action accept
  state {
    established enable
  }
}
```

### Zone-policy
```from LAN {
  firewall {
    name LAN-TO-VPN
  }
}
interface wg0
```
### LAN from VPN
```
firewall {
  name VPN-to-LAN
}
```

## fw-mgmt
```show firewall name LAN-TO-MGMT rule 30
action accept
destination {
  address 172.16.200.11
  port 3389
}
protocol tcp
source {
  address 10.0.99.100
}
```

# Final Steps
* Ensure the interface is up on the firewall
* Click activate on the configured tunnel in the windows wireguard client