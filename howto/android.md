# Android guide

Short setup and daily-use guide for Android 10 and later. Names below match the default **Classic** wording in **Settings → App wording**.

## Install or upgrade

Download the APK for your device from the [release page](../README.md#choose-your-download) and verify `SHA256SUMS`. The release package is `nl.jasutinai.ezdns` and its signer SHA-256 is `c718a6b1ec3e52b7cda9b0b9b9dbd88baf0413404053a4c4b10744c3d3c4483b`.

Most phones and tablets need the arm64 file. The universal APK works on every supported phone but is larger, and the older ZIP simply contains the arm64 APK.

If you already run an earlier 0.5.x release, open the downloaded APK to update in place while keeping your saved settings and activity. If Android prompts you, allow **Install unknown apps** for the app opening the download, then turn that permission off again. Keep 0.4.0, or a copy signed by someone else, installed until you have a verified export of your settings and a compatible way to import it.

## Turn on DNS protection

Open ezDNS, turn on DNS protection on **Home** and approve the local VPN prompt. Open **Coverage** to confirm your device's lookups are protected.

![Android Home screen](../assets/howto/android-home.png)

Android has room for one VPN at a time, and ezDNS uses that spot. If protection stops, check whether another VPN app has taken over.

## Choose a profile

Open **Settings → Profiles** to switch between **Maximum privacy** and **Fastest nearby**, or set rules for individual Wi-Fi networks.

![Android Profiles screen](../assets/howto/android-profiles.png)

## Turn on Blocking

Open **Settings → Blocking** to turn on **Filter lists**, add **Always allow** or **Always block** rules, or enable **Safe Browsing** with a caretaker PIN.

![Android Blocking screen](../assets/howto/android-blocking.png)

## Check for updates

Open **Settings → About** and tap **Check now**, or toggle **Check for updates**. About shows the latest published version even when you already run it.

![Android About screen](../assets/howto/android-about.png)

## Recovery and removal

Use **Pause** to stop protection temporarily. Turn DNS protection **Off** (and disable Always-on VPN if enabled) before uninstalling. Removing the app in Android Settings erases its saved data.
