**on the server**

    apt install slapd ldap-utils nscd
    
**on client**

    install libnss-ldap libpam-ldap ldap-utils nscd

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

**adding a base dn with a file**
    
    ldapadd -x -D cn=admin,dc=ldap,dc=ubuntu18,dc=local -W -f basedn.ldif


_/etc/nsswitch.conf_
<pre>
passwd:         compat systemd ldap
group:          compat systemd ldap
shadow:         compat
gshadow:        files
</pre>

_/etc/pam.d/common-session_

    session optional pam_mkhomedir.so skel=/etc/skel umask=077

_/etc/pam.d/common-password_

    password        [success=1 user_unknown=ignore default=die]     pam_ldap.so try_first_pass


**reconfigure**

   pam-auth-update