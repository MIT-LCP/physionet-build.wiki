# SSH tunnel

To create an SSH tunnel through a firewall, you bind a port from the remote host to a local port.

## Basic example

Bind port 2222 from the firewall to port 4444 on your local machine:

```bash
ssh firewall -L 4444:localhost:2222
```

Bind port 22 from pc57 to port 2222 on the firewall:

```bash
ssh pc57 -L 2222:localhost:22
```

Now you have a tunnel connecting your local port 4444 to pc57 on port 22. In a new terminal, connect with:

```bash
ssh localhost -p 4444
```

---

## sshuttle

A simpler alternative for routing traffic through an SSH connection:

```bash
brew install sshuttle
```

```bash
sshuttle -r helios.mit.edu 192.168.11.0/0
```