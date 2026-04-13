# Deploy a Hugo website on webserver

Hugo is a static website engine. This page explains:
1. How to initialize a website on webserver to auto-build on git push (server side)
2. How to set up your local machine to deploy via `git push` (client side)

---

## Server side: Initialize webserver for a new website

> You only need to do this once per domain. The example below uses `criticaldata.mit.edu` and the `critical-data.git` repository — customize as needed.

**Prerequisites:**
- A website in a git repository with all necessary source files
- SSH access to webserver as `webuser`
- A super-user must create and chown the vhost folder:

```bash
sudo mkdir /var/www/vhosts/criticaldata.mit.edu
sudo chown webuser:privateadmins /var/www/vhosts/criticaldata.mit.edu
```

Open a shell on webserver:

```bash
ssh webuser@webserver
```

### Step 1: Create a bare repository on webserver

```bash
git clone --bare https://github.com/MIT-LCP/critical-data.git
```

### Step 2: Create a post-receive hook

Create the vhost directory:

```bash
mkdir /var/www/vhosts/criticaldata.mit.edu
```

Go to the hooks folder of the bare repo:

```bash
cd critical-data.git/hooks
```

Create the `post-receive` file. Customize `GIT_REPO`, `TMP_GIT_CLONE`, `PUBLIC_WWW`, and the theme clone URL:

```bash
echo 'GIT_REPO=$HOME/critical-data.git
TMP_GIT_CLONE=$HOME/tmp/critical-data
PUBLIC_WWW=/var/www/vhosts/criticaldata.mit.edu/html

# Clean out the current website
rm -rf $PUBLIC_WWW
mkdir $PUBLIC_WWW

# Clone the repo
/usr/bin/git clone $GIT_REPO $TMP_GIT_CLONE

# (optional) Clone the theme
mkdir -p $TMP_GIT_CLONE/themes
git clone https://github.com/devcows/hugo-universal-theme.git $TMP_GIT_CLONE/themes/hugo-universal-theme

echo "Building website in $PUBLIC_WWW"
/usr/bin/hugo -s $TMP_GIT_CLONE -d $PUBLIC_WWW
chown -R webuser:publicusers $PUBLIC_WWW
chmod -R 775 $PUBLIC_WWW
rm -rf $TMP_GIT_CLONE
exit' > critical-data.git/hooks/post-receive
```

### Step 3: Make the hook executable

```bash
chmod a+x critical-data.git/hooks/post-receive
```

### Step 4: Run the webhook manually (to initialize)

```bash
sh critical-data.git/hooks/post-receive
```

---

## Client side: Update the website via git push

Make sure your website works locally first:

```bash
hugo serve
```

### Add webserver as an upstream (one time only)

```bash
git remote add deploy ssh://webuser@webserver:/home/webuser/critical-data.git
```

### Make a change and commit it locally

> If there's no difference between your local repo and the server's copy, the post-receive hook won't run and the website won't update.

### Push to deploy

```bash
git push deploy
```