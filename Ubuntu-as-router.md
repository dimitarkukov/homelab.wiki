**On the ubuntu router 192.168.1.101**

**add internal ip address**

    ip addr add 192.168.2.101/24 dev ens33

**enable ip routing**

add a line at the end of /etc/sysctl.conf 
    
    net.ipv4.ip_forwarding = 1

reload

    sysctl -p

**OR**

change value from 0 to 1 in _/proc/sys/net/ipv4/ip_forward_

**add firewall rule to allow masquerading**

    sudo iptables -t nat -A POSTROUTING -o ens33 -j MASQUERADE

**On client ubuntu 192.168.2.102**

**add interface address**

    ip addr add 192.168.2.102/24 dev ens33

**add default route to ubuntu server**

    ip ro add default via 192.168.2.101