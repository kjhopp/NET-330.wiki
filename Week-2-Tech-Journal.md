# Lab 2-1 Subnet Design
* `(config)ip routing` -- turns on routing on multilayer switches
* `(config)interface vlan 100` -- brings you into vlan interface config mode
* `(config-if)ip address 10.25.100.1 255.255.255.0` -- set the ip address of 10.25.100.1 for vlan 100 on a routing switch
* This only needs to be set on the router-switch acting as the gateway for the vlan
## Setting access and trunk ports on switch
* Go under the Ethernet 0/1 and Ethernet 0/2 and any other Ethernet Port you want to be Trunk and click on the drop down menu and select Trunk instead of Access
## Configure interfaces in "ranges"
* `(config)interface range FastEthernet 0/x-y` -- let's you configure multiple ports at one time
* `(config-if-range)switchport access vlan x` -- defines the vlan for all ports in the range 