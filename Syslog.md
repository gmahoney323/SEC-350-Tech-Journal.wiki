* Install rsyslog on both the logging and sending server.

`sudo yum install rsyslog`

* Allow UDP and TCP traffic on port 514 on the logging system.

`firewall-cmd --permanent --zone=public --add-port=514/tcp`

`firewall-cmd --permanent --zone=public --add-port=514/udp`

* Edit /etc/rsyslog.conf file to uncomment the parameters related to port 514
* Create a conf file under /etc/rsyslog
* Restart rsyslog and send a test message to ensure it is working

`sudo systemctl restart rsyslog`

`logger -t test Test`

# Drop-in File configuration

* New config allows dynamic file naming
* * Files will be named base on hostname, date, and process name.
* * RemoteDevice ruleset uses dynamic template configuration called DynFile