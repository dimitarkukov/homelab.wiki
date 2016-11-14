# Homelab documentation as of mid 2016

This is going to be an attempt to document my homalab, which is used for educational and testing purposes.

##Credentials for the virtual machines
These are just for a reminder and not represend real username/password usage.

**pfsense VM:**

WebGUI: admin/admin

vpnuser/123456

**FOG:** 

root/123456

WebGUI:

fog/password

**ubuntuserver**

ubuntuserver/1

**libreNMS**

WebGUI/CLI: librenms/123456



## Diagram of the homelab
![Imgur](http://i.imgur.com/QyHirpy.png)

# Components of the homelab
## pfSense
The main component of this homelab is the pfSense box. It is designed to be an enterprise ready firewall, but also has other functionality. In this homelab setup it also is a DHCP server for the LAN segment and A VPN server. 

### pfSense basic setup
[config file for pfSense](https://www.dropbox.com/s/9nf1vjmujf9hsw3/config-pfSense.localdomain-20160801150438.xml?dl=0)

* WAN IP - 192.168.1.53
* LAN IP - 192.168.2.1
* LAN DHCP range - 192.168.2.25 - 192.168.2.245

The pfSense box is a pseudo router/firewall in this setup. It serves DHCP to the lan segment under it. 

**Important**

In order for this to work properly you have to add a NAT rule in pfSense, otherwise the lan segment won't have access to the outside world.

![Imgur](https://i.imgur.com/89CqLvb.png)


### DHCP setup

pfSense is also running a DHCP server on the LAN interface. The range is 192.168.2.25-245. A thing to point out is the "network boot" section. The homelab has a FOG server(discussed further down). The "default bios file name" is "undionly.kpxe". This is the one used for UEFI capable pcs. The IP of the "next server" is the ip of the FOG server which is "192.168.2.13" in this setup.

### OpenVPN setup
pfSense is also running an OpenVPN server. It listens on the WAN interface IP, the protocol is UDP and the port is the default OpenVPN one - 1194. The tunnel network 192.168.3.0/24 and the allowed subnet is the LAN network, which is 192.168.2.0/24

A nice explanation of the setup process can be found here :

https://www.derman.com/blogs/OpenVPN-Firewall-Setup

Some notes on the setup. You have to have a NAT rule and a Firewall rule in order for the VPN network to have access to the outside.