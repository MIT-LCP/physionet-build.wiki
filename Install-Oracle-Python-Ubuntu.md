# Install Oracle to work with Python on Ubuntu

This page describes the process of:

- Installing Oracle locally
- Adding a database package called `cx_Oracle` to Python
- Connecting to brp2/tesla through Python and SQLPlus

These notes cover the process for Ubuntu 15.04.

---

## Install needed dependencies

```bash
sudo apt-get install build-essential unzip python-dev libaio-dev
```

---

## Install the Oracle instant client

Download the following three packages from http://www.oracle.com/technetwork/database/features/instant-client/index-097480.html:

- Instant Client Package - Basic
- Instant Client Package - SQL*Plus
- Instant Client Package - SDK

Unzip the files and copy them to:

```
/opt/oracle/instantclient_12_1
```

If you get this error when running `sqlplus`:

```
sqlplus: error while loading shared libraries: libsqlplus.so: cannot open shared object file: No such file or directory
```

Find where `libsqlplus.so` is:

```bash
locate libsqlplus.so
# /opt/oracle/instantclient_12_1/libsqlplus.so
```

Then add it to your `~/.bash_profile`:

```bash
LD_LIBRARY_PATH=${LD_LIBRARY_PATH}:/opt/oracle/instantclient_12_1
export LD_LIBRARY_PATH
```

You'll also need a couple of symlinks (adjust version numbers if needed):

```bash
cd /opt/oracle/instantclient_12_1
ln -s libclntsh.so.12.1 libclntsh.so
ln -s libocci.so.12.1 libocci.so
```

---

## Set permissions

```bash
sudo chmod -R 755 /opt/oracle/
```

---

## Create a tnsnames.ora file

```bash
cd /opt/oracle/instantclient_12_1/network/admin/
touch tnsnames.ora
nano tnsnames.ora
```

Add connection details (replace `hostname` and `servicename`):

```
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = hostname)(PORT = 3308))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = servicename)
    )
  )
```

Example for **brp2**:

```
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = brp2.ecg.mit.edu)(PORT = 3308))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = mimic2.brp2.ecg.mit.edu)
    )
  )
```

Example for **Tesla**:

```
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = tesla.mimic.csail.mit.edu)(PORT = 3309))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = mimic2.tesla.mimic.csail.mit.edu)
    )
  )
```

---

## Check paths are set correctly

```bash
echo $DYLD_LIBRARY_PATH | grep "/opt/oracle/instantclient"
echo $PATH | grep "/opt/oracle/instantclient"
echo $ORACLE_HOME | grep "/opt/oracle/instantclient"
echo $TNS_ADMIN | grep "/opt/oracle/instantclient"
echo $CLASSPATH | grep "/opt/oracle/instantclient"
```

For any missing paths, add to `~/.bash_profile`:

```bash
export DYLD_LIBRARY_PATH=/opt/oracle/instantclient_12_1:$DYLD_LIBRARY_PATH
export PATH=/opt/oracle/instantclient_12_1:$PATH
export ORACLE_HOME=/opt/oracle/instantclient_12_1
export TNS_ADMIN=/opt/oracle/instantclient_12_1/network/admin
export CLASSPATH=$CLASSPATH:$ORACLE_HOME
```

---

## Install the Oracle library for Python

```bash
pip install cx_Oracle
```

If you get a linker error (`cannot find -lclntsh`), re-check that the symlinks were created:

```bash
cd /opt/oracle/instantclient_12_1
ln -s libclntsh.so.12.1 libclntsh.so
ln -s libocci.so.12.1 libocci.so
```

---

## Test the import

```python
import cx_Oracle
```

If you get `ImportError: libclntsh.so.12.1: cannot open shared object file`, it's likely an `LD_LIBRARY_PATH` issue — verify it points to your instantclient directory.

---

## Create SSH tunnel to enable connection

Open a tunnel and put it in the background:

```bash
# For brp2:
ssh -n -N -f -L 3308:localhost:1521 username@brp2

# For Tesla:
ssh -n -N -f -L 3309:localhost:1521 username@tesla
```

Useful commands for managing the connection:

```bash
ps aux | grep ssh
netstat -ap tcp
kill <process_id>
```

---

## Test it all works

### Connect with sqlplus

```bash
# For brp2:
sqlplus username@localhost:3308/mimic2.brp2.ecg.mit.edu

# For Tesla:
sqlplus username@localhost:3309/mimic2.tesla.mimic.csail.mit.edu
```

### Connect in Python

```python
import cx_Oracle

# dbservice = 'mimic2.brp2.ecg.mit.edu'
# dbservice = 'mimic2.tesla.mimic.csail.mit.edu'
dbstring = 'localhost:3308/' + dbservice
db = cx_Oracle.connect(username, password, dbstring)
cur = db.cursor()
print(db.version)

cur.execute("""
SELECT 'Hello World'
FROM dual
""")

print(cur.fetchall()[0][0])
```