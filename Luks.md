# LUKS — Disk Encryption

## Create an encrypted partition

```bash
cryptsetup -y -v luksFormat /dev/sdb
```

## Unlock the partition

```bash
cryptsetup luksOpen /dev/sdb data
```

## Format the partition (first time only)

```bash
mkfs.xfs /dev/mapper/data
```

## Close the encrypted partition

```bash
cryptsetup luksClose data
```

## Add a keyfile to unlock the partition

```bash
cryptsetup luksAddKey /dev/sdb /root/.keyfile
```

## Open using a keyfile

```bash
cryptsetup luksOpen --key-file /root/.keyfile /dev/sdb data
```

## Backup the LUKS header

```bash
cryptsetup luksHeaderBackup /dev/sdb --header-backup-file /root/data.luks-header-backup
```

## Inspect encryption details

```bash
cryptsetup luksDump /dev/sdb
```

## Check partition status

```bash
cryptsetup -v status data
```