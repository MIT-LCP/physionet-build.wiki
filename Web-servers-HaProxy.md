# Web-servers and HaProxy

Most website A/CNAME records point to CSAIL. From CSAIL they are redirected to Holyoke via **HaProxy**.

Traffic can be redirected in two ways:
- Internal via OpenVPN (slow)
- External via HTTPS (preferred)

---

## Architecture

- Communication from `puerta` to `webserver` is encrypted using the CA file: `/etc/haproxy/webserver-ca-2020.crt`
- On `webserver`, nginx decrypts the communication using a `crt` and `key` file located at `/etc/nginx/ssl/`

---

## Create a new CRT and key for webserver

```bash
export KEYNAME=webserver-2020-2021
export KEYFQDN=webserver.ecg.mit.edu

# Generate the key and CSR
openssl req -new -nodes -newkey rsa:2048 \
  -keyout $KEYNAME.key \
  -out $KEYNAME.csr \
  -days 1825 \
  -subj "/C=US/ST=Massachusetts/L=Cambridge/O=Massachusetts Institute of Technology/OU=Laboratory for Computational Physiology/CN=$KEYFQDN/emailAddress=admin@ecg.mit.edu"

# Sign with the CA
openssl x509 -req -days 365 \
  -in $KEYNAME.csr \
  -CA webserver-ca-2020.crt \
  -CAkey webserver-ca-2020.key \
  -CAcreateserial \
  -out $KEYNAME.crt
```

---

## Inspect certificate details

```bash
openssl x509 -text -noout -in webserver-2020-2021.crt
```