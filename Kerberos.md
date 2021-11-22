# Setup 

mgmt01: 10.0.5.5

fs01: 10.0.5.7

using the server manager on mgmt01, I navigated to and installed AD DS and DHCP

Configured AD DS as a new forest called nicholas.local

Configured DHCP to 10.0.5.150-10.0.5.200

I set the DNS on fs01 to 10.0.5.5 and 10.0.5.1

I then added the server to the server manager

I then installed the nfs server on fs01 and nfs client on mgmt01

I named the share Kerberos-share and enabled all security settings

I then went into network in the file explorer on mgmt01

I mapped the share to the pc

I then installed wireshark on xubuntu-lan and ran it as sudo

I then tested that kerberos was actually working

# Video

[Video](https://drive.google.com/file/d/13Ow8aCew7FyvpA2t-Qk8-5P4prCy6k7b/view?usp=sharing)

