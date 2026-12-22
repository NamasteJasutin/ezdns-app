# Linux guide

Short setup and upgrade guide for Debian, Ubuntu, Fedora and Bazzite, and for running Server. Names below match the default **Classic** wording in **Settings → App wording**.

## Choose Desktop or Server

**Desktop** (Fedora RPMs, Debian/Ubuntu Desktop DEB, or Bazzite bundle) includes the window, tray icon and local daemon; it requires NetworkManager, systemd-resolved, GTK 3 and WebKitGTK 4.1. **Server** (the server DEB or RPM) serves Tailscale or WireGuard peers on systemd 252+ and glibc 2.36+ without changing the host's own DNS.

## Install on Debian, Ubuntu, or Fedora

Verify `SHA256SUMS` with `sha256sum FILE`. On Debian or Ubuntu, install the DEB with `sudo apt install ./FILE.deb`. On Fedora, install the matching desktop and daemon RPMs together (the RPMs are unsigned). On Bazzite, extract the bundle in Desktop Mode, read the guide inside and run `support/linux/install-linux.sh`. Keep the bundle, because you need it for repairs and removal.

After installing Desktop, sign out and back in, open the app and check **Coverage**.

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

## Set up Server

Server answers DNS for your other devices through a private tunnel, which is how an iPhone or iPad can use ezDNS without an app of its own. It can live on a mini PC, a Raspberry Pi or a rented server, as long as you control it. A new installation starts off, and it can't run next to ezDNS Desktop on the same machine, so stop here if the `ezdnsd` service is active or enabled.

1. Write down the DNS settings your devices use now, so you can always go back. Find the server's own tunnel address and the addresses of the devices you want to allow.
2. As administrator, start `ezdns-server.service` and check that `ezdnsctl server listen list` answers. Allow each device with `ezdnsctl server allow add ADDRESS/32`, or `/128` for IPv6. Your list replaces the default one, so check it with `ezdnsctl server allow list`.
3. Run `ezdnsctl server listen add ADDRESS:53` with the server's own tunnel address, putting an IPv6 address in square brackets. Then run `ezdnsctl on` and check `ezdnsctl status`.
4. From an allowed device, test a lookup over both UDP and TCP before you change anything else. If it fails, stop and run `ezdnsctl doctor` on the server.
5. Set the server's tunnel address as the DNS server in Tailscale or WireGuard. On an iPhone or iPad, install Tailscale and join the same network. Check that normal and private names both work.

**Keep port 53 private to the tunnel.** An open DNS server on the internet gets abused quickly. A Tailscale exit node is optional and only matters if you want your other traffic to go through that machine too.

Want the finer points, such as Tailscale's admin settings, WireGuard and what gets logged? They're in [Server in depth](../docs/SERVER.md).

To pause Server, first switch your devices to another working DNS server, then run `ezdnsctl off`. To remove it, put the old DNS settings back, confirm that lookups work, stop and disable `ezdns-server.service`, and then remove the package.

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

Turn protection **Off** and check `resolvectl status` before removing anything. If you added the GNOME extension or the Steam shortcut, remove those first with the instructions in the bundle. Then use your package manager, or `support/linux/uninstall-linux.sh` if you installed from a bundle. Your settings live in `/var/lib/ezdns`; keep that folder private, and keep it if you plan to reinstall.
