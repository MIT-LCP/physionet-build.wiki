# Mail Archive

Set up Postfix to BCC all emails to a mail archive user.

## Create the archive user

```bash
adduser --system --home /var/archive/mail/ --no-create-home --disabled-password mailarchive
```

## Create the Maildir layout

```bash
mkdir -p /var/archive/mail/tmp
mkdir -p /var/archive/mail/cur
mkdir -p /var/archive/mail/new
chown -R nobody:nogroup /var/archive
```

## Configure Postfix to BCC all emails

```bash
postconf -e always_bcc=mailarchive@localhost
```

## Store emails in the archive

```bash
echo "mailarchive: /var/archive/mail/" >> /etc/aliases
newaliases
```

## Restart Postfix

```bash
/etc/init.d/postfix restart
```

## Optional: auto-clean old emails

Create `/etc/cron.daily/mailarchive_clean` to delete emails older than 30 days:

```bash
chmod 755 /etc/cron.daily/mailarchive_clean
```

Contents of `/etc/cron.daily/mailarchive_clean`:

```bash
#!/bin/sh
find /var/archive/mail/ -type f -mtime +30 -exec rm "{}" \;
```