<html><head></head><body><h1>User Management</h1>
<h2>Overview</h2>
<p>Users can be managed via web interface — no command line required. First, tunnel into the network:</p>
<pre><code class="language-bash">sshuttle -r &lt;USER_NAME&gt;@helios.mit.edu 192.168.11.0/24 192.168.99.0/24
</code></pre>
<p>Add the following to <code>/etc/hosts</code>:</p>
<pre><code>192.168.99.113 zeus zeus.ecg.mit.edu
192.168.1.164 mail.ecg.mit.edu mail hades.ecg.mit.edu hades
</code></pre>
<p>Then access any of these management interfaces:</p>
<ul>
<li>https://zeus.ecg.mit.edu</li>
<li>https://hades.ecg.mit.edu</li>
<li>https://poseidon.ecg.mit.edu</li>
</ul>
<blockquote>
<p>Use only one server at a time — they need to synchronize after every change. Default: <code>https://zeus.ecg.mit.edu</code></p>
</blockquote>
<hr>
<h2>Adding a user</h2>
<p>Log in and click <strong>Add user</strong>. In the <strong>Job title</strong> field, add context about the user's role and timeframe (e.g. "Super UROP September 2018-2019" or "Jesse July 2018-2019") to help track when to deactivate accounts.</p>
<p>Leave <strong>Class</strong> and <strong>GID</strong> fields empty.</p>
<blockquote>
<p>The temporary password expires within 6 hours — make sure the user changes it promptly.</p>
</blockquote>
<hr>
<h2>Deleting a user</h2>
<p>Periodically review Job titles or when a person leaves. Click <strong>Delete</strong> on the account — a prompt will ask to delete or preserve. Choose <strong>Preserve</strong> to keep the data but deactivate the account. Preserved accounts can be reactivated.</p>
<hr>
<h2>User access and groups</h2>
<p>Groups control folder permissions on servers (e.g. <code>mimic-phi</code> on Hera grants read/write access to PHI data folders).</p>
<p><strong>HBAC rules</strong> (under the Policy tab) control which servers each group can access:</p>

Group | Access
-- | --
CSAIL | Servers at CSAIL
DB | Non-PHI database servers
DUMPS | Data dump servers
LCP | Servers at MIT E25
PHI | PHI servers
PhysioNet | New PhysioNet servers
PrivateAdmins | ALL servers
PrivateUsers | PHI servers and private side of Holyoke
PublicUsers | Non-PHI servers
Remote | Remote access servers
brp2 | brp2 only

</body></html>