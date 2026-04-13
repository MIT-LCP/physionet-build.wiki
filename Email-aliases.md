# Email aliases

## Editing aliases

SSH into the desired server:

```bash
ssh webuser@physionet-live
# or
ssh 192.168.11.103
```

Edit `/etc/aliases`. Example format:

```
alias1:        email@example.com
mailto_alias:  alias1, alias2
mailto_alias2: "|/usr/bin/python /usr/local/bin/email_log"
mailarchive:   /var/archive/mail/
```

- Multiple recipients can be comma-separated
- Aliases can point to scripts or directories

After editing, apply the changes:

```bash
sudo newaliases
```

---

## Servers with aliases

- physionet.org
- staging.physionet.org
- puerta.csail.mit.edu

---

## Postfix virtual mail (alternative)

Useful for servers with multiple host records. Works alongside the aliases file. Edit `/etc/postfix/virtual`:

```
help@physionet.org    contact
support@physionet.org help
```

After editing, apply the changes:

```bash
postmap /etc/postfix/virtual
postfix reload
```