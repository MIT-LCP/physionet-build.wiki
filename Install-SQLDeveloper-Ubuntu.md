# Install SQLDeveloper (Oracle Client) on Ubuntu

This guide covers installing SQLDeveloper on Ubuntu 16.04 LTS. SQLDeveloper is a client for accessing Oracle databases. You will need an Oracle account to download it, but it is free.

---

## Install Java

SQLDeveloper requires the Java Development Kit (JDK 8):

```bash
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-installer
sudo update-alternatives --config java
```

---

## Download SQLDeveloper

You can download SQLDeveloper from:

- Oracle website (requires Oracle account): http://www.oracle.com/technetwork/developer-tools/sql-developer/downloads/index.html

Download the **Linux (Other Platforms)** file. Example filename: `sqldeveloper-4.1.3.20.78-no-jre.zip`

---

## Extract SQLDeveloper

Install to `/opt`:

```bash
sudo unzip sqldeveloper-4.1.3.20.78-no-jre.zip -d /opt/
```

> Note: your version may be different — use tab complete.

Make the executable runnable and create a softlink:

```bash
sudo chmod +x /opt/sqldeveloper/sqldeveloper.sh
sudo ln -s /opt/sqldeveloper/sqldeveloper.sh /usr/local/bin/sqldeveloper
```

---

## Modify SQLDeveloper script

The original script may cause a `Permission denied` error. Open the script:

```bash
sudo nano /opt/sqldeveloper/sqldeveloper.sh
```

Replace the entire contents with:

```bash
#!/bin/bash
unset -v GNOME_DESKTOP_SESSION_ID
cd /opt/sqldeveloper/sqldeveloper/bin && bash sqldeveloper $*
```

Save with `CTRL+O`, `Enter`, then `CTRL+X`.

---

## First time configuration

Find your JDK path:

```bash
ls /usr/lib/jvm/
```

It should show `java-8-oracle`, so the full path is `/usr/lib/jvm/java-8-oracle`.

Run SQLDeveloper:

```bash
sqldeveloper
```

When prompted, type in the full JDK path. If asked to import previous preferences, click **Skip**.

---

## Add a desktop shortcut (optional)

```bash
cd /usr/share/applications/
sudo nano sqldeveloper.desktop
```

Paste the following:

```ini
[Desktop Entry]
Exec=sqldeveloper
Terminal=false
StartupNotify=true
Categories=GNOME;Oracle;
Type=Application
Icon=/opt/sqldeveloper/icon.png
Name=Oracle SQL Developer
```

Save the file, then update the desktop configuration:

```bash
sudo update-desktop-database
```

SQLDeveloper should now appear when searching for applications.

---

## Configure SQLDeveloper

To access hera/polya (the database servers with MIMIC, PHI and non-PHI data), see: [[Configure hera/polya in SQLDeveloper](https://claude.ai/chat/Configure-SQLDeveloper)](Configure-SQLDeveloper)