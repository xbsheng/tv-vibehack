# TCL QM6K Pro (G08, Google TV 14), and a QM7 unit on the same board

TCL QM6K Pro, 2025, US: device `G08`, model "Smart TV Pro", MediaTek `tcl9618`, firmware
`UTT2.250416.001 AU16`, Google TV 14. The same `G08` board also ships with the `AU14` build (`#23`), and a
QM7 (2024) owner's lived-with list for one 75QM751G on that build is folded in below. The folder's row is
[tv.json](tv.json); the list is [debloat.txt](debloat.txt).

| File | What it is |
|---|---|
| `debloat.txt` | The 25 packages that were disabled, grouped and commented |
| `config.json` | The Settings gear (83) and the YouTube button (190); push it with `tools/theme.sh` |

```bash
TV_HOST=<tv ip> tools/disable.sh examples/tcl-qm6k-google-tv/debloat.txt
TV_HOST=<tv ip> tools/restore.sh examples/tcl-qm6k-google-tv/debloat.txt com.google.android.apps.tv.launcherx
```

The traps this firmware carries - `setupwraith` claiming Home while it owns the saved Wi-Fi, and the Cast
receiver that keeps running after it has stopped advertising - are in the list header and in the
[QM7 note](../../docs/devices/tcl-75qm751g-qm7.md).

## Second unit: a 75QM751G (QM7, 2024, US) on the AU14 build

A TCL 75QM751G reported the same `G08` board and the same `AU14` build, with `ro.product.model` reading
`Smart TV Pro`. One owner applied a list of his own to it on 7 November 2026 and lived with it since:
after the reboot everything stayed disabled, Wi-Fi came back on its own and Home was the installed
launcher. On the real remote he checked Home, HDMI, the Input button (the stock menu), the Settings gear
(83) and the Netflix, YouTube, Prime Video and Apple TV buttons. This is his report - sent as #5169, closed
unmerged, and folded in here as the maintainer asked - not a run of ours.

`com.tcl.autopair` (Bluetooth remote pairing) and `com.tcl.suspension` (the input/source menu) are kept on
by choice; with `suspension` on, the remote's Input button works on its own. His `config.json` maps the
gear (83), the TV button (`4001:com.tcl.tv/com.tcl.player.TVActivity`), Netflix (4062), YouTube (190),
Prime Video (4099) and Apple TV (4160), and hides `com.tcl.tv` from the app grid.

### What his list differs from `debloat.txt` by

Thirteen packages his list disables that this folder's list does not:

| Package | On his list |
|---|---|
| `com.tcl.dashboard` | retail/showroom group; `debloat.txt` keeps it |
| `com.tcl.android.webview` | commented out in `debloat.txt` as reported safe on AU14 (#23) |
| `com.tcl.useragreement` | `debloat.txt` keeps it |
| `com.tcl.t_solo` | the "listen alone" Bluetooth pairing helper; commented out in `debloat.txt` (#23) |
| `com.google.android.partnersetup` | partner attribution; commented out in `debloat.txt` (#23) |
| `com.google.android.onetimeinitializer` | commented out in `debloat.txt` (#23) |
| `com.google.android.syncadapters.calendar` | commented out in `debloat.txt` (#23) |
| `com.google.android.apps.mediashell` | the Cast receiver; optional in `debloat.txt` |
| `com.android.adservices.api` | Android 14 ad services |
| `com.android.federatedcompute.services` | Android 14 ad/ML services |
| `com.android.ondevicepersonalization.services` | Android 14 ad services |
| `com.android.printspooler` | print spooler |
| `com.google.android.videos` | Play Movies |

Eight packages `debloat.txt` disables that his list leaves alone: `com.tcl.ttvs` (not named in his notes;
his header says firmware updates were kept), `com.tcl.usercenter` (in his kept list as plausible everyday
use), `com.tcl.ui_mediaCenter`, `com.tcl.channelplus`,
`android.autoinstalls.config.google.gtvpai` and `com.google.android.youtube.tvmusic` (not mentioned in his
notes), `com.tcl.repairguide` (not installed on that preload) and `com.tcl.browser` (already disabled on
that firmware before he started).
