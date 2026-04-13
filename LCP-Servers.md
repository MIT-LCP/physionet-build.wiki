<html><head></head><body><h1>Servers running on LCP</h1>
<h2>Holyoke servers</h2>

Server | OS | IP | CPU | RAM | Side | Description | Services
-- | -- | -- | -- | -- | -- | -- | --
aphrodite | Centos 7.4.1708 | 192.168.99.106 | 2 | 1 GB | Private | OpenVPN server with hospital side servers (10.19.14.XXX) | OpenVPN
Zeus | Centos 7.7.1908 | 192.168.99.113 | 2 | 8 GB | Private | Main IPA server | LDAP, DNS, Nagios
Hera | Fedora 34 | 192.168.99.120 | 12 | 40 GB | Private | PHI Postgres server + raw data storage | Postgres
Rhea | Fedora 34 | 192.168.99.130 | 4 | 6 GB | Private | Backup server for the private side | RSYNC
Olympus | Fedora 34 | 192.168.99.140 | 3 | 8 GB | Private | Data storage for the private side | —
N1 | Fedora 34 | 192.168.99.101 | 8 | 32 GB | Private | — | —
N3 | Fedora 34 | 192.168.99.103 | 8 | 32 GB | Private | — | —
Physionet-staging | Debian 9 | 192.168.11.101 | 2 | 4 GB | Public | Physionet staging (work in progress) | —
Physionet-live | Debian 8 | 192.168.11.103 | 2 | 4 GB | Public | Physionet live (to redo) | —
Metis | Fedora 34 | 192.168.11.110 | 1 | 4 GB | Public | Backup server for LCP and public HolyOke (archive) | RSYNC
Prometheus | Fedora 34 | 192.168.11.111 | 2 | 4 GB | Public | Jumping site to the private part of HolyOke | SSH
Tukey | Centos 7.5.1804 | 192.168.11.123 | 2 | 4 GB | Public | NOT USED (Nov 2018) | —
Polya | Centos 7.7.1908 | 192.168.11.130 | 6 | 25 GB | Public | Public Postgres server | Postgres
Metropolis | Fedora 34 | 192.168.11.140 | 2 | 4 GB | Public | NFS4 server | NFS
Webserver | Fedora 34 | 192.168.11.160 | 4 | 10 GB | Public | Server for all LCP webpages | HTTPD, nginx, Postgres, mysql
Hermes / Helios | Fedora 34 | 192.168.11.200 | 1 | 5 GB | Public | FIREWALL — access from the outside world | SSH
QueryBuilder | Debian 9 | 192.168.11.135 | 4 | 40 GB | Public | Postgres DB server for the QueryBuilder website | Postgres
Lynx | Fedora 34 | 192.168.11.170 | 4 | 8 GB | Public | Dumping server from incoming DB. OLD — shutdown | —
Clifford1 | Centos 7.9.2009 | 192.168.11.221 | 8 | 4GB | Public | — | —
physionet3 | Centos 7.9.2009 | 192.168.11.213 | 2 | 4 GB | Public | — | —
physionet4 | Centos 7.9.2009 | 192.168.11.214 | 2 | 4 GB | Public | — | —
physionet8 | Debian 8 | 192.168.11.218 | 8 | 98 GB | Public | Backup for the Challenge server | Challenge server (not in IPA)


<hr>
<h2>IP addresses registered in CSAIL</h2>
<blockquote>
<p>These IPs may be old and might not belong to us. For a new IP from CSAIL, a new request should be made.</p>
</blockquote>
<pre><code>128.30.28.17  - mimic.csail.mit.edu
128.30.29.242 - physionet.csail.mit.edu
128.30.28.109 - physionetworks.csail.mit.edu
128.30.29.50  - heimdallr.csail.mit.edu
128.30.30.61  - physioforge.csail.mit.edu
128.30.30.88  - lcp.csail.mit.edu
128.30.30.137 - mimic2db.csail.mit.edu
128.30.28.104 - puerta.csail.mit.edu
128.30.28.104 - mimic2app.csail.mit.edu
</code></pre>
<hr>
<h2>How to connect to Holyoke physical servers</h2>
<p>To connect to Holyoke physical servers, add your public key to the ROOT account on the servers. Access through the firewall and then the public or private server.</p>
<h3>Creating new VMs</h3>
<ol>
<li>In the virtual manager window, click <strong>New</strong> (the computer icon below File)</li>
<li>Set the location as <strong>local</strong> and choose the OS image</li>
<li>Set the desired <strong>RAM and CPU</strong></li>
<li><strong>Create a new storage volume</strong></li>
<li>Set the proper network configuration:
<ul>
<li><strong>Public side</strong> → use <strong>BR3</strong></li>
<li><strong>Private side</strong> → use <strong>BR2</strong></li>
</ul>
</li>
<li>Set the machine to <strong>automatically boot on power up</strong></li>
</ol></body></html>