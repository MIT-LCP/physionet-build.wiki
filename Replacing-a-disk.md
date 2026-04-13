<html><head></head><body><h1>Replacing a disk in a RAID array</h1>
<p>Replacing physical disks is necessary from time to time. This page documents the process used to replace failed disks in brp1 during January 2020.</p>
<hr>
<h2>Verify that disks are failing</h2>
<pre><code class="language-bash">tw_cli /c8 show
</code></pre>
<p>Example output showing failing disks:</p>
<pre><code>[root@brp1 ~]# tw_cli /c8 show
...
p5    CFG-OP-FAIL    -    1.82 TB   SATA  5   -            WDC WD2004FBYZ-01YC
p6    CFG-OP-FAIL    -    1.82 TB   SATA  6   -            WDC WD2004FBYZ-01YC
...
</code></pre>
<p><code>CFG-OP-FAIL</code> indicates a failing disk. brp1 uses a <strong>RAID-50</strong> setup — it can lose one drive per stripe (4 stripes of 6 disks each).</p>
<blockquote>
<p><strong>Note:</strong> <code>tw_cli</code> may not display serial numbers on brp1. To get serial numbers per port:</p>
</blockquote>
<pre><code class="language-bash">tw_cli /c8/p0 show serial
tw_cli /c8/p1 show serial
# ... up to p23
</code></pre>
<hr>
<h2>Eject the disk</h2>
<p>Before physically removing the disk, eject it (example for port p5):</p>
<pre><code class="language-bash">tw_cli /c8/p5 remove
</code></pre>
<hr>
<h2>Physically replace the disk</h2>
<p>Remove the failed disk and insert a replacement of ideally the same size (or larger).</p>
<hr>
<h2>Wait for the rebuild, or manually trigger a scan</h2>
<p>The rebuild should start automatically after insertion. To trigger it manually:</p>
<pre><code class="language-bash">tw_cli /c8 scan
</code></pre>
<hr>
<h2>Help! More than one disk failed!</h2>
<p>Replace <strong>one disk at a time</strong>, waiting at least a day between replacements to let the RAID fully rebuild and settle before replacing the next one.</p>
<hr>
<h2>Physical disk layout</h2>
<h3>brp1</h3>

Column 1 | Column 2 | Column 3 | Column 4
-- | -- | -- | --
— | — | — | —
— | — | — | C4/U0 - P19
— | — | — | —
C4/U0 - P8 | — | — | —
— | ??P5?? | ??P6?? | —
— | — | — | —


<h3>brp2</h3>
<p>brp2 has the same configuration as brp1 (same server model).</p></body></html>