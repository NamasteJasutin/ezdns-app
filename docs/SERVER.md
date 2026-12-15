# ezDNS Server — Headless Linux

> **Public preview (`v0.5.0`).** In `v0.5.0`, **ezDNS Server** ships as the headless **`ezdns-daemon`** package managed via **`ezdnsctl`** and **`systemd`**. The HTTPS Setup Web App, LAN discovery (`_ezdns._tcp`), and remote control from the Desktop/Android apps are **Coming soon**.

---

## Who ezDNS Server is for

- **Home servers & always-on mini PCs (headless Linux):** Manage DNS protection, curated blocklists, and encrypted provider racing cleanly over SSH with zero desktop window, tray, or Electron/WebKit dependencies.

---

## What is in v0.5.0 vs. Coming soon

| Capability | **v0.5.0 (Current)** | **Coming soon** |
|---|---|---|
| **Package** | `ezdns-daemon-0.5.0-1.fc43.x86_64.rpm` / tarball | `ezdns-server` edition packaging |
| **Control interface** | Signed local `ezdnsctl` CLI + `systemd` | `ezdnsctl` + **HTTPS Setup Web App** + **Paired Client App Remote Control** |
| **DNS listener** | Loopback only (`127.0.0.1:5335`, `[::1]:5335`) via `systemd-resolved` | Loopback by default + **opt-in LAN DNS** (subnet allowlist only — never public IPs) |
| **Remote management** | SSH + `ezdnsctl` on the server | LAN discovery (**`_ezdns._tcp`**) + pinned HTTPS certificate + **pairing PIN** issuing revocable device keys (`Server` lens in apps) |
| **Persistence across updates** | Settings, blocklists, network rules & Caretaker PIN (`/var/lib/ezdns`) | Adds crash-safe 90-day counts + optional audit log (`90 d / 100k rows`) & persistent cert/pairing registry |

---

## Requirements & Installation (`v0.5.0`)

- **OS:** Linux `x86_64` with `systemd >= 256`, `systemd-resolved >= 256`, and `NetworkManager` (tested against Fedora 43)
- **Privileges:** `sudo`/root for installing packages and managing systemd; normal operator added to `ezdns-control` for daily `ezdnsctl` administration

### Install from RPM (`dnf`)

1. Download `ezdns-daemon-0.5.0-1.fc43.x86_64.rpm` and `SHA256SUMS` from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases).
2. Verify the digest and install:

   ```sh
   sha256sum -c SHA256SUMS --ignore-missing
   sudo dnf install ./ezdns-daemon-0.5.0-1.fc43.x86_64.rpm
   sudo usermod -aG ezdns-control "$USER"
   sudo systemctl enable --now ezdnsd.service
   ```

3. **Log out and log back in** (or reconnect SSH) so `ezdns-control` group membership takes effect. New installations start **off** cleanly until you enable protection:

   ```sh
   ezdnsctl status
   ezdnsctl on
   ezdnsctl coverage
   ```

---

## `ezdnsctl` Reference (`v0.5.0`)

Add `--json` before any command for machine-readable output (for example: `ezdnsctl --json status`).

<details open>
<summary><strong>Status, power, pause &amp; verification</strong></summary>

```sh
ezdnsctl status            # protection state, active providers, coverage, traffic counters
ezdnsctl on                # enable DNS protection via systemd-resolved global ~. drop-in
ezdnsctl off               # disable protection and remove the resolved drop-in cleanly
ezdnsctl pause 15          # pause 15 minutes (accepts: 15 | 60 | until)
ezdnsctl resume            # end pause early
ezdnsctl coverage          # run system DNS self-test + inspect bypass/Tailscale routes
ezdnsctl selftest          # signed proof lookup via OS resolver
```

</details>

<details>
<summary><strong>Safe Browsing &amp; Caretaker PIN lock</strong></summary>

Safe Browsing applies to every device using this server. Setting a caretaker PIN protects disabling Safe Browsing, pausing, turning protection off, and adding `allow` rules — prompted cleanly in your terminal with hidden echo (`ezdnsctl` never accepts a PIN on the command line so passwords stay out of shell history).

```sh
ezdnsctl safe status       # current Safe Browsing profile and PIN status
ezdnsctl safe level kids   # switch between kids (Strict YouTube) and teens (Moderate)
ezdnsctl safe on           # activate family filtering + Safe Search
ezdnsctl safe off          # deactivate (prompts for PIN if locked)
ezdnsctl safe pin set      # interactive hidden prompt for 4-12 digit PIN
ezdnsctl safe pin remove   # remove caretaker PIN (prompts for current PIN)
```

</details>

<details>
<summary><strong>Activity, allow/deny rules &amp; maintenance</strong></summary>

```sh
ezdnsctl history hour      # window summary: hour | day | week
ezdnsctl log 20            # newest queries in RAM (v0.5.0; count max 500)
ezdnsctl domain deny HOST  # block HOST (+ subdomains)
ezdnsctl domain allow HOST # exempt HOST locally
ezdnsctl lancache on       # opt in to plaintext Steam LAN cache discovery name (on | off)
ezdnsctl cities off        # hide resolver city names on map/status (on | off)
ezdnsctl probe             # trigger fresh upstream provider health probes
ezdnsctl flush             # clear in-memory DNS cache
ezdnsctl refresh           # download updated blocklists
ezdnsctl config            # print signed v1 config JSON
```

</details>

---

## Security & Updates

- **LAN/Loopback only — never an open public resolver:** `ezdns-daemon` binds only `127.0.0.1:5335` and `[::1]:5335` for DNS and `127.0.0.1:5380` for signed local control (`/run/ezdns/api-token` mode `0640`, group `ezdns-control`). Even when opt-in LAN DNS arrives, listening stays restricted strictly to administrator-allowed LAN subnets — never public addresses.
- **Minimal runtime privilege:** `ezdnsd.service` runs under the unprivileged `ezdns` account with `NoNewPrivileges=yes`, `ProtectSystem=strict`, `ProtectHome=yes`, and empty `CapabilityBoundingSet=`. Only the tiny socket-activated root guard writes or removes `/run/systemd/resolved.conf.d/99-ezdns.conf`, ensuring DNS always restores on stop or crash.
- **Dual-provider Tailscale coexistence:** Tailscale keeps its per-link routes (`tailscale0` for `*.ts.net` and `100.64/10` reverse DNS) while `ezdns` handles general lookups (`~.`). Neither edits the other.
- **Updates preserve `/var/lib/ezdns`:** Package upgrades (`dnf upgrade`), restarts (`systemctl try-restart`), and removals preserve `/var/lib/ezdns` (`config.json`, custom rules, caretaker PIN hash, downloaded filters). *(In `v0.5.0`, query history and counters stay in memory; durable 90-day stats + identity persistence arrive in a coming release.)*

---

## Setup Web App & Remote Pairing *(Coming soon)*

When this ships, setting up and controlling a headless **ezDNS Server** from your browser, phone, or laptop works with zero cloud servers:

1. **HTTPS Setup Web App (first start):** `ezdns-server` generates a unique self-signed TLS certificate on the machine and serves the Setup page over HTTPS strictly on your allowed LAN interface (never public IPs). Confirm the fingerprint printed by **`ezdnsctl server info`**.
2. **One-time claim lock:** Nobody else on your LAN can hijack setup first — the web page stays locked until you enter the one-time **setup code** printed by **`ezdnsctl server setup-code`** (expires if unused).
3. **Create Admin Password & Pairing PIN:** Set an `Argon2id` admin password and a one-time **pairing PIN or key**, pick your profile (`Full` / `Speed` / `DNS only`) and optional LAN subnet allowlist, then optionally turn the web UI off anytime (`ezdnsctl server web off`).
4. **LAN Discovery (`_ezdns._tcp`) & App Remote Control:**
   - Open **ezDNS** on your Mac, Linux Desktop, or Android phone (on the same LAN or over your own VPN).
   - Select your server under **Servers on this network** (or enter its address), confirm the TLS certificate fingerprint, and enter your **pairing PIN** once (the client never stores the PIN).
   - The server issues a **revocable device key** (`ezdnsctl server devices` / web app) and unlocks a dedicated **Server** lens inside your app to toggle protection, pause, inspect Activity/Coverage, and manage Safe Browsing remotely.

---

## Rescue & Removal (`v0.5.0`)

- **Emergency DNS restore (always leaves your system DNS working):**
  ```sh
  sudo systemctl stop ezdnsd.service
  sudo /usr/libexec/ezdnsd --restore-dns
  resolvectl status
  ```
- **Uninstall RPM (keeps `/var/lib/ezdns` settings & `ezdns-control` group):**
  ```sh
  sudo systemctl disable --now ezdnsd.service
  sudo dnf remove ezdns-daemon
  ```

---

[← Back to ezDNS Overview](../README.md) · [GitHub Releases](https://github.com/NamasteJasutin/ezdns-app/releases)
