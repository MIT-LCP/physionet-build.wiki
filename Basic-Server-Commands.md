# Basic Server Commands

## CentOS / Fedora

Red Hat-based systems use YUM (or DNF from Fedora 22+).

```bash
# Update the server
yum update

# Search for a package
yum search PACKAGE_NAME

# Install a package
yum install PACKAGE_NAME

# Check if a package is installed (exact name)
rpmquery PACKAGE_NAME

# Check if a package is installed (partial name)
rpm -qa | grep PACKAGE_NAME
```

> Most CentOS/Fedora servers have automatic updates configured to exclude the kernel.

---

## Debian / Ubuntu

```bash
# Update the server
apt-get update
apt-get upgrade

# Search for a package
apt-cache search PACKAGE_NAME

# Install a package
apt-get install PACKAGE_NAME

# Check if a package is installed
dpkg-query --list | grep PACKAGE_NAME
```

---

## Shared commands

```bash
# Check iptables rules (run as root)
iptables -L -vn

# Check NAT/VPN routing rules (firewalls)
iptables -L -vn -t nat

# Service management
systemctl restart SERVICE_NAME
systemctl start SERVICE_NAME
systemctl stop SERVICE_NAME
systemctl enable SERVICE_NAME    # auto-start at boot
systemctl disable SERVICE_NAME   # disable auto-start
```

Examples:
```bash
systemctl restart apache2   # web service on Debian/Ubuntu
systemctl restart httpd     # web service on CentOS/Fedora
systemctl restart ntpd      # NTP service
```

---

## Nagios errors

### `WARNING: latest is X, current is Y` (kernel mismatch)

The `check_kernel` script compares `/boot/vmlinuz-*` timestamps. Fix by touching the correct kernel file:

```bash
touch /boot/vmlinuz-5.7.9-200.fc32.x86_64
```

### `NRPE: Unable to read output`

Check the Nagios email for the service and host, then SSH into that host and inspect the NRPE config:

```bash
ssh rhea
cat /etc/nagios/nrpe.cfg | grep command
```

Run the plugin directly to see the exact error:

```bash
/usr/lib64/nagios/plugins/check_DWC_backup
```

### `SWAP CRITICAL - 0% free`

```bash
# Check swap status
free -g

# Activate swap if not available
swapon /swap

# Verify
free -g
```