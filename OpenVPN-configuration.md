# OpenVPN configuration

We have several OpenVPN servers. SSL certificates for both client and server expire approximately every 5 years.

---

## Renew SSL certificates

### On the client (generate CSR)

You need two variables:
- `SERVER_DNS_NAME` — the DNS name (must match the IPP name in the server config)
- `SERVER_NAME-YYYY-MM` — a descriptive name with date

Example:
- `SERVER_DNS_NAME = scheherazade.mit.edu`
- `SERVER_NAME-YYYY-MM = fw3-vpn-2020-04`

```bash
cd /root/
export KEYNAME=SERVER_NAME-YYYY-MM
export KEYFQDN=SERVER_DNS_NAME

openssl req -new -nodes -newkey rsa:2048 \
  -keyout $KEYNAME.key \
  -out $KEYNAME.csr \
  -days 1825 \
  -subj "/C=US/ST=Massachusetts/L=Cambridge/O=Massachusetts Institute of Technology/OU=Laboratory for Computational Physiology/CN=$KEYFQDN/emailAddress=admin@ecg.mit.edu"

chmod 400 $KEYNAME.key
```

### On metropolis (sign the CSR with the CA)

The CA is stored on **metropolis** (the NFS server):

```bash
export KEYNAME=SERVER_NAME-YYYY-MM
cd /data/ecg.mit.edu/users/admin/NewLcpCA/

scp root@CLIENT_SERVER:/root/$KEYNAME.csr ./csr/
openssl ca -config openssl.my.cnf -policy policy_anything \
  -out certs/$KEYNAME.crt \
  -infiles csr/$KEYNAME.csr

scp certs/newlcpca.crt certs/$KEYNAME.crt root@CLIENT_SERVER:/root/
```

> The `openssl` command will ask for a password — use the FreeIPA admin account password.

---

## Verify the certificate

```bash
openssl verify -verbose -CAfile cacert.pem fw3-vpn-2020-04.crt
```

## Check expiration date

```bash
openssl x509 -noout -enddate -in fw3-vpn-2020-04.crt
```