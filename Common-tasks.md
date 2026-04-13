<html><head></head><body><h1>Common tasks</h1>
<h2>Check for backup errors</h2>
<p>Backups run on three servers: <strong>metis</strong> (192.168.11.110), <strong>brp1</strong> (192.168.1.231), and <strong>rhea</strong> (192.168.99.130).</p>
<p>SSH into each and check for errors:</p>
<pre><code class="language-bash">tail -n 200 /var/log/rsnapshot | grep ERROR
</code></pre>
<p>Common known failures:</p>
<ul>
<li><code>192.168.1.57</code> (Benjamin's PC) — turned off when he leaves, backup will always fail</li>
<li><code>192.168.1.41</code> (Chen's old computer) — never removed from backup config</li>
</ul>
<p>An email is also generated after every backup run with a summary.</p>
<hr>
<h2>Disable user accounts</h2>
<p>Every month, review user accounts and disable any that are no longer needed.</p>
<hr>
<h2>Check who entered the firewalls</h2>
<p>Use the <code>last</code> command on each firewall server:</p>

Server | Description
-- | --
heimdallr.csail.mit.edu | Firewall at CSAIL
scheherazade.mit.edu | Firewall at LCP
helios.mit.edu | Firewall at Holyoke
nezha.mit.edu | Firewall on 2nd floor — root SSH key only
imes-firewall.mit.edu | Physical firewall at Holyoke — root SSH key only (use only for physical server access)


<hr>
<h2>Nagios</h2>
<ul>
<li>Keep Nagios up to date!</li>
<li>Review the dashboard at: <code>https://zeus.ecg.mit.edu/nagios/</code> (requires <code>sshholyoke</code> tunnel in another terminal)</li>
</ul>
<h3>Add a new contact for email notifications</h3>
<p>Edit <code>/etc/nagios/objects/contacts.cfg</code>:</p>
<pre><code>define contact{
    contact_name                    Bob
    alias                           Bob
    service_notification_period     24x7
    host_notification_period        24x7
    service_notification_options    w,u,c,r,f,s
    host_notification_options       d,u,r,f,s
    service_notification_commands   notify-service-by-email
    host_notification_commands      notify-host-by-email
    email                           bob@example.com
}
</code></pre>
<h3>Add a new Nagios service</h3>
<ol>
<li>Edit <code>/etc/nagios/objects/services.cfg</code> on zeus (for standard plugins), or</li>
<li>Write a custom plugin in <code>/usr/lib64/nagios/plugins/</code> (Python with pynag):</li>
</ol>
<pre><code class="language-python">from pynag.Plugins import PluginHelper, critical, warning, ok
from requests import get, codes

plugin = PluginHelper()
r = get(url=url)
if r.status_code == codes.ok:
    plugin.status(ok)
elif r.status_code &gt;= codes.internal_server_error:
    plugin.status(critical)
    plugin.add_summary("Website %s status code %s" % (url, r.status_code))
else:
    plugin.status(warning)
    plugin.add_summary("Website %s status code %s" % (url, r.status_code))
plugin.exit()
</code></pre>
<ol start="3">
<li>Register the command in <code>/etc/nagios/nrpe.cfg</code>:</li>
</ol>
<pre><code>command[check_website_status]=/usr/lib64/nagios/plugins/check_website_status
</code></pre>
<ol start="4">
<li>Add the service in <code>/etc/nagios/objects/services.cfg</code>:</li>
</ol>
<pre><code>define service{
    use                     faster-service
    name                    check_website_status
    check_command           check_nrpe!check_website_status
    service_description     ALL Websites status
    host_name               zeus
}
</code></pre>
<hr>
<h2>LCP Personnel page</h2>
<p>Keep the personnel page up to date at: <code>http://lcp.mit.edu/login</code></p>
<p>Move users to the correct category when they leave. The page is <strong>automatically populated</strong> from the LCP registration form — it is <strong>not</strong> synchronized with the IPA server.</p></body></html>