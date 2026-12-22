# Linux guide

Short setup and upgrade guide for Debian, Ubuntu, Fedora and Bazzite. Names below match the default **Classic** wording in **Settings → App wording**.

## Choose Desktop or Server

**Desktop** (Fedora RPMs, Debian/Ubuntu Desktop DEB, or Bazzite bundle) includes the window, tray icon and local daemon; it requires NetworkManager, systemd-resolved, GTK 3 and WebKitGTK 4.1. **Server** (Ubuntu/Debian daemon DEB) serves Tailscale or WireGuard peers on systemd 252+ and glibc 2.36+ without changing the host's own DNS.

## Install on Debian, Ubuntu, or Fedora

Verify `SHA256SUMS` with `sha256sum FILE`. On Debian or Ubuntu, install the DEB with `sudo apt install ./FILE.deb`. On Fedora, install the matching desktop and daemon RPMs together (the RPMs are unsigned). On Bazzite, extract the bundle in Desktop Mode and run `support/linux/install-linux.sh`.

```text
Debian 12 · Desktop · x86_64
$ apt-get -y --no-install-recommends install ./desktop.deb
ezdns 0.5.4-1 installed

Debian 12 · Server · x86_64
$ apt-get -y --no-install-recommends install ./server.deb
ezdns-daemon 0.5.4-1 installed

Fedora 43 · Desktop · x86_64
$ dnf -y install ./desktop.rpm ./server.rpm
ezdns 0.5.4 installed

Fedora 43 · Server · x86_64
$ dnf -y install ./server.rpm
ezdns-daemon 0.5.4 installed
```

## Check status and diagnostics

Run `ezdnsctl status` to see protection and update status. On Linux Server, run `ezdnsctl doctor` to check whether Tailscale DNS settings could send lookups back to this server.

```text
Debian 12 · Desktop · x86_64
$ systemctl is-active ezdnsd.service
active
$ dig +notcp example.com. A
Public A answer verified
$ dig +notcp blocked.example. A
Blocked A answer verified
$ dig +tcp example.com. A
Public A answer verified
$ dig +tcp blocked.example. A
Blocked A answer verified
$ apt-get -y purge ezdns
Package, executable and service removed

Debian 12 · Server · x86_64
$ systemctl is-active ezdns-server.service
active
$ dig +notcp example.com. A
Public A answer verified
$ dig +notcp blocked.example. A
Blocked A answer verified
$ dig +tcp example.com. A
Public A answer verified
$ dig +tcp blocked.example. A
Blocked A answer verified
$ apt-get -y purge ezdns-daemon
Package, executable and service removed

Fedora 43 · Desktop · x86_64
$ systemctl is-active ezdnsd.service
active
$ dig +notcp example.com. A
Public A answer verified
$ dig +notcp blocked.example. A
Blocked A answer verified
$ dig +tcp example.com. A
Public A answer verified
$ dig +tcp blocked.example. A
Blocked A answer verified
$ dnf -y remove --no-autoremove ezdns ezdns-daemon
Package, executable and service removed

Fedora 43 · Server · x86_64
$ systemctl is-active ezdns-server.service
active
DNS answer checks were not run on this guest
$ dnf -y remove --no-autoremove ezdns-daemon
Package, executable and service removed
```

## Upgrade from an earlier release

Quit the window and tray (**Quit tray**) before upgrading Desktop, keep the same installation method and install the new package over the previous one.

```text
Debian 13 · Server · x86_64
$ dpkg -i ./old.deb
ezdns-daemon 0.5.3-1 active
Saved a private listener and one allowed client
$ apt-get -y --no-install-recommends install ./server.deb
ezdns-daemon 0.5.4-1 installed
0.5.4 active with the same listener and allowed client
$ apt-get -y purge ezdns-daemon
Package, executable and service removed
```

## Recovery and removal

Turn protection **Off** and check `resolvectl status` before removing packages. Keep `/var/lib/ezdns` intact if you plan to reinstall.
