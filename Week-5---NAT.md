# Lab 5-1 NAT Configuration - Static NAT

## Setting NAT Interfaces
### Configure interfaces on Router 1:
* `Router>enable`
* `Router#configure terminal`
* `Router(config)#hostname R1`
* `R1(config)#interface fastethernet 0/0`
* `R1(config-if)#ip address 10.0.0.1 255.0.0.0`
* `R1(config-if)#no shutdown`
* `R1(config-if)#exit`
* `R1(config)#interface serial 0/0/0`
* `R1(config-if)#ip address 20.0.0.2 255.0.0.0`
* `R1(config-if)#no shutdown`
* `R1(config-if)#exit`

### Configure Interfaces on Router 0:
* `Router>enable`
* `Router#configure terminal`
* `Router(config)#hostname R0`
* `R0(config)#interface fastethernet 0/0`
* `R0(config-if)#ip address 30.0.0.1 255.0.0.0`
* `R0(config-if)#no shutdown`
* `R0(config-if)#exit`
* `R0(config)#interface serial 0/0/0`
* `R0(config-if)#ip address 20.0.0.1 255.0.0.0`
* `R0(config-if)#clock rate 64000`
* `R0(config-if)#bandwidth 64`
* `R0(config-if)#no shutdown`
* `R0(config-if)#exit`

## Configure Routing
### Router 1:
`R1(config)#ip route 30.0.0.0 255.0.0.0 20.0.0.1`

### Router 2:
`R0(config)#ip route 50.0.0.0 255.0.0.0 20.0.0.2`

## Configure Static NAT on Router 1
### Define "Inside" and "Outside"
* `R1(config)#interface fastEthernet 0/0`
* `R1(config-if)#ip nat inside`
* `R1(config-if)#exit`
* `R1(config)#interface serial 0/0/0`
* `R1(config-if)#ip nat outside`
* `R1(config-if)#exit`
### Create the Static Rule
`R1(config)#ip nat inside source static 10.0.0.2 50.0.0.1`

# Lab 5-2 NAT Configuration - PAT
### **Set up Interface for Router1:**
* `interface fastethernet 0/0` `ip address 192.168.0.1` `no shutdown`
* `interface serial 0/0/0` `ip address 30.0.0.1` `255.255.255.0` `no shutdown`
* `iprotue 0.0.0.0 0.0.0.0 30.0.0.2`

### **Set up Interface for Router2:**
* `interface FastEthernet 0/1` `ip address 30.0.0.2 255.0.0.0` `no shutdown`

### **Define inside and outside of the PAT**
* `interface fastethernet 0/0` `ip nat inside`
* `interface serial 0/0/0` `ip nat outside`

### Pool Range
* The name of the pool is test
* Range is one IP: 30.0.0.120
* The access list tells what IP addresses in the internal IPs can be used in the public IP pool
* Overload allows 64,000 clients to use the IP address
* `ip nat pool test 30.0.0.120 30.0.0.120 netmask 255.0.0.0` `access-list 1 permit 192.168.0.0 0.0.0.255` `ip nat inside source list 1 pool test overload`
* Now PAT should work!
* To test, the PCs can ping the server address 20.0.0.2