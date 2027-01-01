# Pocket AI downloads

Pocket AI USB uses two signed update channels. Check the installed version in **Tools → Updates & repair** on Windows. Let the app select the package for your drive.

## New drives running 2026.12.29.12

These drives use a separate signing key. The [signed .12 recovery package](https://github.com/ethennorton01/pocket-ai-updates/releases/tag/usb-new-2026.12.29.12) is for a USB already running .12. It cannot upgrade an earlier drive or install Pocket AI on a blank USB.

- For a damaged app file, choose **Quick check** and then **Repair app files** if offered. Exit completely and reopen the same drive. **Full check** also checks the larger files. Keep your drive and contact Pocket AI if a replacement is needed.
- In **Maps → Saved maps**, select a country and region. Download the missing parts, verify the saved files and reopen them offline before traveling. The [map catalog](https://pocketaiusa.com/maps/) also supports manual downloads.
- Save every numbered part of a large personal backup. Keep the parts together, open each one to check it and retain the originals.

## Pocket AI USB

**Existing drives on 2026.12.24.11 and earlier** keep their original update channel. A drive on .11 can report that it is current. Do not select a .12 package on these drives.

Open **Tools → Updates & repair** and choose **Check for updates**. Back up the USB first. Let Pocket AI verify and install each signed update, then restart and check again when prompted.

- Pocket AI USB **2026.12.21.7 and 2026.12.21.8** can install the signed [2026.12.22.9 compatibility update](https://pocketaiusa.com/usb-updates/windows-2026122209.pai). Restart Pocket AI after installing it, then check again for the full 2026.12.24.11 update.
- Pocket AI USB **2026.12.22.9** and **2026.12.22.10** can install **2026.12.24.11** directly. This update fixes a Windows startup error that could require a second launch after updating. The download is about 220 MB and includes the offline guides, Windows and Linux files, and launchers.
- The update keeps license and customer data. It removes an old reference file only when its exact expected size and SHA-256 still match. Edited files cause the update to pause.
- To install a manual update, download only the compatibility package linked above, then choose it in **Tools → Updates & repair**. Do not extract or rename the `.pai` file.

You can also download [seven additional voice styles](https://pocketaiusa.com/usb-updates/pocket-voice-styles.zip). Extract the ZIP, then select a `.paivoice` file in **Settings → Voice styles**. Light is the default model. On a supported PC, **Save Advanced** in AI performance prepares the optional Advanced model. Allow 7.91 GB for the copy.

## Offline maps

Use the [map catalog](https://pocketaiusa.com/maps/) while online. The files cover U.S. states and territories, Washington, D.C., and selected international city areas. Check the coverage and date for the places you plan to visit.

1. Download each `.pmtiles` part for the area. Keep the original files somewhere separate from your USB.
2. Check the file size and SHA-256 against the matching release. In Windows PowerShell, `Get-FileHash -Algorithm SHA256 -LiteralPath '.\Guam.pmtiles'` checks a file in the current folder. Substitute the actual filename.
3. Start Pocket AI USB. Select **Maps → Saved maps → Import offline map**. Check the outline and choose **Save to this drive**. Repeat for each part.
4. Close and reopen Pocket AI without internet. Open each saved part from **Saved maps** and confirm that the map shows your destination. The maps are for viewing. Live routing and turn-by-turn navigation are unavailable.

**Backups on USB 2026.12.24.11** can fail to reopen when the contents exceed 580 MiB. Alaska, California, Florida, New York and Texas each exceed this limit as a complete set. Keep original downloads and export each part separately from personal data. Check every backup by opening its contents before relying on it.

Map downloads are separate from Pocket AI app updates. Map credits and coverage details are included with each release. Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), available under the [Open Database License](https://opendatacommons.org/licenses/odbl/), and [Natural Earth](https://www.naturalearthdata.com/). Basemaps are produced by [Protomaps](https://docs.protomaps.com/basemaps/downloads).