<a id="top"></a>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img src="assets/hero-light.svg" alt="ezDNS — Easy Internet Booster" width="100%" />
  </picture>
</p>

<h1 align="center">ezDNS — Easy Internet Booster</h1>

<p align="center">
  <strong>On-device encrypted DNS with hedged provider racing, smart blocking, and clean VPN coexistence.</strong>
</p>

<p align="center">
  <img src="assets/badge-version.svg" alt="release: v0.5.0" />
  <img src="assets/badge-status.svg" alt="builds: unsigned, public preview" />
  <img src="assets/badge-editions.svg" alt="editions: Client, Android, Server (CLI)" />
  <img src="assets/badge-coming.svg" alt="Next: Server Web App and Remote Control" />
</p>

> **Public preview (`v0.5.0`, unsigned builds).** Download installers and packages from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases) (`SHA256SUMS` included). See [What's in v0.5.0 vs. Coming soon](#whats-new-and-coming) and [Honest Testing Status](#testing-and-privacy) before installing.

---

<a id="remote-server-spotlight"></a>

## Remote-control your ezDNS Server from the app *(Coming soon)*

Run **ezDNS** on your desktop or phone as your device's own DNS booster — and pair it with your headless **ezDNS Server** at home or on your mini PC to manage protection, blocking, and Safe Browsing right from the **Server** lens in the app, over a verified HTTPS connection with zero cloud account or relay.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/remote-server-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/remote-server-light.svg" />
    <img src="assets/remote-server-light.svg" alt="Diagram showing ezDNS Desktop or Android app pairing with ezDNS Server over LAN discovery and pinned HTTPS, coming soon" width="100%" />
  </picture>
</p>

---

## Choose your path

<table>
  <tr>
    <td width="50%" valign="top">
      <h3><a href="#client">Client — Desktop &amp; Android →</a></h3>
      <p>
        Encrypted local DNS booster for your laptop, desktop, handheld, or phone.
        Available in <strong>v0.5.0</strong> for <strong>macOS</strong>, <strong>Linux (Fedora / GNOME / KDE)</strong>, <strong>Bazzite</strong>, and <strong>Android</strong>. <em>Windows coming soon.</em>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="#server">Server — Headless Linux →</a></h3>
      <p>
        CLI-only Linux DNS service (<code>ezdns-daemon</code> + <code>ezdnsctl</code>) for home servers and mini PCs.
        <strong>v0.5.0</strong> ships CLI control; <em>HTTPS setup web app, discovery &amp; app pairing coming soon.</em>
      </p>
    </td>
  </tr>
</table>

---

<a id="how-it-works"></a>

## How ezDNS works

**ezDNS is a DNS provider, not a tunnel provider.**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/how-it-works-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/how-it-works-light.svg" />
    <img src="assets/how-it-works-light.svg" alt="How ezDNS routes device DNS through local cache, blocking, and hedged DoH/DoT providers alongside your VPN" width="100%" />
  </picture>
</p>

1. **Everything stays on your device:** Your OS sends DNS lookups to `ezDNS` locally (no account, no project cloud server).
2. **Block, protect, and race:** Ads, trackers, and malware lists filter locally; Safe Browsing enforces family profiles (`Kids` / `Teens` + Safe Search) behind an optional `4–12` digit caretaker PIN; uncached queries race across encrypted DNS providers (`DoH` / `DoT` / `DoQ` / `DNSCrypt`).
3. **Never stands in your VPN's way:** Your VPN (`Tailscale`, `Proton VPN`, `Mullvad`, `WireGuard`) still carries traffic and resolves private names. See [Works alongside your VPN](#vpn).

---

<a id="whats-new-and-coming"></a>

## What is in v0.5.0 vs. Coming soon

| Area | Available now in **v0.5.0** | **Coming soon** |
|---|---|---|
| **Client UI** | macOS menu bar + window · Linux Tauri window, GNOME 49 extension & SNI tray · Bazzite fullscreen Gaming Mode · Android Jetpack Compose app + Quick Settings tile | **Welcome flow** (setup guide + network tagging) · **Simple layout** (`Full` · `Speed` · `DNS only` profiles) alongside Expert mode · **Windows** tray & window |
| **Server (`ezDNS Server`)** | Headless `ezdns-daemon` RPM / tarball + signed `ezdnsctl` CLI | **HTTPS setup web app** (`ezdnsctl server setup-code`, admin password, pairing PIN/key) · **LAN discovery** (`_ezdns._tcp`) · **App pairing & remote control** · LAN DNS subnet allowlist |
| **History & Upgrades** | Saved settings, rules, and caretaker lock survive updates (`v0.5.0` timeline & 500-query log remain in memory and reset on restart) | **Persistent history** across restarts/updates (90-day counts + optional encrypted query log) · **Android Export/Import** archive for debug→release signing transitions |

---

<a id="client"></a>

## Client — Desktop & Android

<details>
<summary><strong>Screenshots from the preview builds (macOS, Linux, Bazzite, Android)</strong></summary>

<br />

<table>
  <tr>
    <td align="center" width="66%">
      <img src="assets/mac-home-on.png" alt="macOS ezDNS Home window showing Protected status and map" width="100%" />
      <br /><sub><strong>macOS Window (Home):</strong> status, world view, and latency chart</sub>
    </td>
    <td align="center" width="34%">
      <img src="assets/mac-popover-on.png" alt="macOS menu bar popover" width="100%" />
      <br /><sub><strong>macOS Popover:</strong> one-click controls</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/mac-activity.png" alt="macOS Activity lens" width="100%" />
      <br /><sub><strong>Activity Lens:</strong> resolver locations &amp; recent log</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/mac-blocking.png" alt="macOS Safe Browsing and Blocking settings" width="100%" />
      <br /><sub><strong>Settings → Blocking:</strong> Safe Browsing &amp; curated filter lists</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="assets/linux-home-on.png" />
        <source media="(prefers-color-scheme: light)" srcset="assets/home-light.png" />
        <img src="assets/home-light.png" alt="Linux Desktop ezDNS window in light and dark modes" width="100%" />
      </picture>
      <br /><sub><strong>Linux Desktop:</strong> light/dark window (light shot shows Tailscale MagicDNS active)</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/bazzite-on.png" alt="Bazzite Steam Gaming Mode UI" width="100%" />
      <br /><sub><strong>Bazzite / Steam Gaming Mode:</strong> fullscreen gamepad view</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="assets/android-home-on.png" alt="Android ezDNS Home screen" width="220" />
      <br /><sub><strong>Android Home:</strong> Protected</sub>
    </td>
    <td align="center" width="33%">
      <img src="assets/android-blocking.png" alt="Android Safe Browsing screen" width="220" />
      <br /><sub><strong>Android Safe Browsing:</strong> Kids / Teens &amp; PIN</sub>
    </td>
    <td align="center" width="34%">
      <img src="assets/android-coverage.png" alt="Android Coverage showing step-aside for another VPN" width="220" />
      <br /><sub><strong>Android Coverage:</strong> clean step-aside when another VPN runs</sub>
    </td>
  </tr>
</table>

</details>

### Install & use by platform

Choose your operating system below. All downloads come from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases) (`Latest` = `v0.5.0`).

<details>
<summary><strong>macOS (Apple silicon · macOS 14+)</strong> — unsigned preview, Gatekeeper approval, verify &amp; recover</summary>

#### Requirements
- Apple silicon Mac running **macOS 14 or later** (`arm64`)
- Administrator account for background DNS service installation

#### Download & Gatekeeper approval (unsigned / ad-hoc build)
`v0.5.0` builds are **ad-hoc signed, not notarized by Apple**, so macOS Gatekeeper blocks opening the downloaded app on first launch. **Do not disable Gatekeeper globally.** Instead:
1. Download `ezDNS-0.5.0-macOS.zip` (and `SHA256SUMS` to verify) from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases), unzip, and drag **`ezDNS.app`** to **`/Applications`**.
2. Try opening `ezDNS.app` once (or **Control-click / Right-click → Open**).
3. If macOS says the app cannot be opened from an unidentified developer, open **System Settings → Privacy & Security**, scroll down to the `ezDNS.app` notice, click **Open Anyway**, and confirm with your password/Touch ID.

> **Important honest note on v0.5.0 macOS background registration:** Apple requires a paid Developer ID notarized signature before `SMAppService` will automatically register a system `LaunchDaemon` from the `.app`. Because `v0.5.0` is ad-hoc signed, the menu bar app will honestly report that an ad-hoc build cannot auto-register through System Settings alone (`ezdnsd` helper binary is also shipped in Releases alongside the ZIP for manual administrator launchd setup).

#### Verify, pause, and recover
- **Verify:** Open **Coverage → Run check** in the app (looks up a random `.test` probe and checks that macOS uses `127.0.0.1` on port 53). You can also run `scutil --dns` or `dig @127.0.0.1 example.com A` in Terminal.
- **Pause:** Choose **Pause 15 min**, **Pause 1 h**, or **Until resumed** to restore your Mac's original DNS settings temporarily.
- **Remove / recover:** Before removing, pause or turn protection off (or use **Settings → About → Remove background service** if registered) so original DNS settings are restored cleanly. If an installed helper ever leaves DNS pointing to `127.0.0.1` after a crash, run the installed helper's `-restore-dns` recovery mode as root or reset Wi-Fi DNS to Automatic in **System Settings → Network**.

</details>

<details>
<summary><strong>Android (Android 10+ · arm64)</strong> — sideload APK, unknown apps &amp; Play Protect, in-place upgrades</summary>

#### Requirements
- **Android 10 (API 29) or later**, `arm64-v8a` device
- Permission to approve Android's local VPN dialog (no root required)

#### Install & permissions (unsigned / debug-signed preview APK)
1. Download `ezDNS-0.5.0-android-arm64.apk` (verify against `SHA256SUMS`) from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases).
2. When opening the APK from your browser or Files app, allow **"Install unknown apps"** for that app if prompted.
3. Because this preview APK is not distributed via Google Play, **Google Play Protect** may warn that the developer/app is unrecognized — review the source and tap **Install anyway** (or **More details → Install anyway**) to proceed.
4. Open **ezDNS**, tap **Turn on**, and approve Android's **"Connection request"** prompt (ezDNS runs a local DNS-only VPN on your phone — web traffic stays on your normal network).

#### Updates & signing key continuity
- **Updating from `0.4.0`:** `0.4.0` was a private test build signed with a temporary debug key. `0.5.0` and every later version use the permanent ezDNS release key, so Android cannot update in place: uninstall `0.4.0`, then install `0.5.0`. Settings from `0.4.0` are not carried over. From `0.5.0` on, updates install in place.
- **Signing certificate (SHA-256):** `C7:18:A6:B1:EC:3E:52:B7:CD:A9:B0:B9:B9:DB:D8:8B:AF:04:13:40:40:53:A4:C4:B1:07:44:C3:D3:C4:48:3B`. Every official ezDNS APK is signed with this certificate.

#### OEM tips (ColorOS / OPPO / Xiaomi / Samsung), verify & remove
- **Notifications & Quick Settings tile:** Allow notifications so ezDNS can display **Pause 15 min / Pause 1 h / Until resumed**, and drag the **ezDNS** tile into Quick Settings.
- **Private DNS & VPN lockdown:** Leave Android **Private DNS** on **Automatic** or **Off** (Strict Private DNS bypasses local resolvers, so ezDNS steps aside honestly). Keep **Block connections without VPN** **off** so disconnecting never cuts internet access.
- **Background survival:** If your device aggressively kills background services, allow **Background activity** / **Auto launch** in your OEM's battery settings and allow **Alarms & reminders** for timed pauses.
- **Verify:** Open **Coverage → Run check** — you want **Verified** (`selftest.ezdns.test.`).
- **Pause / Uninstall:** Tap **Pause** or toggle off in the app, notification, or Quick Settings tile; Android restores normal DNS immediately when the VPN stops or the app is uninstalled.

</details>

<details>
<summary><strong>Linux Desktop (Fedora 43 / systemd-resolved + NetworkManager)</strong> — RPM, tarball, GNOME &amp; tray</summary>

#### Requirements
- **Fedora 43 `x86_64`** (or systemd ≥ 256 desktop with **`systemd-resolved`** + **`NetworkManager`**)
- Desktop window requires **GTK 3** and **WebKitGTK 4.1**
- Optional **GNOME Shell 49** extension (`ezdns@ezdns.nl`), or **KDE Plasma / Waybar** for `ezdns-tray` (StatusNotifierItem)

#### Option A: Install with RPMs (`dnf`)
1. Download `ezdns-0.5.0-1.fc43.x86_64.rpm`, `ezdns-daemon-0.5.0-1.fc43.x86_64.rpm`, and `SHA256SUMS` from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases).
2. Verify checksums (`sha256sum -c SHA256SUMS --ignore-missing`), then install:
   ```sh
   sudo dnf install ./ezdns-daemon-0.5.0-1.fc43.x86_64.rpm ./ezdns-0.5.0-1.fc43.x86_64.rpm
   sudo usermod -aG ezdns-control "$USER"
   sudo systemctl enable --now ezdnsd.service
   ```
3. **Log out and back in** so `ezdns-control` group membership takes effect.
4. On GNOME 49, enable the indicator: `gnome-extensions enable ezdns@ezdns.nl`. On KDE/Waybar, launch `ezdns-tray`. Open the full window anytime with `ezdns`. New installs start **off** — turn protection on in Home or run `ezdnsctl on`.

#### Option B: Portable tarball / quick unprivileged test
1. Download `ezdns-0.5.0-linux-x86_64.tar.gz` from Releases and extract it preserving permissions.
2. To **try the engine without changing system DNS**:
   ```sh
   dir=$(mktemp -d)
   ./bin/ezdnsd --standalone --data "$dir"
   # In a second terminal:
   ./bin/ezdnsctl --data "$dir" status
   ./bin/ezdns --data "$dir"
   ```
   *(Standalone mode binds loopback port `5335` for testing and does not change system DNS.)*

#### Verify, pause, rescue & remove
- **Verify:** Run **Coverage → Run check** in the UI or `ezdnsctl coverage` in terminal; verify `/run/systemd/resolved.conf.d/99-ezdns.conf` exists while protected and disappears when paused/off (`resolvectl status`).
- **Pause / Rescue:** `ezdnsctl pause 15` / `ezdnsctl resume` / `ezdnsctl off`. Emergency recovery: `sudo ezdns-rescue` (from RPM) or `sudo ./support/linux/rescue-linux.sh` (from tarball).
- **Remove:** `sudo dnf remove ezdns ezdns-daemon` (your `/var/lib/ezdns` settings and `ezdns-control` membership are preserved by default).

</details>

<details>
<summary><strong>Bazzite &amp; Steam Gaming Mode (Fedora Atomic)</strong> — /usr/local bundle &amp; controller UI</summary>

#### Requirements
- Bazzite / Fedora Atomic desktop (`x86_64`) with **`systemd-resolved`** and **`NetworkManager`** active
- Native Steam install (not Flatpak) if adding the optional Gaming Mode shortcut

#### Install into `/usr/local`
1. Download `ezdns-0.5.0-bazzite-x86_64.tar.gz` (or `.zip`) from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases) and extract it to a permanent folder you keep for future updates/uninstalls.
2. Verify `systemd-resolved` is active, then run either:
   ```sh
   sudo ./support/linux/install-linux.sh "$USER"
   # OR using the bundled ujust recipe:
   just --justfile support/linux/ujust/ezdns.just install-ezdns
   ```
3. **Log out and back in.** Binaries live in `/usr/local/bin/`, systemd units in `/etc/systemd/system/`, and your settings in `/var/lib/ezdns` (which survives Bazzite OS image updates and rollbacks!).
4. On GNOME, optionally run `./support/linux/install-gnome.sh` as your user; on KDE Plasma, launch `ezdns-tray`.

#### Optional: Steam Gaming Mode (fullscreen controller UI)
1. In Desktop Mode, **completely exit Steam**, then run as your desktop user:
   ```sh
   ./support/linux/steam/add-shortcut.sh
   ```
2. Launch **ezDNS** inside Gaming Mode under **Non-Steam**. Use **D-pad** to move focus, **A** to select, and **B** to go back or close the window (closing the window leaves the background service running!). You can also preview the layout directly with `ezdns --gamepad --fullscreen`.

#### Verify, rescue & remove
- **Verify:** `ezdnsctl status` and `ezdnsctl coverage`.
- **Rescue / Remove:** `sudo ./support/linux/rescue-linux.sh` restores ordinary DNS; `sudo ./support/linux/uninstall-linux.sh` removes `/usr/local` binaries and units while preserving `/var/lib/ezdns`; `./support/linux/steam/add-shortcut.sh --remove` removes the Steam shortcut.

</details>

<details>
<summary><strong>Windows (Windows 10 / 11)</strong> — <em>Coming soon</em></summary>

The Windows desktop client (`ezDNS` tray app + shared window UI) is **not shipped in v0.5.0** and is planned for a later release:
- Sets per-adapter DNS → `127.0.0.1` via native Windows networking while leaving VPN adapters and NRPT split-DNS rules untouched.
- Shares the same Simple/Expert layouts, Home/Activity/Coverage/Settings lenses, Safe Browsing caretaker mode, and MSI/winget installation.

</details>

<a id="iphone-ipad"></a>
<details>
<summary><strong>iPhone &amp; iPad</strong> — <em>no app; use your own ezDNS Server</em></summary>

**Why there is no ezDNS app for iPhone or iPad.** On iOS and iPadOS, every way an app can handle the device's DNS (a DNS proxy, a local tunnel or Apple's DNS Settings API) requires Apple's *Network Extension* capability, and Apple only grants it to members of the paid Apple Developer Program. ezDNS is a free project without that membership, and apps you build yourself with a free Apple ID are not allowed to use it either (they would also stop working every 7 days). So we can't offer an app for iPhone or iPad right now.

**What you can do instead: run ezDNS Server and point your iPhone or iPad at it.**
1. Run **ezDNS Server** on a box you control: a home server, mini PC or a small VPS.
2. Connect your devices to it privately with **Tailscale** or **WireGuard**.
3. Send their DNS to the server:
   - **Tailscale:** in the admin console under DNS, add your server's Tailscale address as a global nameserver and turn on *Override DNS servers*. Every device running the Tailscale app, iPhone and iPad included, then uses ezDNS. Using the server as an exit node is optional.
   - **WireGuard:** set `DNS =` to the server's WireGuard address in the iPhone/iPad tunnel.

The server mode that answers your tailnet or WireGuard devices (*tailnet resolver mode*) is being built and tested now and arrives in an upcoming 0.5.x release; the [Server guide](#server) will carry the exact steps. It never changes the server's own DNS and never answers the open internet.

</details>

---

<a id="server"></a>

## Server — Headless Linux (`ezDNS Server`)

**Available in `v0.5.0` as `ezdns-daemon` + `ezdnsctl` (CLI-only).** HTTPS setup web app, LAN discovery, and app remote-control are **Coming soon**. Need the extended server guide? See [**docs/SERVER.md**](docs/SERVER.md).

<details open>
<summary><strong>Who ezDNS Server is for (Home Server · Mini PC)</strong></summary>

- **Headless Linux boxes & home servers / mini PCs:** Always-on machines without a desktop tray or GUI (`systemd-resolved` + `ezdnsd`), managed cleanly over SSH via `ezdnsctl`.

</details>

<details>
<summary><strong>Requirements & Install (v0.5.0 CLI-only)</strong></summary>

#### Requirements
- **Linux `x86_64`** (built & packaged for **Fedora 43**; `systemd >= 256`, `systemd-resolved >= 256`, `NetworkManager`)
- Root / `sudo` for package installation; an unprivileged operator added to `ezdns-control` for non-root `ezdnsctl` administration

#### Install `ezdns-daemon` (headless — no desktop GUI packages pulled in)
1. Download `ezdns-daemon-0.5.0-1.fc43.x86_64.rpm` (and `SHA256SUMS`) from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases).
2. Verify and install:
   ```sh
   sha256sum -c SHA256SUMS --ignore-missing
   sudo dnf install ./ezdns-daemon-0.5.0-1.fc43.x86_64.rpm
   sudo usermod -aG ezdns-control "$USER"
   sudo systemctl enable --now ezdnsd.service
   ```
3. **Log out and back in** (or start a fresh SSH session) so `ezdns-control` group membership applies. New installs start **off** (`ezdnsctl on` enables protection).

</details>

<details>
<summary><strong><code>ezdnsctl</code> Basics (v0.5.0 commands)</strong></summary>

Run as any member of `ezdns-control` (add `--json` before a command for machine-readable output):

```sh
# Status, power & pause
ezdnsctl status
ezdnsctl on
ezdnsctl pause 15          # 15 | 60 | until
ezdnsctl resume
ezdnsctl off

# Verify & inspect
ezdnsctl coverage          # checks systemd-resolved ownership + bypass hints
ezdnsctl selftest          # signed proof lookup via system resolver
ezdnsctl history hour      # hour | day | week
ezdnsctl log 20            # newest 20 in-memory queries (v0.5.0)

# Safe Browsing & caretaker lock (PIN prompted securely without shell echo)
ezdnsctl safe status
ezdnsctl safe level kids   # kids | teens
ezdnsctl safe on
ezdnsctl safe pin set
ezdnsctl safe off

# Lists, allow/deny & maintenance
ezdnsctl domain deny tracker.example
ezdnsctl domain allow safe.example
ezdnsctl probe             # re-measure encrypted upstream health
ezdnsctl flush             # flush DNS cache
ezdnsctl refresh           # refresh blocklists
```

Emergency DNS restoration from root at any time: `sudo /usr/libexec/ezdnsd --restore-dns` (or `sudo systemctl stop ezdnsd.service`).

</details>

<details>
<summary><strong>Security & Updates: Why it stays LAN/loopback-safe and keeps your settings</strong></summary>

- **Never an open public DNS resolver:** In `v0.5.0`, `ezdns-daemon` binds **loopback only** (`127.0.0.1:5335` and `[::1]:5335`), with an authenticated local HTTP API on `127.0.0.1:5380` (`api-token` in `/run/ezdns`, `0640` `ezdns:ezdns-control`).
- **Sandboxed worker:** DNS parsing, TLS/DoH/DoT, and list downloads run unprivileged as the dedicated `ezdns` user (`NoNewPrivileges=yes`, `ProtectSystem=strict`, `CapabilityBoundingSet=`). Only the minimal socket-activated helper manages `/run/systemd/resolved.conf.d/99-ezdns.conf`, removing it cleanly on stop or crash.
- **Updates keep configuration:** `/var/lib/ezdns` (`StateDirectory=ezdns`) persists `config.json`, custom rules, blocklists, and caretaker PIN hash across `dnf upgrade`, `systemctl try-restart`, and `dnf remove`. *(Note: in `v0.5.0`, query history and counters stay in RAM; persistent history across server restarts arrives in a later release.)*

</details>

<details>
<summary><strong>Server Walkthrough: Setup Web App, Discovery &amp; App Pairing <em>(Coming soon)</em></strong></summary>

Here is how headless setup and remote control will work (not yet shipped in `v0.5.0` — see [**docs/SERVER.md**](docs/SERVER.md) for the full preview):
1. **First-run HTTPS Setup Web App:** On first launch, `ezdns-server` serves a local setup page over **HTTPS** with a machine-generated self-signed certificate (fingerprint visible via `ezdnsctl server info` and journal), only on allowed LAN interfaces (never a public address).
2. **One-time claim:** The web page stays locked until you enter the one-time **setup code** printed by `ezdnsctl server setup-code`, preventing anyone else on your LAN from claiming your server first.
3. **Admin password & pairing PIN:** Set an admin password (`Argon2id`) and a **pairing PIN or key**, choose providers, blocking, and Safe Browsing, and optionally toggle LAN DNS serving (allowlisted subnets only — never public). Turn the web UI off anytime (`ezdnsctl server web off`); CLI can always do everything.
4. **LAN Discovery (`_ezdns._tcp`) & App Pairing:** Desktop and Android apps discover `_ezdns._tcp` on your LAN (or connect by address over your own VPN), display the server's **certificate fingerprint** for confirmation, accept your pairing PIN once (never saved on the client), receive a **revocable per-device key**, and unlock a **Server** remote-control lens right inside your app — without altering your device's own DNS protection.

</details>

---

<a id="vpn"></a>

## Shared Guides & Honest Limits

<details>
<summary><strong>Works alongside your VPN (Tailscale · Proton VPN · Mullvad · WireGuard)</strong></summary>

- **Linux (Desktop & Server):** Runs natively side by side via `systemd-resolved` routing rules. `ezDNS` sets the global `~.` fallback while your VPN keeps its interface routes and private domains (such as Tailscale MagicDNS `*.ts.net` and `100.64.0.0/10` reverse zones). No query leaks out to your ISP, and ezDNS steps aside cleanly if another link also claims `~.`.
- **macOS:** Split-tunnel VPNs (such as Tailscale with MagicDNS) coexist automatically: private domains stay on the VPN resolver while general internet lookups go through `ezDNS`. Full-tunnel VPNs that claim the default resolver cause `ezDNS` to step aside cleanly instead of competing.
- **Android:** Android allows **one active `VpnService` per user profile**. When you connect Tailscale, Proton VPN, Mullvad, or WireGuard, `ezDNS` cleanly hands over the slot (*"Paused for another VPN"*) and notifies you when you can resume in one tap. It never breaks or fights your tunnel.

</details>

<details>
<summary><strong>How to verify DNS protection (Coverage self-test)</strong></summary>

1. Open **Coverage** (Desktop/Android) or run `ezdnsctl coverage` / `ezdnsctl selftest` (Linux).
2. **ezDNS** generates a fresh random lookup under `selftest.ezdns.test.` through the **actual OS resolver** (`getaddrinfo` / system DNS) and verifies with a signed receipt that the request reached your local `ezDNS` engine (without ever connecting to the returned test IP).
3. Coverage also warns honestly about bypasses such as **Browser Secure DNS (DoH)** (Chrome, Firefox, Edge, Brave, Arc, Opera), **iCloud Private Relay**, **Android Private DNS (Strict)**, or competing VPN/DNS profiles.

</details>

<details id="testing-and-privacy">
<summary><strong>Privacy, Honest Limits &amp; What Is Tested in v0.5.0</strong></summary>

- **Zero accounts, zero cloud telemetry:** All lookups, filter lists, and optional Safe Browsing caretaker PINs (`Argon2id`) stay locally on your device. Resolver map locations come from local provider metadata and a bundled city table — your queried domains are never sent to a geolocation service.
- **Unsigned preview status (`v0.5.0`):** Release builds pass workspace automated unit/harness/package/screenshot checks on macOS, Fedora 43, and Android; **full live hardware verification** on owner Mac, Fedora workstation, Bazzite Gaming Mode hardware, and physical Android phones is actively ongoing in this public preview.
- **No inflated speed promises:** Local hot caching (`RAM`) and burst deduplication reduce repeated upstream traffic, and parallel hedged racing recovers faster when an upstream resolver stalls; DNS cannot add raw download bandwidth.
- **History across updates in `v0.5.0`:** Configuration, custom providers, blocklist choices, network rules, and Caretaker PINs survive updates from `v0.5.0` on (`Android` from 0.5.0 onward, `Linux` `/var/lib/ezdns`, `macOS` `/Library/Application Support/ezDNS`). Activity timeline charts and the 500-query ring still live in RAM in `v0.5.0` and reset on restart until a coming release adds crash-safe on-disk history.

</details>

---

<p align="center">
  <strong>ezDNS — Easy Internet Booster</strong><br />
  <sub>Public preview (`v0.5.0`, unsigned builds) · <a href="https://github.com/NamasteJasutin/ezdns-app/releases">GitHub Releases</a> · <a href="docs/SERVER.md">Server Guide</a> · <a href="#top">Back to top ↑</a></sub>
</p>
