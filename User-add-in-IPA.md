# User add in IPA

## Adding a user in IPA Holyoke

To add a user on the new IPA that is located in Holyoke, use the website: https://zeus.ecg.mit.edu/

---

## Command line options

To add a user, first verify that the user doesn't exist. This is done in the IPA server:

```bash
ipa user-find <newusername>
```

If the user doesn't exist, the output should look like:

```
---------------
0 users matched
---------------
----------------------------
Number of entries returned 0
----------------------------
```

To add the new user and fill in their information:

```bash
ipa user-add
First name: <name>
Last name: <last>
User login [NLast]: <username if you want another>
```

That will show you the newly added user:

```
-------------------------
Added user "<Username>"
-------------------------
  User login: <Username>
  First name: <First name>
  Last name: <Last name>
  Full name: <Full Name>
  Display name: <Full Name>
  Initials: <FL>
  Home directory: /home/<Username>
  GECOS field: <Full Name>
  Login shell: /bin/bash
  Kerberos principal: <Full Name>@ECG.MIT.EDU
  UID: #########
  GID: #########
  Keytab: False
  Password: False
```

To set a password, enter the following and provide the new password twice:

```bash
ipa user-mod <username> --password
```

To see the groups the user belongs to:

```bash
id <Username>
```

For the user to be able to access the firewall, they must be in the `remoteusers` group. To get the group ID, check the ID of any existing user already in the group:

```bash
id ftorres

ipa user-mod <Username> --gidnumber=<ID number of the desired group>
```

> **Note:** The change won't be visible immediately in the IPA server, but the user will be able to login through the firewall.