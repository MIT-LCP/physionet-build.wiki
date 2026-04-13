<html><head></head><body><h1>Backups</h1>
<h2>Before you start</h2>
<p>If your computer is not listed in the table at the end of this page, send an email to the person managing backups with your IP address.</p>
<p>There is a <strong>100GB quota</strong> per user. If you need more space, mention it in the email.</p>
<p><strong>Default directories backed up:</strong></p>
<p><strong>Linux:</strong> <code>/home/</code>, <code>/etc/</code>, <code>/var/</code>, <code>/root/</code></p>
<p><strong>Mac:</strong> <code>/Users/</code>, <code>/etc/</code>, <code>/var/</code></p>
<p><strong>Windows:</strong> To be created.</p>
<blockquote>
<p>If you want any other directories backed up, let the sysadmin know.</p>
</blockquote>
<blockquote>
<p>✅ <strong>You don't need to do anything if the SSH root RSA key is already configured.</strong></p>
</blockquote>
<hr>
<h2>For backups in Linux</h2>
<p>Add the RSA key to the machine as root. Append the following line to <code>/root/.ssh/authorized_keys</code> (create the file/folder if they don't exist):</p>
<pre><code>ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDCzef0ekRXvurYPYFV0Q26v4pUm9Pzcr6/quP6v851Zix4JKnMcFvqCqAPePjSXZS3ZSn4NAB9+0sDMopMRaHXtn85/nT3JRn88mZ0/21ca5rwEK/oI4qRkdELDgfSrCmWKZ9Nr849BJ45S2G+JvEcXxQulenJQdSufVcwagJ81AM2Xm5dM4KmASMUcJHrPoRlA0JsDQZzCsKWb4C5olbpSlRf16VfByjAkQaBw09rb+WwYh6V1LrgmGauYNTWv64LQ3t4FN1pIeQcliG3JV43tkpksNGi9+6joLrtqdq/geKCMfdTctHoREMNitvVqhFqwyCy1ypNC1uOFWUO2Anx root@metis
</code></pre>
<blockquote>
<p><strong>Note:</strong> This is a single line.</p>
</blockquote>
<p>Edit <code>/etc/ssh/sshd_config</code> and set:</p>
<pre><code>PermitRootLogin without-password
RSAAuthentication yes
PubkeyAuthentication yes
</code></pre>
<p>Restart the SSH service (choose based on your Linux distro):</p>
<pre><code class="language-bash">/etc/init.d/sshd restart
/etc/init.d/ssh restart
service sshd restart
service ssh restart
systemctl restart sshd
</code></pre>
<hr>
<h2>For backups in Apple</h2>
<p>Add the RSA key to <code>/var/root/.ssh/authorized_keys</code> (create if it doesn't exist):</p>
<pre><code>ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDCzef0ekRXvurYPYFV0Q26v4pUm9Pzcr6/quP6v851Zix4JKnMcFvqCqAPePjSXZS3ZSn4NAB9+0sDMopMRaHXtn85/nT3JRn88mZ0/21ca5rwEK/oI4qRkdELDgfSrCmWKZ9Nr849BJ45S2G+JvEcXxQulenJQdSufVcwagJ81AM2Xm5dM4KmASMUcJHrPoRlA0JsDQZzCsKWb4C5olbpSlRf16VfByjAkQaBw09rb+WwYh6V1LrgmGauYNTWv64LQ3t4FN1pIeQcliG3JV43tkpksNGi9+6joLrtqdq/geKCMfdTctHoREMNitvVqhFqwyCy1ypNC1uOFWUO2Anx root@metis
</code></pre>
<blockquote>
<p><strong>Note:</strong> This is a single line.</p>
</blockquote>
<p>Edit <code>/etc/ssh/sshd_config</code>:</p>
<pre><code>PermitRootLogin without-password
RSAAuthentication yes
PubkeyAuthentication yes
</code></pre>
<p>Then go to <strong>System Preferences → Sharing → Remote Login</strong> and allow <strong>All Users</strong> or <strong>Administrators</strong>.</p>
<p>After this, provide your IP address to the person managing backups.</p>
<hr>
<h2>For backups in Windows</h2>
<p>To be created.</p>
<hr>
<h2>Backup locations</h2>
<ul>
<li><strong>Non-PHI</strong> backups → stored in <strong>metis</strong> (Holyoke)</li>
<li><strong>PHI</strong> backups → stored in <strong>rhea</strong> (Holyoke)</li>
</ul>
<p>A second set of backups is stored in <strong>brp1</strong>, which mirrors metis (non-PHI) and also holds backups for hera and aorta.</p>
<p>All backups are stored in <code>/backups</code>.</p>
<hr>
<h2>Lab Computers</h2>

IP | Hostname | Owner | OS | Backup | IPA | SSH root RSA key | Unattended Updates
-- | -- | -- | -- | -- | -- | -- | --
192.168.1.10 | titanx.ecg.mit.edu | Hall | Ubuntu | Excluding Postgres | Holyoke | Yes | Yes
192.168.1.12 | blossom.ecg.mit.edu | Hall | Ubuntu | Excluding Postgres | Holyoke | Yes | Yes
192.168.1.21 | eeyore.ecg.mit.edu | Hall | Ubuntu | Excluding Postgres | Holyoke | Yes | Yes
192.168.1.30 | blackbox.ecg.mit.edu | Lucas | Ubuntu | Excluding Postgres | Holyoke | Yes | Yes
192.168.1.38 | li-wei-pc.ecg.mit.edu | Li-wei (Office) | Ubuntu | Excluding Postgres and /home/ | NONE | Yes | No
192.168.1.44 | roger-pc.ecg.mit.edu | Roger | Windows | No | NONE | N/A | Yes
192.168.1.57 | benjamin-pc.ecg.mit.edu | Benjamin | Centos | No | Holyoke | No | ??
192.168.1.90 | breslow.ecg.mit.edu | Jesse | Ubuntu | No | NONE | No | ??
192.168.1.105 | n5.ecg.mit.edu | Cold room VM | Centos | Yes | Holyoke | Yes | Yes
192.168.1.120 | quadro.ecg.mit.edu | Tom | Ubuntu | Excluding Postgres | Holyoke | Yes | Yes
192.168.1.121 | axolotl.ecg.mit.edu | Jun Li | Ubuntu | Excluding Postgres | Holyoke | Yes | No
192.168.1.154 | lcp04.ecg.mit.edu | Ken Pierce | Apple | No | NONE | No | N/A
192.168.1.164 | hades.ecg.mit.edu | Cold room VM | Centos | Yes | Holyoke | Yes | Yes
192.168.1.231 | brp1.ecg.mit.edu | Cold room VM | Centos | Yes | Holyoke | Yes | Yes

</body></html>