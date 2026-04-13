# IPA resolving LDAP conflicts

The command `/usr/lib64/nagios/plugins/ipa_check_consistency` from Zeus in Nagios will display a table with all IPA servers and their states.

If there is a conflict in LDAP, the most probable case is that the DN is wrong, for example:

```
dn: idnsname=ryzen+nsuniqueid=680a8981-5dcd11e8-884cf669-aa8f528c,idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
```

To fix this, you have to change the DN in the LDAP database directly using:

```bash
ldapmodify -x -D "cn=Directory Manager" -W -h zeus.ecg.mit.edu -p 389
```

**Step 1:** Set the UID as a CN to manage the record more easily:

```
dn: idnsname=ryzen+nsuniqueid=680a8981-5dcd11e8-884cf669-aa8f528c,idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
changetype: modify
add: cn
cn: 680a8981-5dcd11e8-884cf669-aa8f528c
```

**Step 2:** Move the newly created CN to the DN and remove the nsuniqueid:

```
dn: idnsname=ryzen+nsuniqueid=680a8981-5dcd11e8-884cf669-aa8f528c,idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
changetype: modrdn
newrdn: cn=680a8981-5dcd11e8-884cf669-aa8f528c
deleteoldrdn: 0
newsuperior: idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
```

**Step 3:** Remove the conflict:

```
dn: cn=680a8981-5dcd11e8-884cf669-aa8f528c,idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
changetype: modify
delete: nsds5ReplConflict
nsds5ReplConflict: namingConflict idnsname=ryzen,idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
```

**Step 4:** Rename the DN with the correct field:

```
dn: cn=680a8981-5dcd11e8-884cf669-aa8f528c,idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
changetype: modrdn
newrdn: idnsName=ryzen
deleteoldrdn: 0
newsuperior: idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
```

If the record already exists, you can delete the conflict directly:

```
dn: cn=680a8981-5dcd11e8-884cf669-aa8f528c,idnsname=ecg.mit.edu.,cn=dns,dc=ecg,dc=mit,dc=edu
changetype: delete
```

---

## References

- https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/identity_management_guide/ipa-replica-manage
- https://fy.blackhats.net.au/blog/html/2015/11/25/Managing_replication_conflicts_for_humans_in_389.html