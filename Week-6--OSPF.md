# OSPF
* First set interfaces
* `interface Gigabit Ethernet ethernet_number`
* `ip address`
* `ip address ip_address subnet_address`
* `exit`
* Repeat for the other connections
* `router ospf instance_number` -- Create OSPF Instance
* `#(config-router) network network_address wildcard_mask area 0` -- tell OSPF to advertise on Area - on all the directly connected networks
* Make sure that you do this on every router in the CLI and on each network. 
* Now the Different PCs on different routers are able to ping one another
 