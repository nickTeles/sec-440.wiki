First I booted up the new machines and assigned IP Adddresses to them.  I then setup a new interface on the VyOS boxes and set them up with redundancy to 10.0.6.1 using the same commands as I did before.  

I installed haproxy on ha1 and ha2 using sudo apt get install haproxy.

I then edited the config file by using sudo nano /etc/haproxy/haproxy.conf

[HAproxy Configs](https://github.com/nickTeles/sec-440/issues/1)