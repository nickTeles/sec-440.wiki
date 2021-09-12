Vyos
delete interfaces ethernet eth0 address dhcp
Vyos 1
set interfaces eth0 address 10.0.17.25/24
set interfaces eth1 address 10.0.5.2/24
Vyos 2
set interfaces eth0 address 10.0.17.85/24
set interfaces eth1 address 10.0.5.3/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2

set system name-server 10.0.17.2

set service dns forwarding listen-address 10.0.5.1
set service dns forwarding allow-from 10.0.5.0/24

Vyos 1
set high-availability vrrp group Test vrid 10
set high-availability vrrp group Test interface eth0
set high-availability vrrp group Test virtual-address 10.0.5.1
set high-availability vrrp group Test priority 99

set high-availability vrrp group Test1 vrid 20
set high-availability vrrp group Test1 interface eth0
set high-availability vrrp group Test1 virtual-address 10.0.17.115
set high-availability vrrp group Test1 priority 98

Vyos 2
set high-availability vrrp group Test vrid 10
set high-availability vrrp group Test interface eth0
set high-availability vrrp group Test virtual-address 10.0.5.1
set high-availability vrrp group Test priority 100

set high-availability vrrp group Test1 vrid 20
set high-availability vrrp group Test1 interface eth0
set high-availability vrrp group Test1 virtual-address 10.0.17.115
set high-availability vrrp group Test1 priority 99

set nat destination rule 100 destination address 10.0.17.115
set nat destination rule 100 destination port 80
set nat destination rule 100 inbound-interface eth0
set nat destination rule 100 protocol tcp
set nat destination rule 100 translation address 10.0.5.100
set nat destination rule 100 translation port 80

set nat destination rule 100 destination address 10.0.17.115
set nat destination rule 100 destination port 2222
set nat destination rule 100 inbound-interface eth0
set nat destination rule 100 protocol tcp
set nat destination rule 100 translation address 10.0.5.100
set nat destination rule 100 translation port 22

Web01
The only thing I changed in the sshd_config was adding a line for root login and set it to deny

Reflection
It has been a while since I have touched VyOS so some of the simple things such as dns forwarding stumped me in the beginning but I was able to look through old labs and figure it out.  Creating redundant VyOS was difficult since I have never done that but I found a document for using high-availability and that seemed to work for that.  Other than that, the lab went pretty smooth.  Started with setting all of the IP Addresses and got internet connectivity first then went onto redundant VyOS which did take me a while to do.  After that, I installed httpd on Web01 after getting dns forwarding figured out and finally port forwarded everything.  I learned that sometimes things may seem very complex when reading through things but in all actuallity, they can be very simple.