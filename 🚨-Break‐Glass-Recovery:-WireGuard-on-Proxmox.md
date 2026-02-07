## Use this page only if you are locked out.
## This procedure prioritizes regaining access, not correctness or security.

### Scenario A — Locked out via VPN (most common)
### Symptoms

* Proxmox UI unreachable
* SSH unreachable
* Services appear “down”
* VPN client is connected

###Immediate Action (Client Side)
On the client you are using right now:

Turn OFF WireGuard
* Linux/macOS:
  * sudo wg-quick down wg0
* Windows:
  * Open WireGuard app → Toggle OFF
* Phone:
  * Disable tunnel

🟢 Access should return immediately

# Scenario B — WireGuard VM misconfigured
Access via Proxmox Console

Log into Proxmox host UI

Open VM Console for WireGuard VM

Log in locally

Disable WireGuard completely
sudo wg-quick down wg0 || true
sudo systemctl stop wg-quick@wg0
sudo systemctl disable wg-quick@wg0

# Scenario C — iptables / NAT broke networking
Flush firewall rules (safe reset)
sudo iptables -F
sudo iptables -t nat -F

Disable forwarding (optional safety)
sudo sysctl -w net.ipv4.ip_forward=0

# Scenario D — VM will not boot cleanly
Boot into recovery mode

Reboot VM

Hold SHIFT / ESC for GRUB

Choose Advanced options → recovery mode

Select root shell

Remove WireGuard config
mount -o remount,rw /
rm -f /etc/wireguard/wg0.conf


Reboot.

## Scenario E — Proxmox firewall locked you out
On Proxmox host
pve-firewall stop


Regain access, then fix rules later.

Absolute Last Resort — Offline Disk Edit

Attach Linux ISO to VM

Boot Live Environment

Mount VM disk

Delete:

/etc/wireguard/wg0.conf


Reboot normally

After Recovery (Do This Before Re-enabling VPN)

Confirm LAN access works

Ensure no clients are connected

Bring up wg0 without NAT

Verify handshake

Re-apply NAT rules

Reconnect clients

Rules for the Future (Write These in Sharpie)

Never modify server while a client routes LAN traffic

Always keep console access available

Never auto-start VPN until tested manually

Keep this page bookmarked

Why This Page Exists

Because:

VPNs fail silently

Routing errors look like outages

Automation amplifies mistakes

Humans make mistakes under pressure

A break-glass page turns:

“I think I broke everything”
into
“I know exactly how to get back in.”

Recommendation

Add this page to your GitHub Wiki alongside:

Canonical Setup Runbook

Lessons Learned

Terraform / Ansible notes

Together, those three pages form a complete operational knowledge base.