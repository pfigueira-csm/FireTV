# Remote Shortcuts

**Downloader code `7340005`** · [aftv.news/7340005](https://aftv.news/7340005) · [Verify the destination](https://aftv.news/7340005+)

Assign your four Fire TV remote app buttons to the apps you use. Each Fire TV keeps its own choices, including the physical button order, across restarts.

**[Download the Android APK](https://raw.githubusercontent.com/pfigueira-csm/FireTV/main/TV.apk)** · Version 3.0 · English · [SHA-256](SHA256SUMS.txt)

<p align="center">
  <a href="screenshots/remote-shortcuts.png">
    <img src="screenshots/remote-shortcuts.png" width="800" alt="Remote Shortcuts on Fire TV, showing the four remote buttons assigned to Stremio, SmartTube Beta, App Library and Kodi">
  </a>
</p>

## Install with Downloader

1. Open **Downloader** on your Android-based Fire TV. Enter **`7340005`** in the URL field and choose **Go**.
2. Select **Install** and then **Open**. If prompted, allow installs from Downloader for this installation.
3. If this Fire TV already has active Remote Shortcuts profiles, your choices carry over. For a first installation, [activate the buttons from an Android phone](#install-and-activate-from-an-android-phone).

If the code does not work, enter this direct APK link in Downloader.

```text
https://github.com/pfigueira-csm/FireTV/raw/main/TV.apk
```

## Install and activate from an Android phone

The same APK works as an installer on your phone. You can start here and skip Downloader entirely.

<img alt="Scan to download Remote Shortcuts for Android" src="QR.png" width="180">

1. Download the APK above on your phone and open it. Connect both devices to the same trusted Wi-Fi network.
2. On the Fire TV, open **Settings → My Fire TV → Developer Options** and enable **ADB Debugging**. If the menu is hidden, open **About**, highlight the device name and press Select seven times. See [Amazon’s ADB guide](https://developer.amazon.com/docs/fire-tv/connecting-adb-to-device).
3. Find the Fire TV IP address under **My Fire TV → About → Network**.
4. Open **Remote Shortcuts** on your phone. Enter that IP address and choose **Install and activate buttons**. Check the address and confirm. Approve the connection on the TV while the phone app is open. Leave **Always allow** unchecked.
5. The installer sends its own APK over the local network, verifies the installed copy, then prepares supported remote profiles. Test the buttons. Turn off ADB debugging when finished.

To display the download QR code on a TV that already has the app, select **Options → Install without a PC**.

## Use the remote

| Action | What to press |
| --- | --- |
| Assign an app | Up or Down to select a button, then OK to choose and save an app |
| Test a shortcut | Play/Pause on the selected row |
| Browse installed apps | Arrow keys, or Fast Forward and Rewind to change pages |
| Match the physical layout | Menu → Set button order. Press top left, top right, bottom left and bottom right, then Save order |
| Identify a key | Menu → Identify button, then press an app key |
| Clear an assignment | Menu → Clear shortcut |

Changing the displayed order keeps the same app on each physical key. An unassigned shortcut opens the app picker the next time it is pressed.

## Compatibility and privacy

- Designed for Android-based Fire OS. Installation and profile setup were checked on Fire OS 6 and 8. Vega OS devices cannot run this APK.
- The Fire TV system controls reserved app buttons. Installing the APK alone cannot activate them on a new TV. A supported remote and a permitted ADB connection are required. The number of prepared profiles does not indicate a physical button test.
- Only launchable apps are listed. Some keys are handled by the TV or its firmware. Android calculator, contacts, calendar and music keys may trigger the same shortcuts.
- The optional accessibility service is for alternative keys on compatible remotes. It checks keys locally, cannot read screen content and does not record typing. The installer leaves this service off.
- Network access is used for installation on the device you specify. The installer generates a temporary ADB key per connection. It does not scan your network or store ADB credentials.
- [Third-party notices](THIRD_PARTY_NOTICES.txt)

