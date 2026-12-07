# Mobile app issue — udhaykumarbala/cleanyourtv-app

For the community **phone app** (clean the TV from a phone), not the desktop repo.

**Title**

`TV support: Sony KD-43X8200E (BRAVIA_ATV2_PA, Android TV 9)`

**Body — copy everything below this line**

---

### TV brand and model

Sony BRAVIA KD-43X8200E (2017, APAC). The set reports model **BRAVIA 4K GB**, device `BRAVIA_ATV2`, product `BRAVIA_ATV2_PA`.

### Android version and firmware build

Android TV 9 (SDK 28) — `Sony/BRAVIA_ATV2_PA/BRAVIA_ATV2:9/PTT1.190515.001.S54/672201:user/release-keys`

### Home screen the TV came with

Android TV (Leanback): `com.google.android.tvlauncher/.MainActivity`, priority 2; `com.android.tv.settings/.system.FallbackHome` at -1000.

### TV report

```text
none
```

No app report: this set was cleaned from a computer with the upstream repo before the phone app was tried. Everything below comes from adb on the same TV.

### What the app did

No app run yet. What was done on this TV, and what to reproduce in a profile:

- The 23-package 2017 `BRAVIA_ATV2` list from [Gathin23/cleanyourtv `examples/sony-bravia-4k-gb`](https://github.com/Gathin23/cleanyourtv/tree/main/examples/sony-bravia-4k-gb) was applied. The set is the same `S54` build; every name was confirmed against `pm list packages` on this unit. The exact 23 lines are below.
- CleanYourTV launcher 3.6 was installed as Home; `com.google.android.tvlauncher` was disabled by the installer last.
- Two reboots: the disabled set held, Home came back on the launcher, Wi-Fi re-joined on its own, and Inputs, the Action Menu button and Settings still worked.
- Kept on purpose: Chromecast, Google Assistant / phone remote / the remote's microphone, screen mirroring, DLNA, USB Media Player and Music, firmware updates.
- Not installed on this PA firmware: `com.sony.dtv.promos`, `com.google.android.music`, `com.google.android.inputmethod.japanese`.
- Request: add the **PA** product (`BRAVIA_ATV2_PA`) and/or the retail model KD-43X8200E to matching. The existing exact `sony-bravia-4k-gb` profile looks like the same package set. There is already a confirmation for the EU build of this platform (#16837).

### Package list from a computer (only without the app's report)

`pm list packages` reports 182 packages on this set. 176 are system apps, listed below; 7 user-installed apps were counted, not named.

Already disabled at the factory (2):

```text
com.sony.dtv.kenhchonloc
com.sony.dtv.notifybravia
```

Disabled by this cleanup (23):

```text
tv.samba.ssm
com.sony.dtv.sonyselect
com.sony.dtv.discovery
com.sony.dtv.bivlinfo
com.sony.dtv.tvlaunchercustomizer
com.google.android.tvrecommendations
android.autoinstalls.config.sony.bravia
com.sony.dtv.demomode
com.sony.dtv.demosupport
com.sony.dtv.multiscreendemo
com.sony.dtv.da.service
com.qterics.da.product
com.sony.dtv.sonybugreportsys
com.google.android.tv.bugreportsender
com.google.android.feedback
com.sony.dtv.b2b.vendorprotocol
com.sony.dtv.customersupport
com.sony.dtv.smarthelp
com.sony.dtv.imanual
com.google.android.youtube.tvmusic
com.google.android.videos
com.google.android.play.games
com.google.android.backdrop
```

Home launcher disabled by the installer (1): `com.google.android.tvlauncher`.

System apps (176), from `adb shell pm list packages -s`:

```text
com.android.cts.priv.ctsshim
com.sony.dtv.braviasyncmenu
com.uei.quicksetsdk.sony
com.sony.dtv.b2b.noderuntime.normal
com.google.android.ext.services
com.google.android.apps.mediashell
com.google.android.katniss
com.sony.dtv.hddmgr
com.sony.dtv.HomeTheatreControl
com.android.providers.calendar
com.android.tv.settings
com.sony.dtv.tvinput.provider
com.sony.dtv.sonybugreportsys
com.android.providers.media
com.sony.dtv.demosupport
com.google.android.onetimeinitializer
com.google.android.ext.shared
com.sony.dtv.irblaster
com.sony.dtv.audiooutput
com.sony.dtv.braviasyncservice
com.sony.dtv.braviasyncsetting
com.sony.dtv.timers
com.sonyericsson.dlna
com.sony.dtv.heatcontrol
com.android.externalstorage
com.sony.dtv.sonysystemservice
com.sony.dtv.tvlaunchercustomizer.overlay.apporder
com.android.htmlviewer
com.sony.dtv.tvinput.tuner
com.android.companiondevicemanager
com.sony.dtv.uinputservice
android.autoinstalls.config.sony.bravia
com.sony.dtv.common.base.AccessibilityText
com.android.providers.downloads
com.android.providers.tv
com.sony.dtv.rcplayer
com.google.android.backdrop
com.sony.dtv.usbmsgservice
com.qterics.da.product
com.sony.dtv.tvdotactiondevicecontrol
com.mediatek.agent
com.google.android.tungsten.setupwraith
com.sony.dtv.osdplanevisibilitymanager
com.sony.dtv.imanual
com.sony.dtv.b2b.rs232csupport
com.sony.dtv.preinappfiltering
com.sony.dtv.tvpositionscreen
com.sony.dtv.tvxlauncher.programguide
com.sony.dtv.rcplayer.service
com.android.defcontainer
com.sony.dtv.browser.webappruntime
com.android.vending
com.android.pacprocessor
com.sony.dtv.QuickSetupCustomizer
com.sony.dtv.broadcasttimezonereceiver
com.android.certinstaller
com.google.android.marvin.talkback
android
com.sony.dtv.networkapp.wifidirect
com.google.android.speech.pumpkin
com.sony.dtv.servicemode
com.sony.dtv.osat.music
com.android.backupconfirm
com.sony.dtv.panelsettings
com.vewd.core.integration.dia
com.sony.dtv.webapi.core
com.sony.dtv.reminderservice
com.sony.dtv.browser.webappservice
com.sony.dtv.handlingirblaster
com.sony.dtv.interactivetvutil.output
com.android.statementservice
com.sony.dtv.systemupdate
com.sony.dtv.hbbtvlauncher
com.sony.dtv.remotepairing
com.sony.dtv.tvsettingsbroadcast
com.android.settings.intelligence
com.sony.dtv.remoteaccess
com.sony.dtv.customersupport
com.sony.huey.dlna.renderersettings
com.sony.dtv.b2b.vendorprotocol
com.sony.dtv.privacypolicy
com.amazon.amazonvideo.livingroom
com.android.providers.settings
com.android.sharedstoragebackup
com.sony.dtv.smartmediaapp
com.android.printspooler
com.android.dreams.basic
com.sony.dtv.videoframeserver
com.sony.dtv.seconddispsetting
com.android.se
com.android.inputdevices
com.sony.dtv.multiscreendemo
com.sony.dtv.rcpowerkey
com.sony.dtv.kenhchonloc
com.sony.dtv.b2b.hotelmode
com.google.android.tvrecommendations
com.sony.dtv.ime.chww
com.sony.dtv.imeproxy
com.google.android.tvlauncher
com.google.android.webview
com.sony.dtv.countrysetting
com.sony.dtv.softwarelicense
com.google.android.syncadapters.contacts
com.sony.dtv.quicksetup
com.android.keychain
com.google.android.youtube.tvmusic
com.google.android.packageinstaller
com.sony.dtv.configsettings
com.google.android.gms
com.google.android.gsf
com.google.android.tts
com.google.android.partnersetup
com.google.android.videos
com.sony.dtv.sonyloglevelsettingsys
com.sony.dtv.sonyloglevelsettingvnd
com.sony.dtv.browser.ceb
com.sony.dtv.irbservice
com.sony.dtv.dialservice
com.sony.dtv.sonyselect
com.android.proxyhandler
com.google.android.feedback
com.sony.dtv.b2b.frameworkextension
com.google.android.syncadapters.calendar
com.sony.dtv.b2b.prosettings
com.sony.dtv.b2b.importexport
com.sony.dtv.b2b.noderuntime.privilege
com.sony.dtv.smarthelp
com.vewd.core.service
com.google.android.tv.bugreportsender
tv.samba.ssm
mtktvapi.agent
com.sony.dtv.smarthomesettings
com.sony.dtv.tuningconfirmation_dvbt
com.sony.dtv.homenetwork
screnmirroring.com
com.google.android.leanbacklauncher
com.google.android.backuptransport
com.sony.dtv.notifybravia
com.sony.dtv.browser.webappruntimeextension
com.sony.dtv.settingsprovider
com.sony.dtv.interactivetvutil
com.mediatek.dmagent
com.sony.dtv.sonyselect.overlay
com.google.android.sss.authbridge
com.android.cts.ctsshim
com.sony.dtv.tvxlauncher.titlelist
com.mediatek.network
com.google.android.youtube.tv
com.android.vpndialogs
com.google.android.tv.frameworkpackagestubs
com.android.shell
com.sony.dtv.tvinput.external
com.android.wallpaperbackup
com.sony.dtv.remotecontrolsettings
com.android.providers.userdictionary
com.sony.dtv.scrums.action
com.sony.dtv.demomode
com.sony.dtv.serviceinformation
com.sony.dtv.da.service
com.google.android.tv.remote.service
com.android.location.fused
com.android.systemui
com.sony.dtv.b2b.webappruntimedrm
com.sony.dtv.tvx
com.sony.dtv.networksettings
com.google.android.play.games
com.netflix.ninja
com.sony.dtv.bivlinfo
com.android.bluetooth
com.android.providers.contacts
com.sony.dtv.tvlaunchercustomizer
com.android.captiveportallogin
com.sony.dtv.discovery
com.sony.dtv.provider.modelvariation
com.google.android.inputmethod.latin
com.sony.huey.dlna.module
```

### Testing

- [x] I can try a list on this TV and live with it for a few days.

---

### Notes for you (not part of the issue)

- Post it at https://github.com/udhaykumarbala/cleanyourtv-app/issues/new?template=tv_support.yml and paste the title and body; the template also asks the four input fields, which are the first three sections above.
- Do not add your serial number, IP address, Wi-Fi name or account email. The list above contains none of them, and your own installed apps are only counted, not named.
- The separate upstream list PR for Gathin23/cleanyourtv is already prepared in `cleanyourtv/examples/sony-kd-43x8200e/`.
