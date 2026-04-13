# Admin password LDAP

## Reset the admin password on CSAIL

Option 1:

```bash
LDAPTLS_CACERT=/etc/ipa/ca.crt ldappasswd -ZZ -D 'cn=directory manager' -W -S uid=admin,cn=users,cn=accounts,dc=mimic,dc=csail,dc=mit,dc=edu
```

Option 2:

```bash
[admin@ohm ~]$ ldapmodify -x -D 'cn=directory manager' -W
Enter LDAP Password:
dn: uid=admin,cn=users,cn=accounts,dc=mimic,dc=csail,dc=mit,dc=edu
changetype: modify
replace: krbPasswordExpiration
krbPasswordExpiration: 20171231011529Z
```

---

## Reset password at ECG.MIT.EDU

```bash
[root@zeus]# ldapmodify -x -D 'cn=directory manager' -W
Enter LDAP Password:
dn: uid=<<USER>>,cn=users,cn=accounts,dc=ecg,dc=mit,dc=edu
changetype: modify
replace: krbPasswordExpiration
krbPasswordExpiration: 20171231011529Z
```

---

## Change a user's password

```bash
ipa user-mod <user> --password
```