- Used PuTTy to console into switch

Commands

layer 3 routing:
- ip routing

setting vlan ip address
- interface vlan ___
- ip address _insert ip address_ _insert subnet_

Configure trunk ports to the edge switches
- switchport trunk encapsulation dot1q
- switchport trunk allowed vlan x,x,x,x,x,x,x
- switchport mode trunk

Saving memory
- write memory
- copy running-config startup-config

Changing to vlan/interface
- interface vlan ___

naming vlan
- vlan ___
- name ___

Creating DHCP in PT:
- Go to the Services tab and enable DHCP
- Change the Start Address of serverPool to 100 in the last octet
- serverPool is the Default Pool and cannot be removed. 
- You will use this pool for VLAN 1 
- Create a Pool for each of your VLANs
- Default gateway is the router address for that VLAN
- Leave DNS at 0.0.0.0
- Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
- Subnet Mask for that VLAN- get this correct!
- Maximum Users - set this close to the requirements in your Subnet Table
- TFTP leave at 0.0.0.0

Configure DHCP Relay:
- To get DHCP broadcasts from your user VLANs (x, x, x, x), you need to tell the router to forward them to your DHCP server.
- This is done with the "ip helper-address" vlan interface configuration
- On Switch, go into the interface configuration for VLAN x (config t, interface vlan 100)
- Use "ip helper-address" to provide the IP address of the DHCP server
- Repeat steps for each user vlan


