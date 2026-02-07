<html>
<body>
<!--StartFragment--><h1 data-start="347" data-end="397">WireGuard on Proxmox — Canonical Setup Runbook</h1>
<p data-start="398" data-end="422"><strong data-start="398" data-end="422">Lessons Learned v1.0</strong></p>
<hr data-start="424" data-end="427">
<h2 data-start="429" data-end="471">0. Design Decisions (Important Context)</h2>
<h3 data-start="473" data-end="505">Final Architecture (Correct)</h3>
<p data-start="507" data-end="565">This is the <strong data-start="519" data-end="564">validated, correct end-state architecture</strong>:</p>
<ul data-start="567" data-end="816">
<li data-start="567" data-end="621">
<p data-start="569" data-end="621">WireGuard runs in a <strong data-start="589" data-end="605">dedicated VM</strong>, <strong data-start="607" data-end="614">not</strong> an LXC</p>
</li>
<li data-start="622" data-end="660">
<p data-start="624" data-end="660">Proxmox and SSH are <strong data-start="644" data-end="660">LAN/VPN only</strong></p>
</li>
<li data-start="661" data-end="694">
<p data-start="663" data-end="694">Router exposes <strong data-start="678" data-end="694">one UDP port</strong></p>
</li>
<li data-start="695" data-end="744">
<p data-start="697" data-end="744">Clients (desktop + phone) connect via WireGuard</p>
</li>
<li data-start="745" data-end="816">
<p data-start="747" data-end="816">LAN traffic is routed through the VPN via <strong data-start="789" data-end="816">NAT on the WireGuard VM</strong></p>
</li>
</ul>
<blockquote data-start="818" data-end="880">
<p data-start="820" data-end="880">✅ This is the correct long-term design for a secure homelab.</p>
</blockquote>
<hr data-start="882" data-end="885">
<h2 data-start="887" data-end="923">1. VM Creation (Terraform Target)</h2>
<h3 data-start="925" data-end="947">VM Characteristics</h3>
<ul data-start="949" data-end="1112">
<li data-start="949" data-end="987">
<p data-start="951" data-end="987"><strong data-start="951" data-end="958">OS:</strong> Linux Mint / Ubuntu / Debian</p>
</li>
<li data-start="988" data-end="1005">
<p data-start="990" data-end="1005"><strong data-start="990" data-end="998">CPU:</strong> 1 vCPU</p>
</li>
<li data-start="1006" data-end="1030">
<p data-start="1008" data-end="1030"><strong data-start="1008" data-end="1016">RAM:</strong> 512 MB – 1 GB</p>
</li>
<li data-start="1031" data-end="1066">
<p data-start="1033" data-end="1066"><strong data-start="1033" data-end="1041">NIC:</strong> Bridged to LAN (<code data-start="1058" data-end="1065">vmbr0</code>)</p>
</li>
<li data-start="1067" data-end="1112">
<p data-start="1069" data-end="1112"><strong data-start="1069" data-end="1076">IP:</strong> Static DHCP reservation recommended</p>
</li>
</ul>
<h3 data-start="1114" data-end="1121">Why</h3>
<ul data-start="1123" data-end="1248">
<li data-start="1123" data-end="1165">
<p data-start="1125" data-end="1165">WireGuard depends on <strong data-start="1146" data-end="1165">kernel features</strong></p>
</li>
<li data-start="1166" data-end="1203">
<p data-start="1168" data-end="1203">Avoids LXC permission/module issues</p>
</li>
<li data-start="1204" data-end="1248">
<p data-start="1206" data-end="1248">Clean lifecycle for <strong data-start="1226" data-end="1248">Ansible automation</strong></p>
</li>
</ul>
<hr data-start="1250" data-end="1253">
<h2 data-start="1255" data-end="1300">2. WireGuard Installation (Ansible Target)</h2>
<pre class="overflow-visible! px-0!" data-start="1302" data-end="1369"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>apt update
apt install -y wireguard iptables-persistent
</span></span></code></div></div></pre>
<h3 data-start="1371" data-end="1387">Kernel Check</h3>
<pre class="overflow-visible! px-0!" data-start="1389" data-end="1447"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> modprobe wireguard
lsmod | grep wireguard
</span></span></code></div></div></pre>
<hr data-start="1449" data-end="1452">
<h2 data-start="1454" data-end="1481">3. Server Key Generation</h2>
<pre class="overflow-visible! px-0!" data-start="1483" data-end="1586"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">umask</span></span><span> 077
wg genkey | </span><span><span class="hljs-built_in">tee</span></span><span> /etc/wireguard/server.key | wg pubkey &gt; /etc/wireguard/server.pub
</span></span></code></div></div></pre>
<ul data-start="1588" data-end="1667">
<li data-start="1588" data-end="1628">
<p data-start="1590" data-end="1628"><code data-start="1590" data-end="1602">server.key</code> → <strong data-start="1605" data-end="1628">never leaves the VM</strong></p>
</li>
<li data-start="1629" data-end="1667">
<p data-start="1631" data-end="1667"><code data-start="1631" data-end="1643">server.pub</code> → copied to all clients</p>
</li>
</ul>
<hr data-start="1669" data-end="1672">
<h2 data-start="1674" data-end="1716">4. Minimal <code data-start="1688" data-end="1698">wg0.conf</code> (Safe First Boot)</h2>
<h3 data-start="1718" data-end="1741">Important Principle</h3>
<blockquote data-start="1743" data-end="1803">
<p data-start="1745" data-end="1803">👉 <strong data-start="1748" data-end="1803">Bring up the interface before adding NAT or routing</strong></p>
</blockquote>
<pre class="overflow-visible! px-0!" data-start="1805" data-end="1902"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[Interface]</span></span><span>
</span><span><span class="hljs-attr">Address</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.1</span></span><span>/</span><span><span class="hljs-number">24</span></span><span>
</span><span><span class="hljs-attr">ListenPort</span></span><span> = </span><span><span class="hljs-number">51820</span></span><span>
</span><span><span class="hljs-attr">PrivateKey</span></span><span> = &lt;server private key&gt;
</span></span></code></div></div></pre>
<h3 data-start="1904" data-end="1922">Start Manually</h3>
<pre class="overflow-visible! px-0!" data-start="1924" data-end="1969"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> wg-quick up wg0
</span><span><span class="hljs-built_in">sudo</span></span><span> wg show
</span></span></code></div></div></pre>
<hr data-start="1971" data-end="1974">
<h2 data-start="1976" data-end="2015">5. Client (Desktop) Test — LAN First</h2>
<h3 data-start="2017" data-end="2044">Client Config (Desktop)</h3>
<pre class="overflow-visible! px-0!" data-start="2046" data-end="2245"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[Interface]</span></span><span>
</span><span><span class="hljs-attr">PrivateKey</span></span><span> = &lt;client private key&gt;
</span><span><span class="hljs-attr">Address</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.2</span></span><span>/</span><span><span class="hljs-number">32</span></span><span>

</span><span><span class="hljs-section">[Peer]</span></span><span>
</span><span><span class="hljs-attr">PublicKey</span></span><span> = &lt;server public key&gt;
</span><span><span class="hljs-attr">Endpoint</span></span><span> = </span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">1.130</span></span><span>:</span><span><span class="hljs-number">51820</span></span><span>
</span><span><span class="hljs-attr">AllowedIPs</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.1</span></span><span>/</span><span><span class="hljs-number">32</span></span><span>
</span><span><span class="hljs-attr">PersistentKeepalive</span></span><span> = </span><span><span class="hljs-number">25</span></span><span>
</span></span></code></div></div></pre>
<h3 data-start="2247" data-end="2255">Goal</h3>
<ul data-start="2257" data-end="2312">
<li data-start="2257" data-end="2280">
<p data-start="2259" data-end="2280">Prove handshake works</p>
</li>
<li data-start="2281" data-end="2312">
<p data-start="2283" data-end="2312">Avoid routing LAN traffic yet</p>
</li>
</ul>
<hr data-start="2314" data-end="2317">
<h2 data-start="2319" data-end="2347">6. Add NAT + Forwarding</h2>
<p data-start="2348" data-end="2378"><em data-start="2348" data-end="2378">(Only After Handshake Works)</em></p>
<h3 data-start="2380" data-end="2401">Enable Forwarding</h3>
<pre class="overflow-visible! px-0!" data-start="2403" data-end="2446"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sysctl -w net.ipv4.ip_forward=1
</span></span></code></div></div></pre>
<h3 data-start="2448" data-end="2480">Final <code data-start="2458" data-end="2468">wg0.conf</code> (NAT Rules)</h3>
<pre class="overflow-visible! px-0!" data-start="2482" data-end="2827"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-attr">PostUp</span></span><span>   = iptables -A FORWARD -i wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -A FORWARD -o wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE

</span><span><span class="hljs-attr">PostDown</span></span><span> = iptables -D FORWARD -i wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -D FORWARD -o wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -t nat -D POSTROUTING -o ens18 -j MASQUERADE
</span></span></code></div></div></pre>
<blockquote data-start="2829" data-end="2875">
<p data-start="2831" data-end="2875">⚠️ Replace <code data-start="2842" data-end="2849">ens18</code> with your actual LAN NIC.</p>
</blockquote>
<h3 data-start="2877" data-end="2898">Restart WireGuard</h3>
<pre class="overflow-visible! px-0!" data-start="2900" data-end="2955"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> wg-quick down wg0
</span><span><span class="hljs-built_in">sudo</span></span><span> wg-quick up wg0
</span></span></code></div></div></pre>
<hr data-start="2957" data-end="2960">
<h2 data-start="2962" data-end="2990">7. Router Port Forwarding</h2>
<h3 data-start="2992" data-end="3023">Only Rule That Should Exist</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Field | Value
-- | --
Protocol | UDP
WAN Port | 51820
LAN IP | WireGuard VM
LAN Port | 51820
Remote IP | Any

</div></div>
<blockquote data-start="3167" data-end="3219">
<p data-start="3169" data-end="3219">❌ No other ports exposed<br data-start="3193" data-end="3196">
❌ No DMZ<br data-start="3206" data-end="3209">
❌ No TCP</p>
</blockquote>
<hr data-start="3221" data-end="3224">
<h2 data-start="3226" data-end="3258">8. Phone Client Configuration</h2>
<pre class="overflow-visible! px-0!" data-start="3260" data-end="3457"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[Interface]</span></span><span>
</span><span><span class="hljs-attr">Address</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.3</span></span><span>/</span><span><span class="hljs-number">32</span></span><span>
</span><span><span class="hljs-attr">DNS</span></span><span> = </span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">1.1</span></span><span>

</span><span><span class="hljs-section">[Peer]</span></span><span>
</span><span><span class="hljs-attr">PublicKey</span></span><span> = &lt;server public key&gt;
</span><span><span class="hljs-attr">Endpoint</span></span><span> = &lt;public-ip&gt;:</span><span><span class="hljs-number">51820</span></span><span>
</span><span><span class="hljs-attr">AllowedIPs</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.0</span></span><span>/</span><span><span class="hljs-number">24</span></span><span>, </span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">1.0</span></span><span>/</span><span><span class="hljs-number">24</span></span><span>
</span><span><span class="hljs-attr">PersistentKeepalive</span></span><span> = </span><span><span class="hljs-number">25</span></span><span>
</span></span></code></div></div></pre>
<blockquote data-start="3459" data-end="3516">
<p data-start="3461" data-end="3516">📱 <strong data-start="3464" data-end="3516">Phones always require <code data-start="3488" data-end="3514">PersistentKeepalive = 25</code></strong></p>
</blockquote>
<hr data-start="3518" data-end="3521">
<h2 data-start="3523" data-end="3555">9. Public Access Verification</h2>
<h3 data-start="3557" data-end="3570">On Server</h3>
<pre class="overflow-visible! px-0!" data-start="3572" data-end="3596"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> wg show
</span></span></code></div></div></pre>
<h3 data-start="3598" data-end="3610">Expected</h3>
<ul data-start="3612" data-end="3660">
<li data-start="3612" data-end="3632">
<p data-start="3614" data-end="3632"><code data-start="3614" data-end="3632">latest handshake</code></p>
</li>
<li data-start="3633" data-end="3660">
<p data-start="3635" data-end="3660">RX/TX counters increasing</p>
</li>
</ul>
<h3 data-start="3662" data-end="3698">Authoritative Test (Do Not Skip)</h3>
<pre class="overflow-visible! px-0!" data-start="3700" data-end="3744"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>tcpdump -n -i any udp port 51820
</span></span></code></div></div></pre>
<blockquote data-start="3746" data-end="3838">
<p data-start="3748" data-end="3838">✅ <code data-start="3750" data-end="3759">tcpdump</code> is the <strong data-start="3767" data-end="3776">truth</strong><br data-start="3776" data-end="3779">
❌ Online port test sites are unreliable for UDP/WireGuard</p>
</blockquote>
<hr data-start="3840" data-end="3843">
<h2 data-start="3845" data-end="3874">10. Lockdown (Final State)</h2>
<ul data-start="3876" data-end="4023">
<li data-start="3876" data-end="3927">
<p data-start="3878" data-end="3927">❌ Remove all router forwards except <strong data-start="3914" data-end="3927">UDP 51820</strong></p>
</li>
<li data-start="3928" data-end="3958">
<p data-start="3930" data-end="3958">❌ No public Proxmox (<code data-start="3951" data-end="3957">8006</code>)</p>
</li>
<li data-start="3959" data-end="3983">
<p data-start="3961" data-end="3983">❌ No public SSH (<code data-start="3978" data-end="3982">22</code>)</p>
</li>
<li data-start="3984" data-end="4023">
<p data-start="3986" data-end="4023">✅ Proxmox reachable <strong data-start="4006" data-end="4022">only via VPN</strong>:</p>
</li>
</ul>
<pre class="overflow-visible! px-0!" data-start="4025" data-end="4059"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>https:</span><span><span class="hljs-comment">//192.168.1.150:8006</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="4061" data-end="4064">
<h1 data-start="4066" data-end="4103">Mistakes Made (And Why They Matter)</h1>
<p data-start="4105" data-end="4163">This section is the <strong data-start="4125" data-end="4142">most valuable</strong> for future rebuilds.</p>
<hr data-start="4165" data-end="4168">
<h2 data-start="4170" data-end="4202">❌ Mistake 1: WireGuard in LXC</h2>
<p data-start="4204" data-end="4216"><strong data-start="4204" data-end="4216">Symptoms</strong></p>
<ul data-start="4217" data-end="4269">
<li data-start="4217" data-end="4234">
<p data-start="4219" data-end="4234"><code data-start="4219" data-end="4228">wg show</code> empty</p>
</li>
<li data-start="4235" data-end="4249">
<p data-start="4237" data-end="4249">No interface</p>
</li>
<li data-start="4250" data-end="4269">
<p data-start="4252" data-end="4269">Permission errors</p>
</li>
</ul>
<p data-start="4271" data-end="4278"><strong data-start="4271" data-end="4278">Why</strong></p>
<ul data-start="4279" data-end="4346">
<li data-start="4279" data-end="4310">
<p data-start="4281" data-end="4310">WireGuard is kernel-dependent</p>
</li>
<li data-start="4311" data-end="4346">
<p data-start="4313" data-end="4346">LXC adds complexity and fragility</p>
</li>
</ul>
<p data-start="4348" data-end="4356"><strong data-start="4348" data-end="4356">Rule</strong></p>
<blockquote data-start="4357" data-end="4396">
<p data-start="4359" data-end="4396"><strong data-start="4359" data-end="4396">Run WireGuard in a VM, not an LXC</strong></p>
</blockquote>
<hr data-start="4398" data-end="4401">
<h2 data-start="4403" data-end="4439">❌ Mistake 2: Adding NAT Too Early</h2>
<p data-start="4441" data-end="4453"><strong data-start="4441" data-end="4453">Symptoms</strong></p>
<ul data-start="4454" data-end="4506">
<li data-start="4454" data-end="4476">
<p data-start="4456" data-end="4476">VM locked itself out</p>
</li>
<li data-start="4477" data-end="4506">
<p data-start="4479" data-end="4506">SSH and console unreachable</p>
</li>
</ul>
<p data-start="4508" data-end="4515"><strong data-start="4508" data-end="4515">Why</strong></p>
<ul data-start="4516" data-end="4599">
<li data-start="4516" data-end="4567">
<p data-start="4518" data-end="4567">iptables rules applied before verifying interface</p>
</li>
<li data-start="4568" data-end="4599">
<p data-start="4570" data-end="4599">Wrong NIC names break routing</p>
</li>
</ul>
<p data-start="4601" data-end="4609"><strong data-start="4601" data-end="4609">Rule</strong></p>
<blockquote data-start="4610" data-end="4650">
<p data-start="4612" data-end="4650"><strong data-start="4612" data-end="4650">Bring up wg0 → test → then add NAT</strong></p>
</blockquote>
<hr data-start="4652" data-end="4655">
<h2 data-start="4657" data-end="4714">❌ Mistake 3: Forgetting the Client Was Still Connected</h2>
<p data-start="4716" data-end="4728"><strong data-start="4716" data-end="4728">Symptoms</strong></p>
<ul data-start="4729" data-end="4775">
<li data-start="4729" data-end="4751">
<p data-start="4731" data-end="4751">“Proxmox is offline”</p>
</li>
<li data-start="4752" data-end="4775">
<p data-start="4754" data-end="4775">Router UI unreachable</p>
</li>
</ul>
<p data-start="4777" data-end="4784"><strong data-start="4777" data-end="4784">Why</strong></p>
<ul data-start="4785" data-end="4836">
<li data-start="4785" data-end="4836">
<p data-start="4787" data-end="4836">Client routed LAN traffic through a broken tunnel</p>
</li>
</ul>
<p data-start="4838" data-end="4846"><strong data-start="4838" data-end="4846">Rule</strong></p>
<blockquote data-start="4847" data-end="4900">
<p data-start="4849" data-end="4900"><strong data-start="4849" data-end="4900">Always disconnect clients before server changes</strong></p>
</blockquote>
<hr data-start="4902" data-end="4905">
<h2 data-start="4907" data-end="4954">❌ Mistake 4: Trusting Online Port Test Sites</h2>
<p data-start="4956" data-end="4968"><strong data-start="4956" data-end="4968">Symptoms</strong></p>
<ul data-start="4969" data-end="5029">
<li data-start="4969" data-end="4992">
<p data-start="4971" data-end="4992">“Port closed” reports</p>
</li>
<li data-start="4993" data-end="5029">
<p data-start="4995" data-end="5029">False confidence router was broken</p>
</li>
</ul>
<p data-start="5031" data-end="5038"><strong data-start="5031" data-end="5038">Why</strong></p>
<ul data-start="5039" data-end="5089">
<li data-start="5039" data-end="5057">
<p data-start="5041" data-end="5057">WireGuard is UDP</p>
</li>
<li data-start="5058" data-end="5089">
<p data-start="5060" data-end="5089">No response to invalid probes</p>
</li>
</ul>
<p data-start="5091" data-end="5099"><strong data-start="5091" data-end="5099">Rule</strong></p>
<blockquote data-start="5100" data-end="5140">
<p data-start="5102" data-end="5140"><strong data-start="5102" data-end="5140">tcpdump &gt; all online port checkers</strong></p>
</blockquote>
<hr data-start="5142" data-end="5145">
<h2 data-start="5147" data-end="5182">❌ Mistake 5: Wrong Port on Phone</h2>
<p data-start="5184" data-end="5196"><strong data-start="5184" data-end="5196">Symptoms</strong></p>
<ul data-start="5197" data-end="5226">
<li data-start="5197" data-end="5211">
<p data-start="5199" data-end="5211">Packets seen</p>
</li>
<li data-start="5212" data-end="5226">
<p data-start="5214" data-end="5226">No handshake</p>
</li>
</ul>
<p data-start="5228" data-end="5235"><strong data-start="5228" data-end="5235">Why</strong></p>
<ul data-start="5236" data-end="5283">
<li data-start="5236" data-end="5283">
<p data-start="5238" data-end="5283">Endpoint port mismatch silently drops packets</p>
</li>
</ul>
<p data-start="5285" data-end="5293"><strong data-start="5285" data-end="5293">Rule</strong></p>
<blockquote data-start="5294" data-end="5345">
<p data-start="5296" data-end="5345"><strong data-start="5296" data-end="5345">Endpoint port must match <code data-start="5323" data-end="5335">ListenPort</code> exactly</strong></p>
</blockquote>
<hr data-start="5347" data-end="5350">
<h2 data-start="5352" data-end="5397">❌ Mistake 6: Wrong Subnet (<code data-start="5382" data-end="5387">190</code> vs <code data-start="5391" data-end="5396">192</code>)</h2>
<p data-start="5399" data-end="5411"><strong data-start="5399" data-end="5411">Symptoms</strong></p>
<ul data-start="5412" data-end="5445">
<li data-start="5412" data-end="5427">
<p data-start="5414" data-end="5427">VPN connected</p>
</li>
<li data-start="5428" data-end="5445">
<p data-start="5430" data-end="5445">LAN unreachable</p>
</li>
</ul>
<p data-start="5447" data-end="5454"><strong data-start="5447" data-end="5454">Why</strong></p>
<ul data-start="5455" data-end="5515">
<li data-start="5455" data-end="5486">
<p data-start="5457" data-end="5486"><code data-start="5457" data-end="5469">AllowedIPs</code> controls routing</p>
</li>
<li data-start="5487" data-end="5515">
<p data-start="5489" data-end="5515">One digit broke everything</p>
</li>
</ul>
<p data-start="5517" data-end="5525"><strong data-start="5517" data-end="5525">Rule</strong></p>
<blockquote data-start="5526" data-end="5580">
<p data-start="5528" data-end="5580"><strong data-start="5528" data-end="5580">Double-check subnets; clients trust them blindly</strong></p>
</blockquote>
<hr data-start="5582" data-end="5585">
<h2 data-start="5587" data-end="5637">❌ Mistake 7: Expecting <code data-start="5613" data-end="5622">wg show</code> Without <code data-start="5631" data-end="5637">sudo</code></h2>
<p data-start="5639" data-end="5651"><strong data-start="5639" data-end="5651">Symptoms</strong></p>
<ul data-start="5652" data-end="5679">
<li data-start="5652" data-end="5679">
<p data-start="5654" data-end="5679">“Operation not permitted”</p>
</li>
</ul>
<p data-start="5681" data-end="5688"><strong data-start="5681" data-end="5688">Why</strong></p>
<ul data-start="5689" data-end="5715">
<li data-start="5689" data-end="5715">
<p data-start="5691" data-end="5715">Requires <code data-start="5700" data-end="5715">CAP_NET_ADMIN</code></p>
</li>
</ul>
<p data-start="5717" data-end="5725"><strong data-start="5717" data-end="5725">Rule</strong></p>
<blockquote data-start="5726" data-end="5762">
<p data-start="5728" data-end="5762"><strong data-start="5728" data-end="5762">Always <code data-start="5737" data-end="5751">sudo wg show</code> on Linux</strong></p>
</blockquote>
<hr data-start="5764" data-end="5767">
<h2 data-start="5769" data-end="5809">Terraform / Ansible Translation Hints</h2>
<h3 data-start="5811" data-end="5824">Terraform</h3>
<ul data-start="5826" data-end="5906">
<li data-start="5826" data-end="5847">
<p data-start="5828" data-end="5847">Proxmox VM resource</p>
</li>
<li data-start="5848" data-end="5878">
<p data-start="5850" data-end="5878">Static IP / DHCP reservation</p>
</li>
<li data-start="5879" data-end="5906">
<p data-start="5881" data-end="5906">Cloud-init user + SSH key</p>
</li>
</ul>
<h3 data-start="5908" data-end="5919">Ansible</h3>
<ul data-start="5921" data-end="6058">
<li data-start="5921" data-end="5940">
<p data-start="5923" data-end="5940">Install WireGuard</p>
</li>
<li data-start="5941" data-end="5969">
<p data-start="5943" data-end="5969">Generate keys (idempotent)</p>
</li>
<li data-start="5970" data-end="5991">
<p data-start="5972" data-end="5991">Template <code data-start="5981" data-end="5991">wg0.conf</code></p>
</li>
<li data-start="5992" data-end="6014">
<p data-start="5994" data-end="6014">Enable IP forwarding</p>
</li>
<li data-start="6015" data-end="6037">
<p data-start="6017" data-end="6037">Apply iptables rules</p>
</li>
<li data-start="6038" data-end="6058">
<p data-start="6040" data-end="6058">Restart <code data-start="6048" data-end="6058">wg-quick</code></p>
</li>
</ul>
<hr data-start="6060" data-end="6063">
<h2 data-start="6065" data-end="6105">Final Operational Rules (Print These)</h2>
<ol data-start="6107" data-end="6355">
<li data-start="6107" data-end="6140">
<p data-start="6110" data-end="6140">One VM per security boundary</p>
</li>
<li data-start="6141" data-end="6168">
<p data-start="6144" data-end="6168"><code data-start="6144" data-end="6149">wg0</code> first, NAT later</p>
</li>
<li data-start="6169" data-end="6212">
<p data-start="6172" data-end="6212">Disconnect clients before server edits</p>
</li>
<li data-start="6213" data-end="6236">
<p data-start="6216" data-end="6236"><code data-start="6216" data-end="6225">tcpdump</code> is truth</p>
</li>
<li data-start="6237" data-end="6264">
<p data-start="6240" data-end="6264"><code data-start="6240" data-end="6252">AllowedIPs</code> = routing</p>
</li>
<li data-start="6265" data-end="6315">
<p data-start="6268" data-end="6315">Phones always need <code data-start="6287" data-end="6313">PersistentKeepalive = 25</code></p>
</li>
<li data-start="6316" data-end="6355">
<p data-start="6319" data-end="6355">Only one port exposed: <strong data-start="6342" data-end="6355">UDP 51820</strong></p>
</li>
</ol>
<hr data-start="6357" data-end="6360">
<h2 data-start="6362" data-end="6375">Versioning</h2>
<ul data-start="6377" data-end="6535">
<li data-start="6377" data-end="6441">
<p data-start="6379" data-end="6441"><strong data-start="6379" data-end="6392">Document:</strong> WireGuard on Proxmox — Canonical Setup Runbook</p>
</li>
<li data-start="6442" data-end="6463">
<p data-start="6444" data-end="6463"><strong data-start="6444" data-end="6456">Version:</strong> v1.0</p>
</li>
<li data-start="6464" data-end="6492">
<p data-start="6466" data-end="6492"><strong data-start="6466" data-end="6477">Status:</strong> Field-tested</p>
</li>
<li data-start="6493" data-end="6535">
<p data-start="6495" data-end="6535"><strong data-start="6495" data-end="6504">Next:</strong> Terraform + Ansible automation</p></li></ul><!--EndFragment-->
</body>
</html>