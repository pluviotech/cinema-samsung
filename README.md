# Cinema for Samsung TV

[**Download Cinema 0.1.53 for Tizen 7.0 or newer (.wgt)**](https://github.com/pluviotech/cinema-samsung/releases/download/v0.1.53/Cinema-Samsung-0.1.53.wgt) · [SHA-256 checksum](https://github.com/pluviotech/cinema-samsung/releases/download/v0.1.53/Cinema-Samsung-0.1.53.wgt.sha256) · [Release notes](https://github.com/pluviotech/cinema-samsung/releases/tag/v0.1.53)

**Sign the download for your own TV before installing.** The widget carries Cinema’s author signature. Samsung Developer Mode also requires a distributor certificate that includes your TV’s device ID (DUID). You’ll need a computer for setup. Afterward, Cinema runs on the TV.

Use your own provider with Cinema Free. Sign in to your Cinema Premium account for automatic setup. For help, email [support@pluvio.tech](mailto:support@pluvio.tech). This download is for the standard Samsung TV app on Tizen 7.0 or later. It does not support the older Tizen 5.0 model group.

## Prepare your TV and computer

1. Install the [Samsung TV SDK](https://developer.samsung.com/smarttv/develop/getting-started/setting-up-sdk/installing-tv-sdk.html) with Samsung certificate support. The commands below use the current Tizen CLI (`tz`) and Smart Development Bridge (`sdb`). Add the SDK’s `tools` and `tools/tizen-core` directories to your PATH.
2. Connect the TV and computer to the same network. Open **Apps** on the TV and enter **12345** using the remote’s number pad. On some versions, open **App Settings** first.
3. Turn on **Developer Mode**, enter the **computer’s IPv4 address** under Host PC IP, and restart the TV. Find the **TV’s IPv4 address** in Network Status → IP Settings.
4. Open Terminal or PowerShell in your download folder. Replace `TV_IP` below with the TV’s address. Check that the TV appears as connected.

```sh
sdb connect TV_IP:26101
sdb devices
```

5. Follow Samsung’s instructions to [connect the TV in the SDK](https://developer.samsung.com/smarttv/develop/tools/additional-tools/vscode/connecting-to-tv-device.html) and [create a Samsung TV certificate profile](https://developer.samsung.com/smarttv/develop/tools/additional-tools/vscode/creating-certificates.html). Select the DUID for this TV. Sign in through Samsung’s certificate tool. Back up your author certificate and password privately for updates.

## Sign and install

Replace `PROFILE_NAME` with your Samsung TV certificate profile and `TV_IP` with your TV’s IP address. Keep the downloaded file and the newly signed file separate.

```sh
tz pack -t wgt -b Cinema-Samsung-0.1.53.wgt -s "PROFILE_NAME" -o Cinema-local.wgt
tz install -e TV_IP:26101 -p Cinema-local.wgt
tz run -e TV_IP:26101 -p CinemaSTB1
```

If the CLI cannot find your profile, add `-p "FULL_PATH_TO_profiles.xml"` to the **pack** command. For a certificate error, check that you selected the correct TV in the distributor certificate and installed `Cinema-local.wgt`.

Open Cinema and follow the sign-in instructions on the TV. Approve the displayed code at [cinemastb.app/device](https://cinemastb.app/device).

## Live TV groups

Open **Settings → Advanced → Live**. Type part of a group name to see matching groups, then select a match to hide or show it. Clear the search to hide the list. Existing visibility choices still apply in Live TV.

## Updates

Open **Settings → About** to check the installed version and build. Before updating, go to **Settings → Account → Sync now**. Reinstalling can clear local data and require signing in again. Download the new WGT, sign it with the same author profile you used last time and install the new local copy. Keep the signed local file private because its distributor certificate includes your device ID.

[All Samsung releases](https://github.com/pluviotech/cinema-samsung/releases) · [Cinema](https://cinemastb.app)
