# Frequently Asked Questions

## Can't access zeus.ecg.mit.edu or any other server by hostname?

Your DNS probably doesn't have a record for that server. You have two options:

**Option 1:** Add the DNS server to `/etc/resolv.conf`:

```
nameserver <DNS server IP>
```

**Option 2:** Add the host directly to `/etc/hosts`:

```
<server IP>    zeus.ecg.mit.edu
```