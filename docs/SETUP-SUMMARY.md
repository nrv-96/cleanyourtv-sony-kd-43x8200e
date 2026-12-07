# Setup summary — Sony KD-43X8200E

A condensed, repeatable version of the job done on 6 December 2026. Tools and the launcher come from
[Gathin23/cleanyourtv](https://github.com/Gathin23/cleanyourtv); this page records what was run and
what to check.

## Prerequisites

- TV powered on, **original remote** for the final button checks.
- Windows PC on the same network, with:
  - Python 3.12 (`python -m venv`), Git, PowerShell 5.1+
  - Android SDK `platform-tools`, `platforms;android-34`, `build-tools;34.0.0`; JDK 17
  - `adb` on PATH; `JAVA_HOME` set (Android Studio's JDK is fine)
  - Internet for the first Gradle build (Gradle 8.9 ≈ 136 MB + AndroidX)
- TV: `Settings → Device Preferences → About` → OK on **Build** 7 times → back →
  **Developer options → ADB debugging ON**. Note the IP under `Network & Internet → Network status`.
- **Nothing in the USB ports.** Wi-Fi only is fine; on a phone hotspot the TV's address can change.
- Decisions: which streaming apps, Chromecast, mirroring, DLNA, USB media, voice remote and firmware
  updates to keep. On this set all were kept; YouTube Music, Play Movies and Play Games were removed.

## 1. Connect and back up (read-only)

```powershell
git clone https://github.com/Gathin23/cleanyourtv
cd cleanyourtv
python -m venv tools\venv
tools\venv\Scripts\python.exe -m pip install -r tools\requirements.txt

adb connect <tv ip>:5555
adb devices -l                       # must say "device", not "unauthorized"
tools\venv\Scripts\python.exe -I tools\tv.py --probe
```

Save a snapshot before changing anything: full package list, enabled/disabled lists, `getprop`, all
three settings tables, HOME resolver, `dumpsys wifi`, storage and the package dump. The repo's
`tools/disable.sh`/`disable.ps1` also writes a **recovery record** before its first change; that record
is what makes a full undo possible (Home and animation scales included). Keep both.

## 2. Debloat in two batches

Use one list path for both batches so the record stays single. Batch 1: the 16 telemetry/ad/content
lines. Batch 2: the 7 preloads (Help, SmartHelp, i-Manual, YouTube Music, Play Movies, Play Games,
Backdrop). The exact lines are in
[`examples/sony-kd-43x8200e/debloat.txt`](../examples/sony-kd-43x8200e/debloat.txt).

```powershell
$env:TV_HOST = "<tv ip>"
powershell -ExecutionPolicy Bypass -File tools\disable.ps1 -TvHost <tv ip> examples\sony-kd-43x8200e\debloat.txt
tools\venv\Scripts\python.exe -I tools\tv.py --screenshot shots\01.png
```

Stop after each batch, take a screenshot, and check `pm list packages -d --user 0`. Expected: 18 after
batch 1 (16 + 2 factory-disabled), 25 after batch 2.

## 3. Persist and reboot

```powershell
adb -s <tv ip>:5555 shell sync
Start-Sleep -Seconds 15
adb -s <tv ip>:5555 reboot
```

After ~90 s, reconnect and confirm the same disabled set and
`com.google.android.tvlauncher/.MainActivity` as HOME.

## 4. Launcher

```powershell
powershell -ExecutionPolicy Bypass -File launcher\build-and-install.ps1 -TvHost <tv ip>
powershell -ExecutionPolicy Bypass -File tools\theme.ps1 -TvHost <tv ip> examples\sony-kd-43x8200e
```

The installer builds the APK, installs it, starts it once, disables the stock launcher **last**, sets
Home, reads it back, and rolls back if Home is not the new launcher. The `theme.ps1` line applies the
dock, app library, Live TV package and hidden tiles from `config.json`.

Gates: `dumpsys window | grep mCurrentFocus` → `com.gathin.tvhome`; stock launcher disabled (26 total);
screenshot shows YouTube first in the dock.

## 5. Checks on the TV

- **Down** from the dock → grid; last tile is the **library pill** → every installed app listed; open
  VLC.
- **Inputs**: HDMI 1–4, Video 1/2, Live TV.
- **YouTube** plays; Back returns.
- **Settings** opens; hold OK gives Reorder apps / Edit dock.
- Remote **Action Menu**, Input, YouTube, Netflix, mic.
- Reboot → new Home returns.

## 6. Close ADB

`Developer options → ADB debugging OFF` → **Revoke USB debugging authorisations** → reboot.

```powershell
adb kill-server
tools\venv\Scripts\python.exe -I tools\adb-closed.py <tv ip>
```

Exit `0` = port closed. Reopen with the same toggle if you need to run anything again.

## Undo

While the recovery record exists:

```powershell
powershell -ExecutionPolicy Bypass -File tools\restore.ps1 -TvHost <tv ip> examples\sony-kd-43x8200e\debloat.txt
```

It re-enables only what was on before, leaves the factory-disabled packages off, restores Home to
`com.google.android.tvlauncher` and the animation scales. The launcher stays installed; remove it from
the TV's Settings → Apps for full stock. Without a record the script enables every listed package and
resets the scales to 1.0.

## Notes for this model

- Stock HOME priority is 2; FallbackHome (`com.android.tv.settings`) is at −1000, so a failed launcher
  lands in Sony settings, not a boot loop.
- `com.sony.dtv.tvx` plays every HDMI input and Live TV — never disable it.
- `com.sony.dtv.smarthomesettings` holds `TV_INPUT_HARDWARE` as a false positive; the tools skip it.
- `com.sony.dtv.promos` does not exist on PA firmware and is kept commented in the list.
- Screenshots are 1920×1080 and blank while HDMI/Live TV is on screen — press Home first.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `unauthorized` | accept the prompt on the TV; `adb kill-server`, reconnect |
| `cannot connect` | wrong IP / TV off / ADB debugging off |
| venv missing | `python -m venv tools\venv` + pip install |
| all packages refused (`SecurityException`) | firmware does not allow `pm disable-user` — stop |
| Home goes to Sony settings | stock launcher still on; re-run the installer, then `pm enable com.google.android.tvlauncher` |
| library pill missing | push `config.json` with `theme.ps1`; the pill is after the last row |
| Gradle download timeout | retry; verify the distribution sha256 |
| port 5555 still open | reboot after turning ADB debugging off; re-run `adb-closed.py` |

## Privacy

The TV's serial, Android ID, MAC addresses, Wi-Fi names, host IPs, account details and user-installed
app list are **not** part of this repository. Only system package names (in the phone-app issue) and
the debloat list are published.
