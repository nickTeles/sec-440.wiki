# Creating the AWS Box

First chose EC2 since that was for VMS

Then chose Ubuntu 20.04 with 1 cpu and 1GB of ram since what we are doing does not require much

Then spun it up

# Configuration for Wireguard

Installed wireguard on both boxes

Ran `ip link add dev wg0 type wireguard` to create a new interface

Created the config file on each box

Then ran `wg-quick up /etc/wireguard/wg0.conf` to run wireguard