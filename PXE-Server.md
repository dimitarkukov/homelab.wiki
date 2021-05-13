**packages needed**

<pre>
isc-dhcp-server
tftp-hpa
nfs-kernel-server
</pre>


**files**

/etc/dhcp/dhcpd.conf
<pre>
allow booting;

option routers 192.168.1.1;
option domain-name-servers 8.8.8.8;
option bootfile-name "pxelinux.0";

subnet 192.168.1.0 netmask 255.255.255.0 {
range 192.168.1.110 192.168.1.120;
next-server 192.168.1.101;
}

</pre>
