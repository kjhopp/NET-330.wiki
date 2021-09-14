### How to create pools
* Go under the server named DHCP-01 and go under services and then DHCP -- there you can add pools
![image](https://user-images.githubusercontent.com/56058382/133290667-171435cf-cff6-49cc-a680-890160e52c62.png)
### Working with serverPool
* Default gateway is the router address for that VLAN (e.g. FacStaff, Student...)
* Leave DNS at 0.0.0.0
* Start IP address -the first IP that you want to assign (I suggest starting at 20,50, or 100)
* Subnet Mask for that VLAN- get this correct!
* Maximum Users - set this close to the requirements in your Subnet Table
* TFTP leave at 0.0.0.0
* Configure with the following information:
![image](https://user-images.githubusercontent.com/56058382/133290808-dd69d018-ed86-4011-a209-10aa269d10f5.png)
### Assigning IP helper addresses
* Type `vlan [the vlan you are working with]` then `ip helper-address 10.1.100.2` to configure DHCP relay
* Repeat with each VLAN you want to configure
### Any issues you encountered
* IP helper address is 10.1.100.2 not 10.1.100.1
* You can remove a helper ip address with `no ip helper-address 10.1.100.1`