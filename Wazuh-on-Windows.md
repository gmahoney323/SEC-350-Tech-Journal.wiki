## Firewall changes required for domain join
* create a new port group:

`set firewall group port-group [groupname] port [port]`

* add the following ports: 

`53, 88, 135, 137-139, 389, 445, 464, 646, 3268-3269, 49152-65535, 123`

* create a new firewall rule on LAN-to-MGMT:

```action accept
destination {
  address 172.16.200.11
  group {
    port-group [groupname]
  }
}
protocol tcp_udp
source {
  address 172.16.150.101
}
```


## Important notes
* Not all the ports in the port group are tcp
* Make sure to use tcp_udp for the protocol, or else the domain join will not work