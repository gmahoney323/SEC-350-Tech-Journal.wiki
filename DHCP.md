`sudo yum install dhcp`

config is located at:
`/etc/dhcp/dhcp.conf`

example addition to the dhcp file:
![](https://lh3.googleusercontent.com/keep-bbsk/AJ5RgYBTcECjmB4mNy6j_NgxnyI245tYYL4VNgcmxh1SFdvcIw7hctHZ-GstVI6UH8G8HRC3c0ExgjEn-mMZymXX8KC7hxbnal928OoEXuaoizZOPxs=s512)

start dhcp services:

`systemctl start dhcpd`

`systemctl enable dhcpd`

enable dhcp on the firewall:

`firewall-cmd --add-service=dhcp --permanent`

`firewall-cmd --reload`

`firewall-cmd --list-all`