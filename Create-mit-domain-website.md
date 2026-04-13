# Create a new website with .mit.edu domain

These instructions cover creating a custom MIT subdomain and hosting a website on it. We typically use this for documentation websites (e.g. MIMIC, eICU). The example below uses `mimic-iv.mit.edu`.

---

## Step 1: Send an email to MIT networking

Email [email protected] requesting the new alias. Example:

> Hello,
>
> I would like to kindly ask for a new alias. Specifically: `mimic-iv.mit.edu` pointing to `mimic.mit.edu`. Please let me know if you need any other information.
>
> Best,
> Alistair

---

## Step 2: Set up webserver

Create the website directory:

```bash
mkdir /var/www/vhosts/mimic-iv.mit.edu
```

Create the nginx config file (copy from an existing one and modify):

```bash
cp /etc/nginx/conf.d/mimic_cxr.conf /etc/nginx/conf.d/mimic-iv.conf
```

Example contents of `/etc/nginx/conf.d/mimic-iv.conf`:

```nginx
server {
    listen      192.168.11.160:80;
    listen      18.13.52.202:80;
    server_name mimic-iv.mit.edu mimic-iv.physionet.org;

    charset     utf-8;

    root /var/www/vhosts/mimic-iv.mit.edu/html/;

    error_log /var/log/nginx/mimic-iv_error.log warn;
    access_log /var/log/nginx/mimic-iv_access.log;

    location / {
        port_in_redirect off;
    }
}
```

---

## Step 3: SSL Certificate

Follow the SSL certificate guide (skip the domain setup section): [[Web-servers HaProxy](https://claude.ai/chat/Web-servers-HaProxy)](Web-servers-HaProxy)

---

## Step 4: Build the HTML

Usually done with Hugo. See [[Deploy Hugo webserver](https://claude.ai/chat/Deploy-Hugo-webserver)](Deploy-Hugo-webserver) for setup details.# Create a new website with .mit.edu domain

These instructions cover creating a custom MIT subdomain and hosting a website on it. We typically use this for documentation websites (e.g. MIMIC, eICU). The example below uses `mimic-iv.mit.edu`.

---

## Step 1: Send an email to MIT networking

Email [email protected] requesting the new alias. Example:

> Hello,
>
> I would like to kindly ask for a new alias. Specifically: `mimic-iv.mit.edu` pointing to `mimic.mit.edu`. Please let me know if you need any other information.
>
> Best,
> Alistair

---

## Step 2: Set up webserver

Create the website directory:

```bash
mkdir /var/www/vhosts/mimic-iv.mit.edu
```

Create the nginx config file (copy from an existing one and modify):

```bash
cp /etc/nginx/conf.d/mimic_cxr.conf /etc/nginx/conf.d/mimic-iv.conf
```

Example contents of `/etc/nginx/conf.d/mimic-iv.conf`:

```nginx
server {
    listen      192.168.11.160:80;
    listen      18.13.52.202:80;
    server_name mimic-iv.mit.edu mimic-iv.physionet.org;

    charset     utf-8;

    root /var/www/vhosts/mimic-iv.mit.edu/html/;

    error_log /var/log/nginx/mimic-iv_error.log warn;
    access_log /var/log/nginx/mimic-iv_access.log;

    location / {
        port_in_redirect off;
    }
}
```

---

## Step 3: SSL Certificate

Follow the SSL certificate guide (skip the domain setup section): [[Web-servers HaProxy](https://claude.ai/chat/Web-servers-HaProxy)](Web-servers-HaProxy)

---

## Step 4: Build the HTML

Usually done with Hugo. See [[Deploy Hugo webserver](https://claude.ai/chat/Deploy-Hugo-webserver)](Deploy-Hugo-webserver) for setup details.