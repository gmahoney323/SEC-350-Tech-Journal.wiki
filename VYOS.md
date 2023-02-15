* VYOS - debian-based server operating system
* Features a configuration mode that allows the administrator to make changes to server properties. Configuration mode unlocks useful commands such as some of the ones below:

`configure:
Enter configuration mode. Enables the use of commands to change the config of the server.

	commit:	

                Commit any changes you have made in configuration mode.
	
        save:

		Finalize the commits made in configuration mode.

	exit:

		Leave configuration mode.

        show nat:

	Show configured NAT details on your system.`

* Setting hostname in configuration mode:

`       configure

	set system host-name fw1-grant

	commit

	save

	exit`

* Setting descriptions for interfaces in configuration mode:

`	configure

	set interfaces ethernet eth0 description SEC350-WAN

	commit

	save

	exit
`

* Create an NAT rule

`	set nat source rule xy description "Your description here"

	set nat source rule xy outbound-interface ethX

	set nat source rule xy source address 172.16.50.0/29

	set nat source rule xy translation address masquerade

	commit

	save

	exit`

* Configure DNS forwarding

`	set service dns forwarding listen-address 172.16.50.2

	set service dns forwarding allow-from 172.16.50.0/29

	set service dns forwarding system

	commit

	save`

