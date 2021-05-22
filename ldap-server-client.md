**on the server**

    apt install slapd ldap-utils
    

_/etc/hosts_

    192.168.1.101 ldap.ubuntu18.local

_basedn.ldif_
<pre>
dn: ou=people,dc=ldap,dc=ubuntu18,dc=local
objectClass: organizationalUnit
ou: people

dn: ou=groups,dc=ldap,dc=ubuntu18,dc=local
objectClass: organizationalUnit
ou: groups

dn: cn=devs,ou=groups,dc=ldap,dc=ubuntu18,dc=local
objectClass: posixGroup
cn: devs
gidNumber: 5000

dn: uid=dkukov,ou=people,dc=ldap,dc=ubuntu18,dc=local
objectClass: inetOrgPerson
objectClass: posixAccount
objectClass: shadowAccount
uid: dkukov
sn: kukov
givenName: dimitar
cn: dimitar kukov
displayName: dimitar Kukov
uidNumber: 10000
gidNumber: 5000
userPassword: 123456
loginShell: /bin/bash
homeDirectory: /home/dkukov
</pre>