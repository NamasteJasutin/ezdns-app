# Windows guide

Short setup and daily-use guide for Windows 10 and Windows 11. Names below match the default **Classic** wording in **Settings → App wording**.

## Choose Desktop or Server

Choose one installer per computer. **Desktop** gives you the tray icon, the four main screens (**Home**, **Activity**, **Coverage** and **Settings**) and a DNS recovery service; it needs Microsoft Edge WebView2 Runtime (already included on Windows 11). **Server** runs without a window for Tailscale or WireGuard peers and leaves Windows' own DNS alone. Both start **Off**. Before you turn Server on, set the allowed devices and listening addresses with `ezdnsctl`, as in steps 2 and 3 of [setting up Server](linux.md#set-up-server).

## Verify and run the installer

Check the download hash against `SHA256SUMS` in PowerShell with `Get-FileHash -Algorithm SHA256 FILE` before running setup.

Windows installers are unsigned for now, so Microsoft Defender SmartScreen may show a warning. After checking the download, choose **More info → Run anyway** and approve the administrator prompt.

![Windows installer](../assets/howto/windows-install.png)

## First launch and tray

Sign out and back in once after setup so your account picks up `ezDNS Control` group membership, then open **ezDNS — Easy Internet Booster** from Start.

Closing the window hides it and leaves the app running. Choose **Quit tray and window** from the tray menu to close both while leaving the service running, or turn protection **Off** first to restore Windows DNS.

![Windows Desktop app](../assets/howto/windows-app.png)

## Upgrade and uninstall

Quit the tray before upgrading and run the installer for the same edition. To remove either edition, turn protection **Off** first, then open **Settings → Apps → Installed apps** and uninstall ezDNS.

![Windows uninstall](../assets/howto/windows-uninstall.png)
