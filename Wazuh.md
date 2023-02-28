# Overview
* Web frontend for logging server
* Sections for security events, notifications for failed logins, and more

# Installation
### Local Install
* Run command to install locally

`wget https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a`

* log in to wazuh client with the default credentials
* username: admin
* password: generated for you on install

### Web Setup
* Go to the groups section and create a new group called "linux"
* Deploy a new CentOS 6 x86_64 agent with the address 172.16.200.10, under group linux
* a command will be provided to start the service on your web server
* config file is saved locally under /var/ossec/etc/ossec.conf
