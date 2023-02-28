# Changing a password

`set system login user [username] authentication plaintext-password [password]`

* Authpriv messages are stored in /var/log/auth.log or /var/log/secure
* To forward a log to a remote syslog server, the config file can be edited to allow forwarding.
* The simplest forwarding action is as follows

`action(type="omfwd" target="[address]" port="[port]" protocol="tcp")`

# Reflections
* wget may be helpful should curl not work
