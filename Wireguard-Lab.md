# Creating the AWS Box

First chose EC2 since that was for VMS

Then chose Ubuntu 20.04 with 1 cpu and 1GB of ram since what we are doing does not require much

Then spun it up

# Configuration for Wireguard

Installed wireguard on both boxes

Ran `ip link add dev wg0 type wireguard` to create a new interface

Created the config file on each box

Then ran `wg-quick up /etc/wireguard/wg0.conf` to run wireguard

PostUp = iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j
ACCEPT; iptables -t nat -A POSTROUTING -o ens160 -j MASQUERADE
PostDown = iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j
ACCEPT; iptables -t nat -D POSTROUTING -o ens160 -j MASQUERADE

I could not figure out how to get wireguard to curl rocky1.  I asked Devin and even after that it did not work.