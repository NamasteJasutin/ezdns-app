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

> **Already using 0.5.0 to 0.5.3?** Please download this one by hand, just this once. GitHub moved its release files, so your version can't see the update. After that, update notices work again.

## Choose your download

Pick your device and you're nearly there. New in 0.5.4: [Choose your wording and see when DNS protection is active](https://github.com/NamasteJasutin/ezdns-app/releases/tag/v0.5.4).

| Your device | Status | Download |
|---|---|---|
| **Android phone or tablet** | Release | [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-arm64.apk) |
| **Windows PC** | Release | [Desktop](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-windows-x86_64.exe) · [Server](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-windows-x86_64.exe) |
| **Linux PC** | Release | Desktop: [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.deb) · [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.rpm) · [Bazzite](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.bazzite.tar.gz) · [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.tar.gz)<br>Server: [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.deb) · [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.rpm) · [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.tar.gz) |
| **Mac** | Preview | [App ZIP](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-macos-universal.zip) ([read this first](howto/macos.md)) |

**Desktop** looks after the computer it runs on. **Server** runs at home and looks after your other devices over Tailscale or WireGuard, including an iPhone or iPad, which can't run ezDNS themselves.

**Release** means we tested the main install on a real device or a full virtual machine. **Preview** means less testing, or a limit to know about first. These links suit most phones and Intel or AMD computers.

<p align="center">
  <img src="assets/howto/android-home.png" alt="ezDNS on Android with DNS protection switched on" width="260" />
</p>

<details><summary><strong>All files, other processors and older file names</strong></summary>

| System | Edition | Processor | Status | Files |
|---|---|---|---|---|
| Windows | Desktop | x86_64 | Release | [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-windows-x86_64.exe) |
| Windows | Server | x86_64 | Release | [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-windows-x86_64.exe) |
| macOS | Desktop with Server | x86_64 | Preview | [App ZIP](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-macos-universal.zip) |
| Linux | Desktop | x86_64 | Release | [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.deb) · [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.rpm) · [Bazzite](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.bazzite.tar.gz) · [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-x86_64.tar.gz) |
| Linux | Server | x86_64 | Release | [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.deb) · [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.rpm) · [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-x86_64.tar.gz) |
| Windows | Desktop | arm64 | Preview | [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-windows-arm64.exe) |
| Windows | Server | arm64 | Preview | [Setup](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-windows-arm64.exe) |
| macOS | Desktop with Server | arm64 | Preview | [App ZIP](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-macos-universal.zip) |
| Linux | Desktop | arm64 | Preview | [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.deb) · [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.rpm) · [Bazzite](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.bazzite.tar.gz) · [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-desktop-linux-arm64.tar.gz) |
| Linux | Server | arm64 | Preview | [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-arm64.deb) · [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-arm64.rpm) · [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-arm64.tar.gz) |
| Linux | Server | armv7 | Preview | [DEB](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-armv7.deb) · [RPM](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-armv7.rpm) · [Tarball](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-server-linux-armv7.tar.gz) |
| Android | Mobile | arm64 | Release | [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-arm64.apk) |
| Android | Mobile | x86_64 | Preview | [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-x86_64.apk) |
| Android | Mobile | armv7 | Preview | [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-armv7.apk) |
| Android | Mobile | universal | Preview | [APK](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-mobile-android-universal.apk) |

The same files under the names earlier versions used, plus a few extras:

- [ezDNS-0.5.4-macOS.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-macOS.zip)
- [ezdnsd-0.5.4-macos-arm64](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdnsd-0.5.4-macos-arm64)
- [ezDNS-0.5.4-android-arm64.apk](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-android-arm64.apk)
- [ezDNS-0.5.4-android-arm64.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezDNS-0.5.4-android-arm64.zip)
- [ezdns-daemon_0.5.4-1_amd64.deb](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-daemon_0.5.4-1_amd64.deb)
- [ezdns-0.5.4-linux-x86_64.tar.gz](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-linux-x86_64.tar.gz)
- [ezdns-0.5.4-linux-aarch64.tar.gz](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-linux-aarch64.tar.gz)
- [ezdns-0.5.4-bazzite-x86_64.tar.gz](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-bazzite-x86_64.tar.gz)
- [ezdns-0.5.4-bazzite-x86_64.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-bazzite-x86_64.zip)
- [ezdns@ezdns.nl-0.5.4.zip](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns%40ezdns.nl-0.5.4.zip)
- [ezdns-0.5.4-1.fc43.x86_64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-1.fc43.x86_64.rpm)
- [ezdns-daemon-0.5.4-1.fc43.x86_64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-daemon-0.5.4-1.fc43.x86_64.rpm)
- [ezdns-0.5.4-1.fc43.aarch64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-0.5.4-1.fc43.aarch64.rpm)
- [ezdns-daemon-0.5.4-1.fc43.aarch64.rpm](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/ezdns-daemon-0.5.4-1.fc43.aarch64.rpm)

For the technically curious: [PROVENANCE.json](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/PROVENANCE.json) records where each file was built from, and [releases.json](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/releases.json) and [latest.json](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/latest.json) describe this version for scripts and the app itself.

</details>

## Known limits

Better you hear it from us.

- **Mac:** the download can't install or update its own background service yet, so a new Mac needs manual setup until the installer planned for 0.5.5. The service may also stop and restart when too many connections are open at once, so lookups can fail for a few seconds.
- **Windows on ARM:** we built and inspected the installers, but never ran them.
- **Linux on Intel or AMD:** installing, lookups and removing passed on Debian 12 (Desktop and Server) and Fedora 43 (Desktop). So did updating Server from 0.5.3 on Debian 13. On Fedora 43 Server we only checked that it installs and starts. Not tested: Debian 13 Desktop, Ubuntu and Bazzite.
- **Linux on ARM:** Server passed in an emulated Debian 12 (arm64 and armv7). Not tested: Desktop.
- **Android:** only one VPN can run at a time, and ezDNS uses that spot. Not tested: ChromeOS.
- **Everywhere:** apps and browsers with their own built-in DNS may skip ezDNS.

## Before you install or update

1. **Check your download.** Compare it with [SHA256SUMS](https://github.com/NamasteJasutin/ezdns-app/releases/download/v0.5.4/SHA256SUMS): use `Get-FileHash FILE` on Windows, `sha256sum FILE` on Linux or `shasum -a 256 FILE` on a Mac. If the codes differ, don't install it. A match proves the file arrived intact, not who made it.
2. **Expect a warning on a computer.** Those downloads don't carry a verified publisher's signature yet.
3. **Updating?** Install over the version you have. Uninstalling first erases your settings on Android.
4. **Removing it?** Turn protection off first, so your normal DNS comes back, and check that websites still open.

## Guides

- [Android](howto/android.md): setup, profiles and blocking
- [Windows](howto/windows.md): setup and SmartScreen
- [Linux and Server](howto/linux.md): packages, updates and [setting up Server](howto/linux.md#set-up-server)
- [Mac](howto/macos.md): what works so far
- [Licence](LICENSE.md): free to use, not open source
- [Open source inside](OPEN-SOURCE.md): thank you!

Stuck? [Tell us](https://github.com/NamasteJasutin/ezdns-app/issues).
