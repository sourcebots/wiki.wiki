## How to connect the pi to your laptop over Ethernet:

1. run `ifconfig` on the pi, ensure the pi has a working `eth0` interface with an IPv6 address.
2. ssh into the pi in the form `ssh -6 pi@<ipv6 address>`

Done!

## How to forward internet to the pi over ethernet:

1. Make sure your laptop has an ipv4 address, in this case I will pretend it is `10.42.0.1`
2. Get the interface names for the interface that has internet (here we'll pretend its `internet0`) and the interface thats connected to the pi (here we'll pretend its `net0`).
3. Enable ipv4 forwarding by running `sysctl net.ipv4.ip_forward=1` on your laptop.
4. Set up iptables Masquerading by running:
```
# iptables -t nat -A POSTROUTING -o internet0 -j MASQUERADE
# iptables -A FORWARD -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
# iptables -A FORWARD -i net0 -o internet0 -j ACCEPT
```
4. SSH into the pi (see above), then run the following commands on it:
```
sudo ip addr add 10.42.0.2/24 broadcast 10.42.0.255 dev eth0
sudo ip route add default via 10.42.0.1 dev eth0
```
(we're assuming the pi's IP will be `10.42.0.2`)
