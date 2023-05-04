## Overview
This is the documentation for Project 3 of SEC-350. For this project, I chose to look at the threat group DragonOK. DragonOK is a Chinese group that uses primarily email phishing to target Japanese businesses and install a variety of malware, from RATs to extracting sensitive information via email attachments.

## VirusTotal
My method of choice for stopping this type of attack is to scan files downloaded from email automatically using VirusTotal's API for Wazuh. Every time the user downloads a new file to their system via email, a syscheck is run on the downloads directory. The hash obtained from the scanned file is then sent to VirusTotal's database, where it is compared with their known malicious programs. For the purposes of this test I will be using the EICAR test file, which is an intentional false positive for use in testing antivirus software. There is no malicious code in the file itself.

## Installation
* Create an apikey on [VirusTotal's website](https://virustotal.com),
* Edit the /var/ossec/etc/ossec.conf file on the **manager** to add a new integration for VirusTotal
```
<integration>
  <name>virustotal</name>
  <api_key>API_KEY</api_key> <!-- Replace with your VirusTotal API key -->
  <group>syscheck</group>
  <alert_format>json</alert_format>
</integration>
```

* The group tag for syscheck can be replaced with a rule_id tag if just one rule or a group of rules is all you want to track.
* For instance, rule id 554 is 'file created'.
* Make the following addition to both the ossec.conf files on the **agent** and the **manager**:
```
<syscheck>
  <directories check_all="yes" realtime="yes">/home/[user]/Downloads</directories>
</syscheck>
```
* This causes syscheck to run a check every time the Downloads directory is updated, rather than the default of once every 12 hours.
* Restart both the wazuh-manager and wazuh-agent services to make these changes

On the manager:

`systemctl restart wazuh-manager`

On the agent:

`systemctl restart wazuh-agent`

* On the Wazuh GUI, go into the modules page under Settings -> Modules
* Enable the VirusTotal module

## Generating an Alert
* On the agent, download the EICAR test file from the [EICAR website](https://www.eicar.org/download-anti-malware-testfile/)
* This is a file that is harmless but is intentionally flagged as a virus by VirusTotal.
* Multiple alerts will be generated in Wazuh:
  * Under the security tab, alerts for the downloading of a new unrecognized file and its deletion will be created by syscheck
  * In the VirusTotal module tab, details on the malware downloaded will be logged
