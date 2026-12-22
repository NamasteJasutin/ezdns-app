# ezDNS — Easy Internet Booster

> **Just getting started?** Follow the short steps in [setting up Server](../howto/linux.md#set-up-server) first.
> This page is for when you want the details.

## Use ezDNS from iPhone, iPad and any device on your tailnet

Run ezDNS Server on one or preferably two Linux machines you control. Connect
your devices with Tailscale or WireGuard. The tunnel carries DNS to the server,
where the same encrypted upstreams, cache, blocklists, Safe Browsing and default
profile apply to all its clients. The server keeps its own system resolver.

For the separate Windows service, follow [the Windows guide](../howto/windows.md).
The peer configuration and rollback guidance here apply to both editions.

There is no native ezDNS app for iPhone or iPad. An on-device DNS provider
would require Apple's [Network Extension capability](https://developer.apple.com/help/account/reference/supported-capabilities-ios/).
A free personal development team cannot provision it, and the project has
chosen to forgo paid Apple Developer Program membership. The server route
uses the VPN app you already have.

### Start a server

Use the **daemon-only** Fedora RPM or the matching Server DEB for Ubuntu
24.04 or Debian 12 or 13 (systemd 252 or newer, glibc 2.36 or newer). Verify the
download against the release's `SHA256SUMS`. Installation leaves both modes
off on a new machine. The server runs without NetworkManager or
systemd-resolved. A resolver already bound to loopback port 53 can stay there.

Starting the Server asks systemd to start `tailscaled.service` if installed,
even on a WireGuard host. This [optional dependency](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html#Wants=)
allows Server to run with WireGuard alone. ezDNS leaves both VPN configurations
unchanged.

1. Check `systemctl is-active ezdnsd.service` and `systemctl is-enabled ezdnsd.service`.
   **Stop here if the desktop service is running or enabled.** The two units
   conflict. Starting one can stop the other and release a system DNS lease.
2. On each host, run `tailscale ip -4` and optionally `tailscale ip -6`. Check
   that the addresses belong to the intended interface with `ip -br address`.
   For WireGuard, use the local tunnel address instead.
3. Start the server unit. Check that the signed local CLI reaches server mode
   before using the general `on` command. Replace the example address with
   this machine's address. Repeat on the second machine with its own address.

```sh
sudo systemctl enable --now ezdns-server.service
sudo ezdnsctl server listen list &&
  sudo ezdnsctl server listen add 100.72.33.1:53 &&
  sudo ezdnsctl on
sudo ezdnsctl status
sudo ezdnsctl server allow list
sudo ezdnsctl server clients
```

If the worker is still starting, wait for `server listen list` to succeed
and repeat the configuration commands. Adding the same entry twice is safe.
Use `sudo ezdnsctl off` to close the DNS listeners while keeping local
control available. `sudo ezdnsctl on` resumes serving.

For IPv6, add the host's actual address, for example
`sudo ezdnsctl server listen add '[fd7a:115c:a1e0:33::1]:53'`. To retire an
address, run `sudo ezdnsctl server listen remove 100.72.33.1:53`.
Missing addresses are retried every two seconds. If an address disappears
the listener closes. Add a replacement address explicitly if the IP changes.

### Check for updates

`sudo ezdnsctl status` includes the latest update check. Checks run about
twice a day. GitHub sees the device's IP address and the ezDNS version in
the user agent. Run `sudo ezdnsctl update check` to check now or
`sudo ezdnsctl update off` to stop checks. Use `sudo ezdnsctl update on`
to restore them. Downloads and installation remain manual.

### Choose the clients

Allow UDP **and** TCP port 53 from the intended peers to both servers in
your tailnet grants or ACLs and host firewalls. Keep the port private to
the tunnel. Leave the local control API at `127.0.0.1:5380`.

By default each listener accepts its own overlay prefix. Tailscale uses
`100.64.0.0/10` and `fd7a:115c:a1e0::/48` even with host routes. Other
private addresses use the assigned interface subnet, or only the local
address if there is no safe subnet. Set an explicit peer subnet for a
WireGuard interface with a /32 or /128.

An explicit allowlist replaces **all** defaults on this server. To restrict
a new server to one client, add its address **before** turning the server on.
Include both families if needed.

```sh
sudo ezdnsctl server allow add 100.72.33.2/32
sudo ezdnsctl server allow add fd7a:115c:a1e0:33::2/128
sudo ezdnsctl server allow list
```

`sudo ezdnsctl server allow remove 100.72.33.2/32` removes one entry.
Removing the last entry denies everyone. Only use
`sudo ezdnsctl server allow default` if you want to restore the wider defaults.
The listing shows the explicit policy and each bound socket's effective
`allow`. With defaults, the top-level output shows `defaultAllow: true`.

### Test from another connected device

From a permitted peer with `dig`, check both transports on **each** address.
Requests must arrive on the tunnel interface. A lookup on the server itself
can take a local route and miss the listener.

```sh
for server in 100.72.33.1 100.72.33.4; do
  dig @"$server" example.org A +notcp +ignore +tries=1 +time=5
  dig @"$server" example.org A +tcp +tries=1 +time=5
done
```

Look for `NOERROR` and an answer on each transport. Check `sudo ezdnsctl status`
and `sudo ezdnsctl server clients` on both hosts. A waiting or degraded server
needs attention before advertising it to the whole tailnet.

### Set up Tailscale DNS

Run `ezdnsctl doctor` on each server. For an active Tailscale listener the CLI
reads the local Tailscale DNS preference with a two-second timeout. The
read-only check reports whether the host accepts or ignores tailnet DNS.
A missing client, denied access, timeout or ambiguous result means unknown.
The CLI never prints the preferences. `ezdnsctl status` warns about acceptance
or an unknown result. `ezdnsctl doctor --json` returns `tailnetDns` and
`message`. Existing `--json status` output stays unchanged.

Stop if the result is `accepting` or `unknown`. Fix that
before you point other devices at this server. An `ignored` result clears this check alone. Desktop and
WireGuard-only installations return `notApplicable` without calling Tailscale.

**Check both servers first.** The following admin changes affect devices
that accept tailnet DNS, including servers. Before editing any nameserver,
run `tailscale dns status` on each server and confirm it already ignores
tailnet DNS (`--accept-dns=false`). If either server accepts it or its
status is unclear, stop before changing the console. This matters especially
on mail servers. ezDNS never changes Tailscale preferences.
See [Tailscale client preferences](https://tailscale.com/docs/features/client/manage-preferences)
and the [CLI reference](https://tailscale.com/docs/reference/tailscale-cli).

1. As a tailnet administrator open [DNS in the Tailscale admin console](https://console.tailscale.com/admin/dns).
   Record the existing global nameservers, exit-node options and override
   setting for rollback. Leave MagicDNS and any restricted split DNS entries intact.
2. Under **Nameservers** choose **Add nameserver** → **Custom**. Enter the
   first server's Tailscale IP alone, without a port. Leave domain restriction
   off so it is global. Select **Save**.
3. Repeat with the second server's Tailscale IP. Check that **Global
   nameservers** contains only your ezDNS servers. Another global resolver
   could answer first and bypass filtering. Use the same policy on both
   servers because resolver order can vary.
4. Under **Global nameservers**, turn on **Override DNS servers**.
5. On the iPhone, iPad or other client, connect the Tailscale app to this
   tailnet and leave **Use Tailscale DNS settings** enabled. Open a site
   with a fresh hostname and check the source counts on both servers.
   Private MagicDNS names should still resolve through Tailscale.

An exit node is optional. By default a device using one sends DNS to the
exit node's own resolver. To include ezDNS for those devices, open **DNS** →
**Nameservers**, select **…** beside each ezDNS entry, open **Edit nameserver**,
enable **Use with exit node** and **Save**.
See [Tailscale's nameserver instructions](https://tailscale.com/docs/solutions/block-ads-all-devices-anywhere-using-raspberry-pi)
and [DNS and exit nodes](https://tailscale.com/docs/reference/dns-in-tailscale).

### Set up WireGuard DNS

For a server with `10.77.0.1` on `wg0`, add `10.77.0.1:53` as its listener and
allow the clients' tunnel subnet, for example `10.77.0.0/24`. In each
**client's** existing WireGuard profile put the following line under
`[Interface]`. Keep the rest of the profile in place.

```ini
[Interface]
DNS = 10.77.0.1
```

The server peer's `AllowedIPs` on the client must include `10.77.0.1/32` or
a covering route. Reconnect and verify from the client. The WireGuard app
or [wg-quick](https://man7.org/linux/man-pages/man8/wg-quick.8.html) applies
the DNS setting.

### Settings, limits and privacy

Use `ezdnsctl` to change settings. The private file
`/var/lib/ezdns/config.json` selects a complete revision. Editing it or
copying individual files between installations can prevent startup. Keep
the state directory intact across upgrades. The desktop and Server share
filtering settings and profiles. Each has its own activation setting, pause
timer, saved counts, query log and retention choices.

- `server allow default` uses each listener’s default prefix. An empty
  explicit list denies all sources.
  Only numeric addresses from `100.64.0.0/10`, `fd00::/8` or RFC 1918 are
  accepted. Configure up to eight listeners on port 53 and up to 256 canonical
  network CIDRs for sources.
- A source outside the allowlist gets no DNS reply and causes no upstream
  lookup. Each source shares a 50-query/second budget with a burst of 100
  across UDP and TCP. ANY queries get REFUSED. UDP replies fit the client's
  buffer up to 1,232 bytes (512 without EDNS). Truncated replies signal a TCP retry.
- `Serving 2 devices on tailscale0` counts recent permitted source IPs.
  A dual-stack client may count twice. Up to 4,096 counters are kept in
  memory until 15 minutes of inactivity or a restart.

### Saved activity

`ezdnsctl status` shows retention, saved times, pending work and any known
gap. Counts default to 90 days. Route details expire within seven days.
Choose `off`, `7`, `30` or `90` for counts and `off`, `1h` or `24h` for names.
Only trusted operators should have access to `ezdns-control`.

**Query names start off. Enabling them logs every device using the server.**
Use `ezdnsctl server activity 90 1h --all-devices` to keep 90 days of counts
and the last hour of query names. Logging continues until you stop recording
or turn names off. Each name expires after an hour, or sooner if the log
reaches 10,000 encrypted records or 8 MiB.
`ezdnsctl log` shows up to 500 recent entries. `server clients` shows counts
without names. A legacy `queryLog` choice keeps its in-memory behavior
until you explicitly choose retention.

- `ezdnsctl activity stop` stops recording. Existing records keep expiring.
- `ezdnsctl server activity 30 off` records 30 days of counts and retires
  saved query names.
- `ezdnsctl activity clear` clears the current mode’s activity and records
  the clear. Enter the caretaker PIN if one is set. This leaves recording
  settings, the Server claim and the authentication audit intact.

### Roll back

Restore the previous Tailscale DNS settings or the WireGuard client DNS line
first. Verify client lookups. Then run
`sudo systemctl disable --now ezdns-server.service` on each server.
Leave the host resolver and its configuration alone.
