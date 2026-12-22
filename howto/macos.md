# macOS guide

Short setup guide for Apple Silicon and Intel Macs. Names below match the default **Classic** wording in **Settings → App wording**.

## Install the universal app

Download the universal app ZIP from the [release page](../README.md#choose-your-download) and verify `SHA256SUMS` with `shasum -a 256 FILE`. Both Mac links download the same universal app with Server inside.

**Before you start:** this app needs a background service, and this download can’t install it for you. The app may suggest running `./install.sh`, which is not included in the download. On a new Mac, wait for the Mac installer planned for 0.5.5, unless you can set up a system service yourself with the standalone daemon from the release page. If you already have a working service, it keeps running, but replacing the app does not update it.

Unzip and move **ezDNS.app** to **Applications** (keep one copy there). If upgrading, quit the old app first and use its service removal option if you registered it there.

If the app says its service is unavailable, keep the setup you had. The standalone daemon is meant for people who already manage the service themselves.

## First launch

This build is ad-hoc signed without Apple notarization. After verifying the download, open **System Settings → Privacy & Security** to confirm opening **ezDNS.app**.

Turn on DNS protection on **Home** and check **Coverage** to confirm lookups are protected. Open **Settings → App wording** to switch between **Classic** (the default) and **New**.

## Recovery and removal

Turn protection **Off**, check your network's previous DNS settings in System Settings, and remove the local service using the original installation method before deleting **ezDNS.app**.
