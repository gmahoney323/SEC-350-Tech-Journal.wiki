* To enable logs, the following line must be commented out on each xubuntu in /etc/rsyslog.conf:

`$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`

* However, the config file may vary depending on the version of rsyslog.
* The following line must be commented out on different versions, such as rocky linux:

`module(load="buildin:omfile" Template="RSYSLOG_TraditionalFileFormat")`

* To test whether the changes went through, perform this command:

`sudo cat /var/log/syslog | grep whattimeisit`

* A proper timestamp will look like this: 

`2023-01-21T19:10:09.737696-05:00 rw01-hermione test: whattimeisit2`