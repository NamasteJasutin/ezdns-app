<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg" />
    <img src="assets/hero-light.svg" alt="ezDNS — Easy Internet Booster" width="100%" />
  </picture>
</p>

# ezDNS — Easy Internet Booster

[![Release 0.5.4](badges/release.svg)](https://github.com/NamasteJasutin/ezdns-app/releases/tag/v0.5.4) ![Windows · Linux · macOS · Android](badges/platforms.svg) ![Stable](badges/status.svg)

## So, what is ezDNS?

Let's assume you know a couple: **Jane & Joe**. You've been to their place a hundred times. If I asked you where they live, you'd just point: "over there, blue door."

But now I want to send them a letter. Pointing won't help me. The postman needs an address.

**That's DNS, in a nutshell.** You know the name, `youtube.com`. Your phone needs the address. So before anything loads, it has to ask someone: *"Hey, where does YouTube live?"*

Now imagine having to remember the address of everyone in the world. You couldn't, and neither can your local postman. He knows his own neighbourhood. For a house on the other side of the planet, he asks the next post office, which may have to ask another one. Meanwhile, you're looking at a blank page.

And here's the funny part: the device you're reading this on probably asks **just the one post office it was given**, by your internet provider or whatever Wi-Fi you're on. You never picked it. Slow day over there? You wait. Closed? "The internet is down", even though your connection is perfectly fine.

**We thought: why not just ask better post offices?**

That's ezDNS. It asks some of the biggest and fastest ones around, and it doesn't bet everything on one. If the first takes too long, it asks another and runs with whoever answers first. And while we're at it:

- **It remembers.** Asked for Jane & Joe a minute ago? It still knows, so you get the answer almost instantly.
- **It seals the envelope.** Your questions to those post offices travel encrypted, so nobody else on the café Wi-Fi gets to read them. Only if none of them can be reached does it fall back to your normal DNS, so you're not left stranded.
- **It bins the junk mail.** Known ad, tracking and malware addresses can be blocked before they ever reach you.

Now, because we're friends: **it won't make your downloads faster.** The road to Jane & Joe's house stays the same. You just stop standing around waiting for directions. You'll feel it most when apps and pages start loading, and on those days when your normal DNS is having a moment.

It's free, there's no account, and you can switch it off whenever you like. Give it a week. If you don't notice a thing, no hard feelings. 😉

**[Get ezDNS for your device ↓](#choose-your-download)**

---

**[Choose your wording and see when DNS protection is active](https://github.com/NamasteJasutin/ezdns-app/releases/tag/v0.5.4)**

> **Upgrading from 0.5.0–0.5.3: download once by hand**
>
> GitHub moved where release files are served from, so versions 0.5.0–0.5.3 show "Couldn't check for updates" and won't notify you about this release. Download and install this release once from the [latest release page](https://github.com/NamasteJasutin/ezdns-app/releases/tag/v0.5.4); after that, update notifications work again.

The app answers DNS lookups, caches recent answers and filters domains you choose to block. Use the client on one device or run Server for devices on your private network. Apps with their own DNS service may bypass your choices.

The screenshots show earlier previews. On Windows, Linux, macOS and Android, open **Settings → App wording** to switch between **Classic** (the default) and **New**. Changing the wording leaves your DNS settings alone.

## How-to guides

- [Android guide](howto/android.md) — install or upgrade, turn on protection, Profiles, Blocking and About
- [Windows guide](howto/windows.md) — Desktop vs Server, SmartScreen, tray and uninstall
- [Linux guide](howto/linux.md) — Debian/Ubuntu and Fedora packages, upgrades and `ezdnsctl`
- [macOS guide](howto/macos.md) — Preview: what works, what needs manual setup

## Choose your download

| Computer or device | Computer or device |
|---|---|
| **Windows**<br>Desktop · x86_64 · **Release** [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-windows-x86_64.exe)<br>Server · x86_64 · **Release** [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-windows-x86_64.exe)<br>Desktop · arm64 · **Preview** [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-windows-arm64.exe)<br>Server · arm64 · **Preview** [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-windows-arm64.exe) | **macOS**<br>Desktop with Server · x86_64 · **Preview** [App ZIP](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-macos-universal.zip)<br>Desktop with Server · arm64 · **Preview** [App ZIP](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-macos-universal.zip) |
| **Linux**<br>Desktop · x86_64 · **Release** [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.rpm) / [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.tar.gz) / [Bazzite](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.bazzite.tar.gz) / [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.deb)<br>Server · x86_64 · **Release** [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.rpm) / [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.deb) / [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.tar.gz)<br>Desktop · arm64 · **Preview** [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.rpm) / [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.tar.gz) / [Bazzite](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.bazzite.tar.gz) / [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.deb)<br>Server · arm64 · **Preview** [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-arm64.rpm) / [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-arm64.deb) / [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-arm64.tar.gz)<br>Server · armv7 · **Preview** [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-armv7.deb) / [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-armv7.tar.gz) / [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-armv7.rpm) | **Android**<br>Mobile · arm64 · **Release** [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-arm64.apk)<br>Mobile · x86_64 · **Preview** [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-x86_64.apk)<br>Mobile · armv7 · **Preview** [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-armv7.apk)<br>Mobile · universal · **Preview** [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-universal.apk) |
| **iPhone / iPad**<br>[Use Server over a VPN](#iphone-and-ipad) | **ChromeOS**<br>Try Server over your VPN. Android app support is unverified. |
| **TVs and other devices**<br>Use Server on your private network. | **Release** means the main install was tested on a device or in a full VM. **Preview** means less testing or a known limit. See [Known limits](#known-limits). |

<details><summary>Additional files and previous download names</summary>

- **Preview** · [ezDNS-0.5.4-macOS.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-macOS.zip)
- **Preview** · [ezdnsd-0.5.4-macos-arm64](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdnsd-0.5.4-macos-arm64)
- **Release** · [ezDNS-0.5.4-android-arm64.apk](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-android-arm64.apk)
- **Release** · [ezDNS-0.5.4-android-arm64.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-android-arm64.zip)
- **Release** · [ezdns-daemon_0.5.4-1_amd64.deb](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-daemon_0.5.4-1_amd64.deb)
- **Release** · [ezdns-0.5.4-linux-x86_64.tar.gz](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-linux-x86_64.tar.gz)
- **Preview** · [ezdns-0.5.4-linux-aarch64.tar.gz](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-linux-aarch64.tar.gz)
- **Release** · [ezdns-0.5.4-bazzite-x86_64.tar.gz](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-bazzite-x86_64.tar.gz)
- **Release** · [ezdns-0.5.4-bazzite-x86_64.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-bazzite-x86_64.zip)
- **Release** · [ezdns@ezdns.nl-0.5.4.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns%40ezdns.nl-0.5.4.zip)
- **Release** · [ezdns-0.5.4-1.fc43.x86_64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-1.fc43.x86_64.rpm)
- **Release** · [ezdns-daemon-0.5.4-1.fc43.x86_64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-daemon-0.5.4-1.fc43.x86_64.rpm)
- **Preview** · [ezdns-0.5.4-1.fc43.aarch64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-1.fc43.aarch64.rpm)
- **Preview** · [ezdns-daemon-0.5.4-1.fc43.aarch64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-daemon-0.5.4-1.fc43.aarch64.rpm)

</details>

## Known limits

- **macOS:** the download can’t install or update its background service by itself. See the [macOS guide](howto/macos.md) before you download. The service may also stop and restart when too many connections are open at once, so lookups can fail for a few seconds.
- **Windows arm64:** built and inspected, but never run on an arm64 PC.
- **Linux x86_64:** install, DNS answers and removal were tested on Debian 12 (Desktop and Server) and Fedora 43 (Desktop), and the update from 0.5.3 on Debian 13 (Server). On Fedora 43 Server only the install and service start were checked. Debian 13 Desktop, Ubuntu and Bazzite were not part of this release’s install tests.
- **Linux arm64 and armv7:** Server was tested in emulated Debian 12. Desktop arm64 was not installed.

## iPhone and iPad

There’s no separate iOS app. For example, install Server on a mini PC, Raspberry Pi or VPS. Join it to Tailscale, choose its private tunnel address and allow the iPad’s peer address. Verify a lookup over the tunnel, then add the server’s Tailscale address as your tailnet DNS server. Install Tailscale on the iPad and join the same tailnet. Leave public DNS ports closed.

You can also configure a Tailscale exit node if you want to route other traffic through that machine. It’s optional for DNS. With WireGuard, use the server’s tunnel address in your device’s DNS settings.

## Before you install or update

Download [SHA256SUMS](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/SHA256SUMS) and compare the line for each file with `sha256sum FILE` on Linux or `shasum -a 256 FILE` on macOS. Stop on any difference. [PROVENANCE.json](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/PROVENANCE.json) lists the build and file hashes. These records are unsigned. A matching checksum alone cannot tell you who published the file. The [download index](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/releases.json) and [update record](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/latest.json) describe this version.

Keep your current installation and saved data during updates. If settings fail to open, leave them intact and retry with a compatible build. Use Pause to stop protection temporarily. Turn it off before removing a client and check that ordinary lookups still work.

## Windows Desktop and Server

Choose one installer per computer. Desktop includes the window and tray and needs Microsoft Edge WebView2 Runtime. Server runs without a window and serves selected tunnel addresses. Both start off. Check the version and the SHA-256 with `Get-FileHash -Algorithm SHA256 FILE` before running setup.

Quit the tray before an upgrade and run the installer for the same edition. For Server, configure allowed peers and listen addresses with `ezdnsctl` before turning it on. To remove either edition, use Installed apps in Windows Settings.

## Android client

![Android home screen](assets/android-home-on.png)

Choose the APK for your device. The legacy ZIP contains the arm64 APK. Verify the package `nl.jasutinai.ezdns` and signer with Android build tools. The certificate SHA-256 is `c718a6b1ec3e52b7cda9b0b9b9dbd88baf0413404053a4c4b10744c3d3c4483b`. For the same package and signer, open the APK to update in place. If prompted, allow Install unknown apps for the app opening the download, then turn that permission off again. Keep 0.4.0 or a differently signed app installed until you have a verified export and a compatible way to import it.

Turn on DNS protection, approve the local VPN and check Coverage. Android has one VPN slot. If another VPN takes over, check which app is active. For recovery, turn off Always-on VPN for this app if enabled and disconnect it. Uninstalling in Android Settings erases this app’s data.

## Mac client

![Mac home screen](assets/mac-home-on.png)

Both Mac links download one universal app with Server inside. The standalone daemon is for existing managed setups. This build is ad-hoc signed and lacks Apple notarization. Review the download before using Privacy & Security in System Settings to confirm opening it.

Quit the old app and use its service removal option first if you registered it there. Keep one copy in Applications. This build can’t install its background service by itself. Read the [macOS guide](howto/macos.md) first. If the service is unavailable, keep your current setup. Check Coverage after turning on. To recover, turn off protection and check your network’s previous DNS settings. Remove the service using the original installation method before deleting the app.

## Fedora and Bazzite clients

![Fedora home screen](assets/linux-home-on.png) ![Gaming Mode](assets/bazzite-on.png)

Desktop requires NetworkManager, systemd-resolved, GTK 3 and WebKitGTK 4.1. Quit the window and tray before upgrading. Keep the same installation method. On Fedora install the matching desktop and daemon RPMs together. The RPMs are unsigned. On Bazzite extract the bundle in Desktop Mode, read the included guide and use `support/linux/install-linux.sh`. Keep the bundle for repairs. Sign out and back in, open the app and check Coverage.

For recovery, turn protection off and check `resolvectl status`. Remove any optional GNOME extension and Steam shortcut using the bundle instructions. Use the package manager for RPMs or the matching `support/linux/uninstall-linux.sh` for a bundle. Keep `/var/lib/ezdns` private and intact.

## Server for Tailscale or WireGuard

Use an Ubuntu or Debian machine you control with systemd 252 or later and glibc 2.36 or later. Install or update the unsigned ezdns-daemon DEB with your package manager. Leave the host resolver alone. A new installation starts off. Stop if the desktop ezdnsd service is active or enabled. The two services conflict.

1. Record your existing client DNS settings. Find the server’s private tunnel address and the peer addresses you want to allow. Keep TCP and UDP port 53 private to the tunnel.
2. As administrator, start `ezdns-server.service` and check `ezdnsctl server listen list`. Use `ezdnsctl server allow add PEER/32` for each allowed IPv4 peer, or `/128` for IPv6. An explicit list replaces the defaults. Check `ezdnsctl server allow list`.
3. Use `ezdnsctl server listen add ADDRESS:53` with the server’s own tunnel address. Enclose IPv6 addresses in brackets. Run `ezdnsctl on` and check `ezdnsctl status`. Test DNS from an allowed peer over both TCP and UDP before changing any client settings.
4. Set the private server address as DNS for the intended VPN clients. Check ordinary and private names. Use `ezdnsctl doctor` for local diagnostics. Stop if checks fail.

To pause, run `ezdnsctl off` after switching clients to another working resolver. To recover or remove, restore the previous VPN DNS settings first. Confirm client lookups, then stop and disable `ezdns-server.service` and remove the package if needed. Keep the state directory for recovery.
