# OSPF
> OSPF or Open Shortest Path First is a routing protocol used on internet protocol networks and uses link state routing. When two routers speak OSPF to exchanges information about the routes they know about and the cost of them going that route compared to another route. 
![image](https://user-images.githubusercontent.com/56058382/139781898-91e89230-3a8e-4acd-9aeb-4c3b2f9efbae.png)
> source: [https://www.networkfuntimes.com/wp-content/uploads/2017/12/OSPF-stub-area-topology.jpg](https://www.networkfuntimes.com/wp-content/uploads/2017/12/OSPF-stub-area-topology.jpg)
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
 