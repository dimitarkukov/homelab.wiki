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

/etc/exports
<pre>
/nfsboot/ubuntu20/ubunturemote *(async,no_root_squash,no_subtree_check,ro)
</pre>

directory /etc/lib/tftpboot
files inside
<pre>
pxelinux.cfg/default
pxelinux.0
vesamenu.c32
libutil.c32
ldlinux.c32
libcom32.c32
initrd
vmlinuz
initrd.img-5.3.0-28-generic
vmlinuz-5.3.0-28-generic
</pre>

pxelinux.cfg/default (not actually working)

<pre>
default vesamenu.c32

label install
menu label ^Install Ubuntu 20 LTS Desktop
menu default

kernel vmlinuz-5.3.0-28-generic
append initrd=initrd.img-5.3.0-28-generic netboot=nfs nfsroot=192.168.1.101:/nfsboot/mnt/ubunturemote/ ip=dhcp rw

</pre>


