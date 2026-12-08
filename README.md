# CleanYourTV — Sony BRAVIA KD-43X8200E (2017)

A tested debloat list and launcher setup for the Sony BRAVIA **KD-43X8200E** (APAC, 2017), using
[CleanYourTV](https://github.com/Gathin23/cleanyourtv). No root, no cable, nothing uninstalled.

| | |
|---|---|
| TV | Sony BRAVIA KD-43X8200E (2017), APAC |
| Reports as | model `BRAVIA 4K GB`, device `BRAVIA_ATV2`, product `BRAVIA_ATV2_PA` |
| Firmware | `PTT1.190515.001.S54 672201` |
| Android | Android TV 9 (API 28) |
| Result | 26 packages disabled · CleanYourTV 3.6 as Home · two reboots passed |

## What is in this repository

| Path | Contents |
|---|---|
| [`examples/sony-kd-43x8200e/`](examples/sony-kd-43x8200e/) | the tested list (`debloat.txt`), `tv.json`, per-unit notes and `config.json` (dock, app library, Live TV, hidden tiles) |
| [`docs/SETUP-SUMMARY.md`](docs/SETUP-SUMMARY.md) | the end-to-end process: prerequisites, phases, commands, checks, undo |
| [`docs/PR-STEPS.md`](docs/PR-STEPS.md) | how the list was prepared for an upstream PR |
| [`docs/PHONE-APP-ISSUE.md`](docs/PHONE-APP-ISSUE.md) | issue body for the community phone app — [posted as #18548](https://github.com/udhaykumarbala/cleanyourtv-app/issues/18548) |
| [`docs/system-packages.txt`](docs/system-packages.txt) | the 176 system packages read from the TV |

## What was changed

23 packages disabled from the 2017 `BRAVIA_ATV2` set already proven in
[`sony-bravia-4k-gb`](https://github.com/Gathin23/cleanyourtv/tree/main/examples/sony-bravia-4k-gb)
(same build), in two batches:

- Samba TV ACR, Sony Select, Sony Discover/BIVL, stock-home customizer, Watch Next rows, Play partner
  auto-install, retail demo trio, Sony/Qterics agents, bug reporters, Control4 SDDP
- Help, SmartHelp, i-Manual, YouTube Music, Play Movies, Play Games, Backdrop

Kept on purpose: all installed apps (VLC, File Manager, Send Files to TV, Bluetooth scanner,
JioHotstar, Netflix, Prime Video, YouTube), Settings, Chromecast, Google Assistant / phone remote /
remote microphone, screen mirroring, DLNA, USB Media Player and Music, firmware updates.

CleanYourTV 3.6 was installed as Home; the stock launcher was disabled last. The disabled set held
across two reboots, and Home returned on the launcher both times. The dock is YouTube → Netflix →
Prime Video → JioHotstar; the app library is on so every installed app stays reachable.

## Using the list

```bash
git clone https://github.com/Gathin23/cleanyourtv
cd cleanyourtv

# read the TV first, then apply; everything is reversible
TV_HOST=<tv ip> tools/disable.sh examples/sony-kd-43x8200e/debloat.txt
TV_HOST=<tv ip> launcher/build-and-install.sh
TV_HOST=<tv ip> tools/theme.sh examples/sony-kd-43x8200e   # dock / library / Live TV
```

On Windows every script has a `.ps1` twin. Read
[`docs/SETUP-SUMMARY.md`](docs/SETUP-SUMMARY.md) first: it covers Developer options, the backup, the
record that makes undo possible, verification and closing ADB.

Undo is one command (`tools/restore.sh` / `restore.ps1`) while the recovery record exists.

## Safety and privacy

- Disable, never uninstall; no root, no firmware flashing.
- The stock launcher is disabled only after the new one answers Home; Sony's FallbackHome is the net.
- Close network ADB when finished — port 5555 is plaintext.
- **This repository deliberately contains no backups.** The TV's serial number, Android ID, MAC
  addresses, Wi-Fi names, host IPs and account details are not published here, and the user-installed
  app list is only counted in the phone-app issue, never named.

## Credits and licence

The list format, tools and launcher are from [Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv)
(MIT). This repository's additions are released under the MIT licence — see [`LICENSE`](LICENSE).
Not affiliated with Sony or Google; brand names belong to their owners.
