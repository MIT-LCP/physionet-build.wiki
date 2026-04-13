# Initial server config

## Updates

Edit the `yum` or `dnf` config file to exclude kernel updates:

```
exclude=kernel* redhat-release* linux-firmware *selinux*
```

Add to `/etc/bashrc` to log command history and extend history size:

```bash
export PROMPT_COMMAND='RETRN_VAL=$?;logger -p local6.debug "$(whoami) -t $SSH_CONNECTION [$$]: $(history 1 | sed "s/^[ ]*[0-9]\+[ ]*//" ) [$RETRN_VAL]"'

export HISTSIZE=10000
export HISTCONTROL=ignoreboth
export HISTIGNORE="history*:pwd*:ls*:"
export HISTTIMEFORMAT="%d/%m/%y %T "
```

Add to `/etc/rsyslog.conf` to enable command logging:

```
local6.*                /var/log/cmdlog.log
```

**For automatic updates on Fedora 26+:**

```bash
dnf install dnf-automatic
vim /etc/dnf/automatic.conf
```

Enable and start the timer:

```bash
dnf-automatic
systemctl enable dnf-automatic.timer && systemctl start dnf-automatic.timer
```

Check status:

```bash
systemctl list-timers *dnf-*
```

To change update frequency, edit `/usr/lib/systemd/system/dnf-automatic.timer`:

```
OnUnitInactiveSec=3h
```

Reload daemons:

```bash
systemctl daemon-reload
```

---

## DNS

For servers on Holyoke IPA, ensure `/etc/resolv.conf` contains:

```
options timeout:1 rotate
nameserver 192.168.1.164
nameserver 192.168.100.100
nameserver 192.168.99.113
search ecg.mit.edu lcp.csail.mit.edu kardia.mit.edu
```

---

## Automatic SSL certificates

Webserver has certbot configured to renew SSL certificates automatically:

```bash
sudo dnf install python-certbot-apache
```

Dry run first:

```bash
certbot --apache certonly
```

If all is well, apply:

```bash
certbot --apache
```

> Note: you cannot have 2 virtual hosts in the same file or certbot will complain.

Add to crontab for auto-renewal (every 12 hours):

```
0 02,14 * * * root /bin/certbot renew --quiet
```

---

## NFSv4

Install the NFS client on Ubuntu:

```bash
sudo apt-get install nfs-common
```

Verify who has mounted the data share:

```bash
sudo ss -ntp | grep 2049
```

Add to `/etc/fstab`:

```
metropolis.ecg.mit.edu:/data /data nfs4 rw,sec=sys:krb5:krb5i:krb5p
```

Mount:

```bash
sudo mount -a
```

---

## Manually create the Kerberos keytab

> ⚠️ **Try not to touch this. REALLY BAD IDEA unless absolutely necessary.**

```bash
addent -password -p host/server@ECG.MIT.EDU -k 1 -e aes256-cts-hmac-sha1-96
addent -password -p host/server@ECG.MIT.EDU -k 1 -e aes128-cts-hmac-sha1-96
addent -password -p host/server@ECG.MIT.EDU -k 1 -e des3-cbc-sha1
addent -password -p host/server@ECG.MIT.EDU -k 1 -e arcfour-hmac
```

---

## Fail2ban

Fail2ban is configured on the firewalls — it allows 5 attempts before **permanently** blocking an IP.

Reference: https://www.digitalocean.com/community/tutorials/how-to-protect-ssh-with-fail2ban-on-centos-7

Install:

```bash
yum install fail2ban
```

Create `/etc/fail2ban/jail.local` (overrides `jail.conf`):

```ini
[DEFAULT]
bantime = -1
banaction = iptables-multiport

[sshd]
enabled = true
port    = ssh
logpath  = /var/log/fail2ban.log

[ssh-iptables]
enabled  = true
filter   = sshd
action   = iptables[name=SSH, port=ssh, protocol=tcp]
           sendmail-whois[name=SSH, dest=root, sender=fail2ban@server]
logpath  = /var/log/fail2ban.log
maxretry = 5
```

To unban an IP:

```bash
fail2ban-client set sshd unbanip <IP ADDRESS>
```

Logs at: `/var/log/fail2ban.log`

---

## Update Fedora Version

Reference: https://fedoraproject.org/wiki/DNF_system_upgrade

Before upgrading, verify no other users or important processes are running:

```bash
top
ps -aux
pstree
who
```

Run the upgrade (replace `VERSION` with the target Fedora version number):

```bash
sudo dnf upgrade --refresh
sudo dnf install dnf-plugin-system-upgrade
sudo dnf system-upgrade download --refresh --releasever=VERSION
sudo dnf clean packages
sudo dnf system-upgrade reboot
```

**Common errors:**

If upgrading from Python 2 to Python 3:

```bash
sudo dnf remove python2-lxml python2-beautifulsoup4
```

If you see `failovermethod=priority` errors, edit `/etc/yum.repos.d/pgdg-fedora-all.repo` and comment out lines with `failovermethod`.

If a package has `.repo.rpmnew` extension:

```bash
mv PACKAGE_NAME.repo.rpmnew PACKAGE_NAME.repo
yum check-update
```

After reboot (~15 minutes), verify the upgrade:

```bash
cat /etc/fedora-release
```

Check RSYNC is running:

```bash
ps -aux | grep rsync
```

Check NFS is running:

```bash
rpcinfo
```

If PKI key is not found:

```bash
rpm --import https://getfedora.org/static/64DAB85D.txt
```

---

## Ubuntu password hardening

Install additional password checking:

```bash
apt-get install libpam-cracklib
```

In `/etc/pam.d/common-password`, add or alter:

```
password   [success=1 default=ignore]    pam_unix.so obscure sha512 remember=5
password   requisite    pam_cracklib.so retry=3 minlen=10 difok=3 ucredit=-1 lcredit=-2 dcredit=-1 ocredit=-1
```

Set password expiration in `/etc/login.defs`:

```
PASS_MAX_DAYS   365
PASS_MIN_DAYS   0
PASS_WARN_AGE   15
```

---

## Configure time in Ubuntu

Set timezone to New York:

```bash
timedatectl set-timezone America/New_York
```

---

## Automatic update problem on Fedora after upgrade

After upgrading to Fedora 26+, if automatic updates break:

```bash
dnf update dnf-automatic dnf-yum dnf-conf dnf dnf-plugins-core
```

Then verify and re-enable:

```bash
systemctl list-timers *dnf*
systemctl enable dnf-automatic.timer
systemctl start dnf-automatic.timer
```