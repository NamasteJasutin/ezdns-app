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
  <img src="assets/badge-version.svg" alt="release: v0.5.3" />
  <img src="assets/badge-status.svg" alt="builds: unsigned, public preview" />
  <img src="assets/badge-editions.svg" alt="editions: Client, Android, Server (CLI)" />
  <img src="assets/badge-coming.svg" alt="Next: Server Web App and Remote Control" />
</p>

> **Public preview — current release [`v0.5.3`](https://github.com/NamasteJasutin/ezdns-app/releases/tag/v0.5.3)** for **Android**, **macOS** and **ezDNS Server** (Ubuntu/Debian). Download from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases/latest) and check files against `SHA256SUMS`. Linux desktop and Bazzite packages return in a later release. See [What's in v0.5.3 vs. Coming soon](#whats-new-and-coming) and [Honest Testing Status](#testing-and-privacy) before installing.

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
        Available in <strong>v0.5.3</strong> for <strong>macOS</strong> and <strong>Android</strong>. <em>Linux desktop and Bazzite return in a later release; Windows coming soon.</em>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3><a href="#server">Server — Headless Linux →</a></h3>
      <p>
        CLI-only Linux DNS service (<code>ezdns-daemon</code> + <code>ezdnsctl</code>) for home servers and mini PCs.
        <strong>v0.5.3</strong> serves your Tailscale or WireGuard devices (iPhone and iPad too) from Ubuntu 24.04 or Debian 13, managed with <code>ezdnsctl</code>. <em>HTTPS setup web app, discovery &amp; app pairing coming soon.</em>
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

## What is in v0.5.3 vs. Coming soon

| Area | Available now in **v0.5.3** | **Coming soon** |
|---|---|---|
| **Client UI** | macOS menu bar + window · Android app + Quick Settings tile · update notices (view or skip a version) | **Linux desktop** (window, GNOME extension, tray) and **Bazzite** Gaming Mode packages · **Welcome flow** (setup guide + network tagging) · **Simple layout** (`Full` · `Speed` · `DNS only` profiles) alongside Expert mode · **Windows** tray & window |
| **Server (`ezDNS Server`)** | Ubuntu 24.04 / Debian 13 `amd64` package · serves Tailscale and WireGuard devices (iPhone and iPad included) on their tunnel address only · signed local `ezdnsctl` CLI · update checks | **HTTPS setup web app** (`ezdnsctl server setup-code`, admin password, pairing PIN/key) · **LAN discovery** (`_ezdns._tcp`) · **App pairing & remote control** · LAN DNS subnet allowlist |
| **History & Upgrades** | Activity totals kept across restarts and updates (7, 30 or 90 days) · optional encrypted query names (1 or 24 hours, off by default) · Android export/import of settings and profiles · settings survive updates | **App wording switch** (Classic / New) · train and 5G tuning · Windows |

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

Choose your operating system below. All downloads come from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases/latest) (`Latest` = `v0.5.3`).

<details>
<summary><strong>macOS (Apple silicon · macOS 14+)</strong> — unsigned preview, Gatekeeper approval, verify &amp; recover</summary>

#### Requirements
- Apple silicon Mac running **macOS 14 or later** (`arm64`)
- Administrator account for background DNS service installation

#### Download & Gatekeeper approval (unsigned / ad-hoc build)
`v0.5.3` builds are **ad-hoc signed, not notarized by Apple**, so macOS Gatekeeper blocks opening the downloaded app on first launch. **Do not disable Gatekeeper globally.** Instead:
1. Download `ezDNS-0.5.3-macOS.zip` (and `SHA256SUMS` to verify) from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases), unzip, and drag **`ezDNS.app`** to **`/Applications`**.
2. Try opening `ezDNS.app` once (or **Control-click / Right-click → Open**).
3. If macOS says the app cannot be opened from an unidentified developer, open **System Settings → Privacy & Security**, scroll down to the `ezDNS.app` notice, click **Open Anyway**, and confirm with your password/Touch ID.

> **Important honest note on macOS background registration:** Apple requires a paid Developer ID notarized signature before `SMAppService` will automatically register a system `LaunchDaemon` from the `.app`. Because `v0.5.3` is ad-hoc signed, the menu bar app will honestly report that an ad-hoc build cannot auto-register through System Settings alone (`ezdnsd-0.5.3-macos-arm64` helper binary is also shipped in Releases alongside the ZIP for manual administrator launchd setup).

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

#### Install & permissions (release-signed preview APK)
1. Download `ezDNS-0.5.3-android-arm64.apk` (verify against `SHA256SUMS`) from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases).
2. When opening the APK from your browser or Files app, allow **"Install unknown apps"** for that app if prompted.
3. Because this preview APK is not distributed via Google Play, **Google Play Protect** may warn that the developer/app is unrecognized — review the source and tap **Install anyway** (or **More details → Install anyway**) to proceed.
4. Open **ezDNS**, tap **Turn on**, and approve Android's **"Connection request"** prompt (ezDNS runs a local DNS-only VPN on your phone — web traffic stays on your normal network).

#### Updates & signing key continuity
- **Updating from `0.5.x`:** install the new APK over the old one; your settings and history stay. If you are on `0.5.2` and see *"Could not open saved data"*, install `0.5.3`: it fixes this and keeps your data. Don't uninstall first, or your data is erased.
- **Updating from `0.4.0`:** `0.4.0` was a private test build signed with a temporary debug key. `0.5.0` and every later version use the permanent ezDNS release key, so Android cannot update in place: uninstall `0.4.0`, then install the latest version. Settings from `0.4.0` are not carried over. From `0.5.0` on, updates install in place.
- **Signing certificate (SHA-256):** `C7:18:A6:B1:EC:3E:52:B7:CD:A9:B0:B9:B9:DB:D8:8B:AF:04:13:40:40:53:A4:C4:B1:07:44:C3:D3:C4:48:3B`. Every official ezDNS APK is signed with this certificate.

#### OEM tips (ColorOS / OPPO / Xiaomi / Samsung), verify & remove
- **Notifications & Quick Settings tile:** Allow notifications so ezDNS can display **Pause 15 min / Pause 1 h / Until resumed**, and drag the **ezDNS** tile into Quick Settings.
- **Private DNS & VPN lockdown:** Leave Android **Private DNS** on **Automatic** or **Off** (Strict Private DNS bypasses local resolvers, so ezDNS steps aside honestly). Keep **Block connections without VPN** **off** so disconnecting never cuts internet access.
- **Background survival:** If your device aggressively kills background services, allow **Background activity** / **Auto launch** in your OEM's battery settings and allow **Alarms & reminders** for timed pauses.
- **Verify:** Open **Coverage → Run check** — you want **Verified** (`selftest.ezdns.test.`).
- **Pause / Uninstall:** Tap **Pause** or toggle off in the app, notification, or Quick Settings tile; Android restores normal DNS immediately when the VPN stops or the app is uninstalled.

</details>

<details>
<summary><strong>Linux Desktop (Fedora 43 · GNOME · KDE)</strong> — <em>returns in a later release</em></summary>

Linux desktop packages (window, GNOME 49 extension and tray) are not part of `v0.5.3`. They are being re-qualified on fresh test machines and return in a later release, together with this install guide. Until then:
- To protect devices on your network, run **[ezDNS Server](#server)** on a Linux box and point your devices at it over Tailscale or WireGuard.
- Watch [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases) or this page for the Linux desktop return.

</details>

<details>
<summary><strong>Bazzite &amp; Steam Gaming Mode (Fedora Atomic)</strong> — <em>returns in a later release</em></summary>

The Bazzite bundle (with the fullscreen controller UI for Steam Gaming Mode) is not part of `v0.5.3`. It returns with the Linux desktop packages in a later release.

</details>

<details>
<summary><strong>Windows (Windows 10 / 11)</strong> — <em>Coming soon</em></summary>

The Windows desktop client (`ezDNS` tray app + shared window UI) is **not shipped yet** and is planned for a later release:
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

This server mode is available now (since `v0.5.2`). The [Server guide](docs/SERVER.md) has the exact steps, including how to check that the server itself ignores tailnet DNS before you add it as a nameserver. It never changes the server's own DNS and never answers the open internet.

</details>

---

<a id="server"></a>

## Server — Headless Linux (`ezDNS Server`)

**Available in `v0.5.3` as an Ubuntu 24.04 / Debian 13 `amd64` package (`ezdns-daemon`) with the `ezdnsctl` CLI.** It answers your Tailscale or WireGuard devices on the tunnel address only, keeps the server's own DNS untouched, and never answers the open internet. HTTPS setup web app, LAN discovery and app remote control are **coming soon**. Full guide: [**docs/SERVER.md**](docs/SERVER.md).

<details open>
<summary><strong>Who ezDNS Server is for</strong></summary>

- **Home servers, mini PCs and small VPSes** that your phones, tablets and laptops reach over **Tailscale** or **WireGuard** — the way to use ezDNS on **iPhone and iPad**.
- Managed over SSH with `ezdnsctl`; no desktop packages needed.

</details>

<details>
<summary><strong>Quick start (v0.5.3)</strong></summary>

#### Requirements
- **Ubuntu 24.04** or **Debian 13**, `amd64` (systemd 255+, glibc 2.39+), with Tailscale or WireGuard set up
- Root / `sudo`. A resolver already on loopback port 53 (for example on a mail server) can stay where it is.

#### Install and serve your tailnet
1. Download `ezdns-daemon_0.5.3-1_amd64.deb` and `SHA256SUMS` from [**GitHub Releases**](https://github.com/NamasteJasutin/ezdns-app/releases/latest), then verify and install:
   ```sh
   sha256sum -c SHA256SUMS --ignore-missing
   sudo apt-get install ./ezdns-daemon_0.5.3-1_amd64.deb
   ```
2. Start the server and listen on this machine's tunnel address (find it with `tailscale ip -4` / `tailscale ip -6`):
   ```sh
   sudo systemctl enable --now ezdns-server.service
   sudo ezdnsctl server listen add 100.72.33.1:53        # your address
   sudo ezdnsctl server listen add '[fd7a:115c:a1e0::1]:53'   # optional IPv6
   sudo ezdnsctl on
   sudo ezdnsctl status
   ```
3. From another device on the tunnel, test both transports: `dig @100.72.33.1 example.org A` and `dig @100.72.33.1 example.org A +tcp`.
4. Point your devices at it (Tailscale admin console → DNS, or WireGuard `DNS =`). Read [Set up Tailscale DNS](docs/SERVER.md#set-up-tailscale-dns) first: the server itself must ignore tailnet DNS before you make it a global nameserver.

`sudo ezdnsctl off` closes the DNS listeners; `sudo ezdnsctl on` resumes. Updates install over the old package and keep your settings.

</details>

<details>
<summary><strong>Server Walkthrough: Setup Web App, Discovery &amp; App Pairing <em>(Coming soon)</em></strong></summary>

Here is how headless setup and remote control will work (not yet shipped in `v0.5.3` — see [**docs/SERVER.md**](docs/SERVER.md) for the full preview):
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
<summary><strong>Privacy, Honest Limits &amp; What Is Tested in v0.5.3</strong></summary>

- **Zero accounts, zero cloud telemetry:** All lookups, filter lists, and optional Safe Browsing caretaker PINs (`Argon2id`) stay locally on your device. Resolver map locations come from local provider metadata and a bundled city table — your queried domains are never sent to a geolocation service.
- **Preview status (`v0.5.3`):** Every Android release is installed and tested on a physical phone before publishing: upgrade from the previous version with data kept, On, Off, Pause and Resume, provider and profile switches, Safe Browsing, Turn off, and a check that only DNS goes through ezDNS. The Mac app is ad-hoc signed (not notarized). ezDNS Server is verified on a VPS over Tailscale (IPv4 and IPv6, UDP and TCP).
- **No inflated speed promises:** Local hot caching (`RAM`) and burst deduplication reduce repeated upstream traffic, and parallel hedged racing recovers faster when an upstream resolver stalls; DNS cannot add raw download bandwidth.
- **History across updates:** Settings, custom providers, blocklist choices, network rules and caretaker PINs survive updates. Since `v0.5.2`, activity totals are kept on disk for 7, 30 or 90 days; saving query names is optional, encrypted and off by default.

</details>

---

<p align="center">
  <strong>ezDNS — Easy Internet Booster</strong><br />
  <sub>Public preview (`v0.5.3`) · <a href="https://github.com/NamasteJasutin/ezdns-app/releases">GitHub Releases</a> · <a href="docs/SERVER.md">Server Guide</a> · <a href="#top">Back to top ↑</a></sub>
</p>
