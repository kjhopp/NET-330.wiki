# Lab 4-1: Network in PT

## Network Table
![image](https://user-images.githubusercontent.com/56058382/135014833-a36489a3-703f-4d65-9c5f-f6f39afa9563.png)

## DHCP Configuration
![image](https://user-images.githubusercontent.com/56058382/135015151-3a22fcec-a7a7-4649-8478-3644fbb1e445.png)

## Configuring DNS

## Useful Pack Tracer Commands and Info
* `interface vlan 1` `no shutdown` -- use to make sure a vlan does not turn off
* `ip routing` `interface vlan {vlan number}` `ip address {default gateway} {subnet mask}` -- to enable routing
* `interface config FastEthernet0/{#-#}` `switchport access vlan {vlan number}` -- setting a vlan interface for multiple ports for a range of FastEthernet ports assigned to a vlan
* `interface vlan {vlan number}` `no ip address` -- if you set a wrong IP address for the vlan use this command

Include any notes on using Packet Tracer
Identify any issues your ran into and how you resolved- including commands to review configuration and status
