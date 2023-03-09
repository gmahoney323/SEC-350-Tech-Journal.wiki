`sudo yum install dhcp`

config is located at:
`/etc/dhcp/dhcp.conf`

example addition to the dhcp file:

![unnamed](https://user-images.githubusercontent.com/61531185/223912069-eb877277-e329-4738-b852-ab9efdbe282e.png)

start dhcp services:

`systemctl start dhcpd`

`systemctl enable dhcpd`

enable dhcp on the firewall:

`firewall-cmd --add-service=dhcp --permanent`

`firewall-cmd --reload`

`firewall-cmd --list-all`