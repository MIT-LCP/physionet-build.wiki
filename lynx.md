# Send data to lynx, our file transfer server

Lynx is a server used to allow external collaborators to send files via SCP.

---

## Setup (sysadmin side)

1. Create the user an account on IPA (use zeus)
2. Assign the following **roles**: `remote`, `publicusers`
3. Assign the following **HBAC rules**: `DUMPS`, `publicusers`

---

## Instructions to send to the external collaborator

Replace `USERACCOUNT` with their account name.

**Step 1:** Set your password (first time only):

```bash
ssh USERACCOUNT@helios.mit.edu
```

**Step 2:** Set up the SSH tunnel (this command will NOT produce any output):

```bash
ssh -L 2200:192.168.11.170:22 USERACCOUNT@helios.mit.edu -N
```

**Step 3:** In a new terminal, send files via SCP:

```bash
scp -P 2200 ~/Desktop/files.txt localhost:~/
```

**Step 4 (optional):** SSH into the server to verify files arrived:

```bash
ssh -p 2200 localhost
```