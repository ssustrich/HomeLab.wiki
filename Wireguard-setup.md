<html>
<body>
<!--StartFragment--><h1 data-start="377" data-end="425">WireGuard on Proxmox — Canonical Setup Runbook</h1>
<h2 data-start="427" data-end="469">0. Design Decisions (important context)</h2>
<p data-start="470" data-end="521"><strong data-start="470" data-end="521">Final architecture you ended up with (correct):</strong></p>
<ul data-start="523" data-end="749">
<li data-start="523" data-end="573">
<p data-start="525" data-end="573">WireGuard runs in a <strong data-start="545" data-end="561">dedicated VM</strong>, not an LXC</p>
</li>
<li data-start="574" data-end="612">
<p data-start="576" data-end="612">Proxmox and SSH are <strong data-start="596" data-end="612">LAN/VPN only</strong></p>
</li>
<li data-start="613" data-end="646">
<p data-start="615" data-end="646">Router exposes <strong data-start="630" data-end="646">one UDP port</strong></p>
</li>
<li data-start="647" data-end="696">
<p data-start="649" data-end="696">Clients (desktop + phone) connect via WireGuard</p>
</li>
<li data-start="697" data-end="749">
<p data-start="699" data-end="749">LAN routed through VPN via NAT on the WireGuard VM</p>
</li>
</ul>
<p data-start="751" data-end="790">This is the <strong data-start="763" data-end="789">right long-term design</strong>.</p>
<hr data-start="792" data-end="795">
<h2 data-start="797" data-end="833">1. VM Creation (Terraform target)</h2>
<p data-start="835" data-end="857"><strong data-start="835" data-end="857">VM characteristics</strong></p>
<ul data-start="858" data-end="995">
<li data-start="858" data-end="892">
<p data-start="860" data-end="892">OS: Linux Mint / Ubuntu / Debian</p>
</li>
<li data-start="893" data-end="906">
<p data-start="895" data-end="906">CPU: 1 vCPU</p>
</li>
<li data-start="907" data-end="927">
<p data-start="909" data-end="927">RAM: 512 MB – 1 GB</p>
</li>
<li data-start="928" data-end="957">
<p data-start="930" data-end="957">NIC: bridged to LAN (vmbr0)</p>
</li>
<li data-start="958" data-end="995">
<p data-start="960" data-end="995">Static DHCP reservation recommended</p>
</li>
</ul>
<p data-start="997" data-end="1004"><strong data-start="997" data-end="1004">Why</strong></p>
<ul data-start="1005" data-end="1111">
<li data-start="1005" data-end="1043">
<p data-start="1007" data-end="1043">WireGuard depends on kernel features</p>
</li>
<li data-start="1044" data-end="1081">
<p data-start="1046" data-end="1081">Avoids LXC permission/module issues</p>
</li>
<li data-start="1082" data-end="1111">
<p data-start="1084" data-end="1111">Clean lifecycle for Ansible</p>
</li>
</ul>
<hr data-start="1113" data-end="1116">
<h2 data-start="1118" data-end="1163">2. WireGuard Installation (Ansible target)</h2>
<pre class="overflow-visible! px-0!" data-start="1165" data-end="1232"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>apt update
apt install -y wireguard iptables-persistent
</span></span></code></div></div></pre>
<p data-start="1234" data-end="1250"><strong data-start="1234" data-end="1250">Kernel check</strong></p>
<pre class="overflow-visible! px-0!" data-start="1251" data-end="1309"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> modprobe wireguard
lsmod | grep wireguard
</span></span></code></div></div></pre>
<hr data-start="1311" data-end="1314">
<h2 data-start="1316" data-end="1343">3. Server Key Generation</h2>
<pre class="overflow-visible! px-0!" data-start="1345" data-end="1448"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">umask</span></span><span> 077
wg genkey | </span><span><span class="hljs-built_in">tee</span></span><span> /etc/wireguard/server.key | wg pubkey &gt; /etc/wireguard/server.pub
</span></span></code></div></div></pre>
<ul data-start="1450" data-end="1529">
<li data-start="1450" data-end="1490">
<p data-start="1452" data-end="1490"><code data-start="1452" data-end="1464">server.key</code> → <strong data-start="1467" data-end="1490">never leaves the VM</strong></p>
</li>
<li data-start="1491" data-end="1529">
<p data-start="1493" data-end="1529"><code data-start="1493" data-end="1505">server.pub</code> → copied to all clients</p>
</li>
</ul>
<hr data-start="1531" data-end="1534">
<h2 data-start="1536" data-end="1578">4. Minimal <code data-start="1550" data-end="1560">wg0.conf</code> (safe first boot)</h2>
<p data-start="1580" data-end="1664"><strong data-start="1580" data-end="1604">Important principle:</strong><br data-start="1604" data-end="1607">
👉 <em data-start="1610" data-end="1664">Bring up the interface before adding NAT or routing.</em></p>
<pre class="overflow-visible! px-0!" data-start="1666" data-end="1763"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[Interface]</span></span><span>
</span><span><span class="hljs-attr">Address</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.1</span></span><span>/</span><span><span class="hljs-number">24</span></span><span>
</span><span><span class="hljs-attr">ListenPort</span></span><span> = </span><span><span class="hljs-number">51820</span></span><span>
</span><span><span class="hljs-attr">PrivateKey</span></span><span> = &lt;server private key&gt;
</span></span></code></div></div></pre>
<p data-start="1765" data-end="1780">Start manually:</p>
<pre class="overflow-visible! px-0!" data-start="1781" data-end="1826"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> wg-quick up wg0
</span><span><span class="hljs-built_in">sudo</span></span><span> wg show
</span></span></code></div></div></pre>
<hr data-start="1828" data-end="1831">
<h2 data-start="1833" data-end="1872">5. Client (Desktop) Test — LAN First</h2>
<p data-start="1874" data-end="1901"><strong data-start="1874" data-end="1901">Client config (desktop)</strong></p>
<pre class="overflow-visible! px-0!" data-start="1903" data-end="2102"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[Interface]</span></span><span>
</span><span><span class="hljs-attr">PrivateKey</span></span><span> = &lt;client private key&gt;
</span><span><span class="hljs-attr">Address</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.2</span></span><span>/</span><span><span class="hljs-number">32</span></span><span>

</span><span><span class="hljs-section">[Peer]</span></span><span>
</span><span><span class="hljs-attr">PublicKey</span></span><span> = &lt;server public key&gt;
</span><span><span class="hljs-attr">Endpoint</span></span><span> = </span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">1.130</span></span><span>:</span><span><span class="hljs-number">51820</span></span><span>
</span><span><span class="hljs-attr">AllowedIPs</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.1</span></span><span>/</span><span><span class="hljs-number">32</span></span><span>
</span><span><span class="hljs-attr">PersistentKeepalive</span></span><span> = </span><span><span class="hljs-number">25</span></span><span>
</span></span></code></div></div></pre>
<p data-start="2104" data-end="2112"><strong data-start="2104" data-end="2112">Goal</strong></p>
<ul data-start="2113" data-end="2168">
<li data-start="2113" data-end="2136">
<p data-start="2115" data-end="2136">Prove handshake works</p>
</li>
<li data-start="2137" data-end="2168">
<p data-start="2139" data-end="2168">Avoid routing LAN traffic yet</p>
</li>
</ul>
<hr data-start="2170" data-end="2173">
<h2 data-start="2175" data-end="2230">6. Add NAT + Forwarding (only after handshake works)</h2>
<p data-start="2232" data-end="2250">Enable forwarding:</p>
<pre class="overflow-visible! px-0!" data-start="2251" data-end="2294"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sysctl -w net.ipv4.ip_forward=1
</span></span></code></div></div></pre>
<p data-start="2296" data-end="2313">Final <code data-start="2302" data-end="2312">wg0.conf</code>:</p>
<pre class="overflow-visible! px-0!" data-start="2315" data-end="2660"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-attr">PostUp</span></span><span>   = iptables -A FORWARD -i wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -A FORWARD -o wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -t nat -A POSTROUTING -o ens18 -j MASQUERADE

</span><span><span class="hljs-attr">PostDown</span></span><span> = iptables -D FORWARD -i wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -D FORWARD -o wg0 -j ACCEPT</span><span><span class="hljs-comment">; \</span></span><span>
           iptables -t nat -D POSTROUTING -o ens18 -j MASQUERADE
</span></span></code></div></div></pre>
<p data-start="2662" data-end="2670">Restart:</p>
<pre class="overflow-visible! px-0!" data-start="2671" data-end="2726"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> wg-quick down wg0
</span><span><span class="hljs-built_in">sudo</span></span><span> wg-quick up wg0
</span></span></code></div></div></pre>
<hr data-start="2728" data-end="2731">
<h2 data-start="2733" data-end="2761">7. Router Port Forwarding</h2>
<p data-start="2763" data-end="2795"><strong data-start="2763" data-end="2795">Only rule that should exist:</strong></p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Field | Value
-- | --
Protocol | UDP
WAN Port | 51820
LAN IP | WireGuard VM
LAN Port | 51820
Remote IP | Any

</div></div>
<p data-start="2938" data-end="2965"><strong data-start="2938" data-end="2965">No other ports exposed.</strong></p>
<hr data-start="2967" data-end="2970">
<h2 data-start="2972" data-end="3004">8. Phone Client Configuration</h2>
<p data-start="3006" data-end="3022"><strong data-start="3006" data-end="3022">Phone tunnel</strong></p>
<pre class="overflow-visible! px-0!" data-start="3024" data-end="3221"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-ini"><span><span><span class="hljs-section">[Interface]</span></span><span>
</span><span><span class="hljs-attr">Address</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.3</span></span><span>/</span><span><span class="hljs-number">32</span></span><span>
</span><span><span class="hljs-attr">DNS</span></span><span> = </span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">1.1</span></span><span>

</span><span><span class="hljs-section">[Peer]</span></span><span>
</span><span><span class="hljs-attr">PublicKey</span></span><span> = &lt;server public key&gt;
</span><span><span class="hljs-attr">Endpoint</span></span><span> = &lt;public-ip&gt;:</span><span><span class="hljs-number">51820</span></span><span>
</span><span><span class="hljs-attr">AllowedIPs</span></span><span> = </span><span><span class="hljs-number">10.8</span></span><span>.</span><span><span class="hljs-number">0.0</span></span><span>/</span><span><span class="hljs-number">24</span></span><span>, </span><span><span class="hljs-number">192.168</span></span><span>.</span><span><span class="hljs-number">1.0</span></span><span>/</span><span><span class="hljs-number">24</span></span><span>
</span><span><span class="hljs-attr">PersistentKeepalive</span></span><span> = </span><span><span class="hljs-number">25</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="3223" data-end="3226">
<h2 data-start="3228" data-end="3260">9. Public Access Verification</h2>
<p data-start="3262" data-end="3272">On server:</p>
<pre class="overflow-visible! px-0!" data-start="3273" data-end="3297"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">sudo</span></span><span> wg show
</span></span></code></div></div></pre>
<p data-start="3299" data-end="3308">Expected:</p>
<ul data-start="3309" data-end="3348">
<li data-start="3309" data-end="3329">
<p data-start="3311" data-end="3329"><code data-start="3311" data-end="3329">latest handshake</code></p>
</li>
<li data-start="3330" data-end="3348">
<p data-start="3332" data-end="3348">RX/TX increasing</p>
</li>
</ul>
<p data-start="3350" data-end="3389"><strong data-start="3350" data-end="3389">tcpdump proof (authoritative test):</strong></p>
<pre class="overflow-visible! px-0!" data-start="3390" data-end="3434"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>tcpdump -n -i any udp port 51820
</span></span></code></div></div></pre>
<hr data-start="3436" data-end="3439">
<h2 data-start="3441" data-end="3470">10. Lockdown (Final State)</h2>
<ul data-start="3472" data-end="3659">
<li data-start="3472" data-end="3519">
<p data-start="3474" data-end="3519">❌ Remove all router forwards except UDP 51820</p>
</li>
<li data-start="3520" data-end="3548">
<p data-start="3522" data-end="3548">❌ No public Proxmox (8006)</p>
</li>
<li data-start="3549" data-end="3571">
<p data-start="3551" data-end="3571">❌ No public SSH (22)</p>
</li>
<li data-start="3572" data-end="3659">
<p data-start="3574" data-end="3598">✅ Proxmox reachable via:</p>
<pre class="overflow-visible! px-0!" data-start="3601" data-end="3639"><div class="contain-inline-size rounded-2xl corner-superellipse/1.1 relative bg-token-sidebar-surface-primary"><div class="sticky top-[calc(var(--sticky-padding-top)+9*var(--spacing))]"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>https:</span><span><span class="hljs-comment">//192.168.1.150:8006</span></span><span>
</span></span></code></div></div></pre>
<p data-start="3642" data-end="3659"><strong data-start="3642" data-end="3659">only over VPN</strong></p>
</li>
</ul>
<hr data-start="3661" data-end="3664">
<h1 data-start="3666" data-end="3703">Mistakes Made (and Why They Matter)</h1>
<p data-start="3705" data-end="3740">This is the <strong data-start="3717" data-end="3739">most valuable part</strong>.</p>
<hr data-start="3742" data-end="3745">
<h2 data-start="3747" data-end="3779">❌ Mistake 1: WireGuard in LXC</h2>
<p data-start="3780" data-end="3791"><strong data-start="3780" data-end="3791">Symptom</strong></p>
<ul data-start="3792" data-end="3844">
<li data-start="3792" data-end="3809">
<p data-start="3794" data-end="3809"><code data-start="3794" data-end="3803">wg show</code> empty</p>
</li>
<li data-start="3810" data-end="3824">
<p data-start="3812" data-end="3824">No interface</p>
</li>
<li data-start="3825" data-end="3844">
<p data-start="3827" data-end="3844">Permission errors</p>
</li>
</ul>
<p data-start="3846" data-end="3853"><strong data-start="3846" data-end="3853">Why</strong></p>
<ul data-start="3854" data-end="3921">
<li data-start="3854" data-end="3885">
<p data-start="3856" data-end="3885">WireGuard is kernel-dependent</p>
</li>
<li data-start="3886" data-end="3921">
<p data-start="3888" data-end="3921">LXC adds complexity and fragility</p>
</li>
</ul>
<p data-start="3923" data-end="3931"><strong data-start="3923" data-end="3931">Rule</strong></p>
<blockquote data-start="3932" data-end="3972">
<p data-start="3934" data-end="3972"><strong data-start="3934" data-end="3972">Run WireGuard in a VM, not an LXC.</strong></p>
</blockquote>
<hr data-start="3974" data-end="3977">
<h2 data-start="3979" data-end="4015">❌ Mistake 2: Adding NAT Too Early</h2>
<p data-start="4016" data-end="4027"><strong data-start="4016" data-end="4027">Symptom</strong></p>
<ul data-start="4028" data-end="4080">
<li data-start="4028" data-end="4050">
<p data-start="4030" data-end="4050">VM locked itself out</p>
</li>
<li data-start="4051" data-end="4080">
<p data-start="4053" data-end="4080">SSH and console unreachable</p>
</li>
</ul>
<p data-start="4082" data-end="4089"><strong data-start="4082" data-end="4089">Why</strong></p>
<ul data-start="4090" data-end="4173">
<li data-start="4090" data-end="4141">
<p data-start="4092" data-end="4141">iptables rules applied before verifying interface</p>
</li>
<li data-start="4142" data-end="4173">
<p data-start="4144" data-end="4173">Wrong NIC names break routing</p>
</li>
</ul>
<p data-start="4175" data-end="4183"><strong data-start="4175" data-end="4183">Rule</strong></p>
<blockquote data-start="4184" data-end="4225">
<p data-start="4186" data-end="4225"><strong data-start="4186" data-end="4225">Bring up wg0 → test → then add NAT.</strong></p>
</blockquote>
<hr data-start="4227" data-end="4230">
<h2 data-start="4232" data-end="4289">❌ Mistake 3: Forgetting the Client Was Still Connected</h2>
<p data-start="4290" data-end="4301"><strong data-start="4290" data-end="4301">Symptom</strong></p>
<ul data-start="4302" data-end="4348">
<li data-start="4302" data-end="4324">
<p data-start="4304" data-end="4324">“Proxmox is offline”</p>
</li>
<li data-start="4325" data-end="4348">
<p data-start="4327" data-end="4348">Router UI unreachable</p>
</li>
</ul>
<p data-start="4350" data-end="4357"><strong data-start="4350" data-end="4357">Why</strong></p>
<ul data-start="4358" data-end="4409">
<li data-start="4358" data-end="4409">
<p data-start="4360" data-end="4409">Client routed LAN traffic through a broken tunnel</p>
</li>
</ul>
<p data-start="4411" data-end="4419"><strong data-start="4411" data-end="4419">Rule</strong></p>
<blockquote data-start="4420" data-end="4474">
<p data-start="4422" data-end="4474"><strong data-start="4422" data-end="4474">Always disconnect clients before server changes.</strong></p>
</blockquote>
<hr data-start="4476" data-end="4479">
<h2 data-start="4481" data-end="4528">❌ Mistake 4: Trusting Online Port Test Sites</h2>
<p data-start="4529" data-end="4540"><strong data-start="4529" data-end="4540">Symptom</strong></p>
<ul data-start="4541" data-end="4601">
<li data-start="4541" data-end="4564">
<p data-start="4543" data-end="4564">“Port closed” reports</p>
</li>
<li data-start="4565" data-end="4601">
<p data-start="4567" data-end="4601">False confidence router was broken</p>
</li>
</ul>
<p data-start="4603" data-end="4610"><strong data-start="4603" data-end="4610">Why</strong></p>
<ul data-start="4611" data-end="4661">
<li data-start="4611" data-end="4629">
<p data-start="4613" data-end="4629">WireGuard is UDP</p>
</li>
<li data-start="4630" data-end="4661">
<p data-start="4632" data-end="4661">No response to invalid probes</p>
</li>
</ul>
<p data-start="4663" data-end="4671"><strong data-start="4663" data-end="4671">Rule</strong></p>
<blockquote data-start="4672" data-end="4715">
<p data-start="4674" data-end="4715"><strong data-start="4674" data-end="4715"><code data-start="4676" data-end="4685">tcpdump</code> &gt; all online port checkers.</strong></p>
</blockquote>
<hr data-start="4717" data-end="4720">
<h2 data-start="4722" data-end="4757">❌ Mistake 5: Wrong Port on Phone</h2>
<p data-start="4758" data-end="4769"><strong data-start="4758" data-end="4769">Symptom</strong></p>
<ul data-start="4770" data-end="4799">
<li data-start="4770" data-end="4784">
<p data-start="4772" data-end="4784">Packets seen</p>
</li>
<li data-start="4785" data-end="4799">
<p data-start="4787" data-end="4799">No handshake</p>
</li>
</ul>
<p data-start="4801" data-end="4808"><strong data-start="4801" data-end="4808">Why</strong></p>
<ul data-start="4809" data-end="4856">
<li data-start="4809" data-end="4856">
<p data-start="4811" data-end="4856">Endpoint port mismatch silently drops packets</p>
</li>
</ul>
<p data-start="4858" data-end="4866"><strong data-start="4858" data-end="4866">Rule</strong></p>
<blockquote data-start="4867" data-end="4924">
<p data-start="4869" data-end="4924"><strong data-start="4869" data-end="4924">Endpoint port must match server ListenPort exactly.</strong></p>
</blockquote>
<hr data-start="4926" data-end="4929">
<h2 data-start="4931" data-end="4976">❌ Mistake 6: Wrong Subnet (<code data-start="4961" data-end="4966">190</code> vs <code data-start="4970" data-end="4975">192</code>)</h2>
<p data-start="4977" data-end="4988"><strong data-start="4977" data-end="4988">Symptom</strong></p>
<ul data-start="4989" data-end="5022">
<li data-start="4989" data-end="5004">
<p data-start="4991" data-end="5004">VPN connected</p>
</li>
<li data-start="5005" data-end="5022">
<p data-start="5007" data-end="5022">LAN unreachable</p>
</li>
</ul>
<p data-start="5024" data-end="5031"><strong data-start="5024" data-end="5031">Why</strong></p>
<ul data-start="5032" data-end="5092">
<li data-start="5032" data-end="5063">
<p data-start="5034" data-end="5063"><code data-start="5034" data-end="5046">AllowedIPs</code> controls routing</p>
</li>
<li data-start="5064" data-end="5092">
<p data-start="5066" data-end="5092">One digit broke everything</p>
</li>
</ul>
<p data-start="5094" data-end="5102"><strong data-start="5094" data-end="5102">Rule</strong></p>
<blockquote data-start="5103" data-end="5158">
<p data-start="5105" data-end="5158"><strong data-start="5105" data-end="5158">Double-check subnets; clients trust them blindly.</strong></p>
</blockquote>
<hr data-start="5160" data-end="5163">
<h2 data-start="5165" data-end="5213">❌ Mistake 7: Expecting <code data-start="5191" data-end="5200">wg show</code> without sudo</h2>
<p data-start="5214" data-end="5225"><strong data-start="5214" data-end="5225">Symptom</strong></p>
<ul data-start="5226" data-end="5253">
<li data-start="5226" data-end="5253">
<p data-start="5228" data-end="5253">“Operation not permitted”</p>
</li>
</ul>
<p data-start="5255" data-end="5262"><strong data-start="5255" data-end="5262">Why</strong></p>
<ul data-start="5263" data-end="5289">
<li data-start="5263" data-end="5289">
<p data-start="5265" data-end="5289">Requires <code data-start="5274" data-end="5289">CAP_NET_ADMIN</code></p>
</li>
</ul>
<p data-start="5291" data-end="5299"><strong data-start="5291" data-end="5299">Rule</strong></p>
<blockquote data-start="5300" data-end="5337">
<p data-start="5302" data-end="5337"><strong data-start="5302" data-end="5337">Always <code data-start="5311" data-end="5325">sudo wg show</code> on Linux.</strong></p>
</blockquote>
<hr data-start="5339" data-end="5342">
<h1 data-start="5344" data-end="5383">Terraform / Ansible Translation Hints</h1>
<h2 data-start="5385" data-end="5397">Terraform</h2>
<ul data-start="5398" data-end="5471">
<li data-start="5398" data-end="5419">
<p data-start="5400" data-end="5419">Proxmox VM resource</p>
</li>
<li data-start="5420" data-end="5443">
<p data-start="5422" data-end="5443">Static IP reservation</p>
</li>
<li data-start="5444" data-end="5471">
<p data-start="5446" data-end="5471">Cloud-init user + SSH key</p>
</li>
</ul>
<h2 data-start="5473" data-end="5483">Ansible</h2>
<ul data-start="5484" data-end="5616">
<li data-start="5484" data-end="5503">
<p data-start="5486" data-end="5503">Install wireguard</p>
</li>
<li data-start="5504" data-end="5532">
<p data-start="5506" data-end="5532">Generate keys (idempotent)</p>
</li>
<li data-start="5533" data-end="5554">
<p data-start="5535" data-end="5554">Template <code data-start="5544" data-end="5554">wg0.conf</code></p>
</li>
<li data-start="5555" data-end="5574">
<p data-start="5557" data-end="5574">Enable forwarding</p>
</li>
<li data-start="5575" data-end="5597">
<p data-start="5577" data-end="5597">Apply iptables rules</p>
</li>
<li data-start="5598" data-end="5616">
<p data-start="5600" data-end="5616">Restart wg-quick</p>
</li>
</ul>
<hr data-start="5618" data-end="5621">
<h1 data-start="5623" data-end="5662">Final Operational Rules (Print These)</h1>
<ol data-start="5664" data-end="5910">
<li data-start="5664" data-end="5699">
<p data-start="5667" data-end="5699"><strong data-start="5667" data-end="5699">One VM per security boundary</strong></p>
</li>
<li data-start="5700" data-end="5727">
<p data-start="5703" data-end="5727"><strong data-start="5703" data-end="5727">wg0 first, NAT later</strong></p>
</li>
<li data-start="5728" data-end="5773">
<p data-start="5731" data-end="5773"><strong data-start="5731" data-end="5773">Disconnect clients before server edits</strong></p>
</li>
<li data-start="5774" data-end="5799">
<p data-start="5777" data-end="5799"><strong data-start="5777" data-end="5799"><code data-start="5779" data-end="5788">tcpdump</code> is truth</strong></p>
</li>
<li data-start="5800" data-end="5829">
<p data-start="5803" data-end="5829"><strong data-start="5803" data-end="5829"><code data-start="5805" data-end="5817">AllowedIPs</code> = routing</strong></p>
</li>
<li data-start="5830" data-end="5870">
<p data-start="5833" data-end="5870"><strong data-start="5833" data-end="5870">Phones always need keepalive = 25</strong></p>
</li>
<li data-start="5871" data-end="5910">
<p data-start="5874" data-end="5910"><strong data-start="5874" data-end="5910">Only one port exposed: UDP 51820</strong></p>
</li>
</ol>
<hr data-start="5912" data-end="5915">
<p data-start="5917" data-end="5941">If you want, next I can:</p>
<ul data-start="5942" data-end="6138">
<li data-start="5942" data-end="5994">
<p data-start="5944" data-end="5994">Turn this into <strong data-start="5959" data-end="5994">Terraform + Ansible pseudo-code</strong></p>
</li>
<li data-start="5995" data-end="6031">
<p data-start="5997" data-end="6031">Write an <strong data-start="6006" data-end="6031">Ansible role skeleton</strong></p>
</li>
<li data-start="6032" data-end="6088">
<p data-start="6034" data-end="6088">Produce a <strong data-start="6044" data-end="6064">Markdown runbook</strong> you can version-control</p>
</li>
<li data-start="6089" data-end="6138">
<p data-start="6091" data-end="6138">Help you refactor this into a firewall VM later</p>
</li>
</ul>
<p data-start="6140" data-end="6177" data-is-last-node="" data-is-only-node="">Just tell me which artifact you want.</p><!--EndFragment-->
</body>
</html>