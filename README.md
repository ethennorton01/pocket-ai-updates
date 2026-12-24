# Pocket AI downloads

This repository mirrors Pocket AI's signed USB update feeds and compatibility update. The larger 2026.12.24.11 package is published as a GitHub release asset so existing USB copies can download it after verifying the signed feed.

## Pocket AI USB

Open **Tools → Updates & repair** and choose **Check for updates**. Back up the USB first. Let Pocket AI verify and install each signed update, then restart and check again when prompted.

- Pocket AI USB **2026.12.21.7 and 2026.12.21.8** can install the signed [2026.12.22.9 compatibility update](https://pocketaiusa.com/usb-updates/windows-2026122209.pai). Restart Pocket AI after installing it, then check again for the full 2026.12.24.11 update.
- Pocket AI USB **2026.12.22.9** and **2026.12.22.10** can install **2026.12.24.11** directly. This update fixes a Windows startup error that could require a second launch after updating. The download is about 220 MB and includes the offline guides, Windows and Linux files, and launchers.
- The update keeps license and customer data. It removes an old reference file only when its exact expected size and SHA-256 still match; edited files cause the update to pause.
- To install a manual update, download only the compatibility package linked above, then choose it in **Tools → Updates & repair**. Do not extract or rename the `.pai` file.

You can also download [seven additional voice styles](https://pocketaiusa.com/usb-updates/pocket-voice-styles.zip). Extract the ZIP, then select a `.paivoice` file in **Settings → Voice styles**. Light is the default model. On a supported PC, **Save Advanced** in AI performance prepares the optional Advanced model; allow 7.91 GB for the copy.

## Offline maps

Download a `.pmtiles` map file and its matching SHA-256 checksum while online. Save the map file to your USB. In Pocket AI, select **Maps**, choose **Open a map file**, and select the saved file. Open one map at a time and check the intended area before relying on it offline. You may need to select the map again after reopening Pocket AI.

Map packages add offline map data only; they do not change or update the Pocket AI app. Map credits and coverage details are included with each release. Map data: © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/), and [Natural Earth](https://www.naturalearthdata.com/). Basemaps are produced by [Protomaps](https://docs.protomaps.com/basemaps/downloads).