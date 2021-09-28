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

* commands for static NAT with example

# Lab 5-2 NAT Configuration - PAT

* Commands to configure PAT with explanation so you can do it in future!