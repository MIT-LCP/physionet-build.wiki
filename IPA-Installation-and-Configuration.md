# Master

Install the IPA packages

```bash
yum install ipa-server ipa-server-dns ipa-server-dns bind-dyndb-ldap
```

Verify your hostname to see if they are correct, if not correct them.

```bash
hostname -f && hostname -s && hostname -d

hostnamectl set-hostname --static zeus.ecg.mit.edu
hostnamectl set-hostname zeus.ecg.mit.edu
hostnamectl set-hostname --pretty zeus
```

Now we have to configure the IPA Master.

```bash
ipa-server-install --setup-dns --mkhomedir
```

```
Server host name [zeus.ecg.mit.edu]:
Please confirm the domain name [ecg.mit.edu]:
Please provide a realm name [ECG.MIT.EDU]:

Directory Manager password:
Password (confirm):

IPA admin password:
Password (confirm):

Do you want to configure DNS forwarders? [yes]: no
Do you want to configure the reverse zone? [yes]:
Please specify the reverse zone name [99.168.192.in-addr.arpa.]:
Using reverse zone 99.168.192.in-addr.arpa.

Continue to configure the system with these values? [no]: yes
```

Now we must add the ports displayed to the iptables accept.

```bash
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 22   -m state --state NEW -m comment --comment "SSH"          -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 53   -m state --state NEW -m comment --comment "DNS - IPA"    -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 80   -m state --state NEW -m comment --comment "HTTP - IPA"   -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 88   -m state --state NEW -m comment --comment "Kerberos - IPA" -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 389  -m state --state NEW -m comment --comment "LDAP - IPA"   -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 443  -m state --state NEW -m comment --comment "HTTPS - IPA"  -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 464  -m state --state NEW -m comment --comment "Kerberos - IPA" -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 636  -m state --state NEW -m comment --comment "LDAPS - IPA"  -j ACCEPT
iptables -A INPUT -i ens3 -p tcp -m tcp --dport 5666 -m state --state NEW -m comment --comment "NRPE"         -j ACCEPT

iptables -A INPUT -i ens3 -p udp -m udp --dport 53  -m state --state NEW -m comment --comment "DNS - IPA"     -j ACCEPT
iptables -A INPUT -i ens3 -p udp -m udp --dport 88  -m state --state NEW -m comment --comment "Kerberos - IPA" -j ACCEPT
iptables -A INPUT -i ens3 -p udp -m udp --dport 123 -m state --state NEW -m comment --comment "NTP - IPA"     -j ACCEPT
iptables -A INPUT -i ens3 -p udp -m udp --dport 464 -m state --state NEW -m comment --comment "Kerberos - IPA" -j ACCEPT
```

Now restart the computer to see if everything will start fine.

```bash
init 6
```

Everything should be running ok but we can verify it with:

```bash
kinit admin
```

Now we should be able to access through the web interface: http://zeus.ecg.mit.edu

---

# Replica

In order to install a replica, one has to install it as a client, and then upgrade it to master.

```bash
yum install ipa-server ipa-server-dns ipa-server-dns bind-dyndb-ldap
```

To install the client, we run:

```bash
ipa-client-install --enable-dns-updates --mkhomedir --ssh-trust-dns
```

Now we can upgrade it to master, install DNS and add it as a CA server.

```bash
ipa-replica-install
ipa-dns-install
ipa-ca-install
```

When it's done, restart to see everything will mount well.

```bash
init 6
```

---

# Client install on Fedora 23-25 / CentOS 7

Install the necessary packages:

```bash
dnf install sssd krb5-libs sssd-krb5 sssd-krb5-common krb5-workstation pam_krb5 sssd-ipa freeipa-client
```

Verify that the IPA server is on the DNS:

```bash
cat /etc/resolv.conf
```

Install the IPA client:

```bash
ipa-client-install --enable-dns-updates --mkhomedir --ssh-trust-dns
```

> ⚠️ After the server is installed, include it in the HBAC rules, or no one will be able to login.

---

# Client install on Ubuntu 16.04

Update the machine:

```bash
apt-get update && apt-get upgrade
```

Install the necessary packages:

```bash
apt-get install freeipa-client -y
```

Update the DNS file if your `/etc/resolv.conf` has the nameserver `127.0.1.1`. For that you must comment out `dns=dnsmasq` in `/etc/NetworkManager/NetworkManager.conf`:

```ini
[main]
plugins=ifupdown,keyfile,ofono
#dns=dnsmasq

[ifupdown]
managed=false
```

Restart the Network Manager:

```bash
/etc/init.d/network-manager restart
```

Set the IP as static in `/etc/network/interfaces`:

```
auto enp0s25
iface enp0s25 inet static
address 192.168.X.X
netmask 255.255.255.0
gateway 192.168.X.X
dns-search ecg.mit.edu
dns-nameservers 192.168.99.113 192.168.1.164 192.168.100.100 192.168.1.202
```

Set the hostname:

```bash
hostnamectl set-hostname pcXX.ecg.mit.edu
```

Run the command to configure IPA:

```bash
ipa-client-install --enable-dns-updates --mkhomedir --ssh-trust-dns
```

The authorized user is `admin`. For the password, ask your admin.

Once that is done, add the following to `/etc/pam.d/login` and `/etc/pam.d/sshd` to make the home directory automatic:

```
session     required    pam_mkhomedir.so skel=/etc/skel/
```

To make the login page ask for the username, **create** the file `/etc/lightdm/lightdm.conf.d/10-ubuntu.conf` with the following:

```ini
[SeatDefaults]
user-session=ubuntu
greeter-show-manual-login=true
greeter-hide-users=true
allow-guest=false
```

Restart the PC and it's done.

> ⚠️ After the server is installed, include it in the HBAC rules, or no one will be able to login.

---

# Troubleshooting

On CentOS 6.7 Desktop, set `/etc/resolv.conf` as follows:

```
nameserver 192.168.1.164
nameserver 192.168.100.100
nameserver 192.168.199.113
domain ecg.mit.edu
search ecg.mit.edu mit.edu
```
