### Commands to navigate different modes on a Cisco Switch/Router (enable, config t...) and how you know what mode you are in

If terminal reads Router> type enable to enter Router#
- Under Router> you're allowed to do ping, show, enable, etc...

If terminal reads Router# type config to enter Router(config)#
- Under Router# you're allowed to do all User EXEC Commands, debug commands, reload, configure(config), etc...

If terminal reads Router(config)# view the Official Guide because config branches into 3 different sections.
- Under Router(config)# you're allowed to do hostname, enable secret, ip route, interface (ethernet, serial, bri, etc...), router (rip, ospf, igrp, etc...), line (vty, console, etc...)

### Commands to create VLANS on switch
- Switch(config)# vlan 100 
- Switch(config-vlan)# name student

### Setting access and trunk ports on switch
- For this to work you must select an interface using Switch(config)# interface range FastEthernet 0/{port}
- For an individual port type Switch(config-if)# switchport 'access or trunk' vlan {port}
- Configure interfaces in "ranges"
       - in 'Config' mode type Switch(config)# interface range FastEthernet 0/{start port}-{stop port}

### IP Routing
- To turn on routing on multilayer switch type Router(config)ip routing
- To enter vlan mode Router(config) interface vlan 100
- To set the ip address and subnet for vlan 100 Router(config-if) ip address {ip} {subnet}