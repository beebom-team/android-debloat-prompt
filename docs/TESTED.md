# What was tested, and where

PROMPT.md keeps its rules short. This file keeps the phone test results behind them, taken from the prompt before it was shortened (the full earlier prompt, with every note in place, is [PROMPT.md at e22fa1b](https://github.com/beebom-team/android-debloat-prompt/blob/e22fa1b/PROMPT.md)).

When a new phone test changes a rule, add its result here under the same heading, and keep only a short tag such as "(tested: OPPO K14)" in PROMPT.md.

## HOW WE WORK

- (Reported on a Samsung Galaxy A33 / One UI 8: a value written as "0, 0" without outer quotes arrived as "0,," and made system_server crash and soft-reboot the phone.
- Tested on vivo V2356 / vOS 7 / Android 16 (App Clone, user 999): a removed app still appeared in plain "pm list packages", while "pm list packages --user 0" was correct.

## PHASE 0: PREFLIGHT (read-only)

- (Tested: adb was not on the PATH but was found at C:\platform-tools\adb.exe.)

## PHASE 1: IDENTIFY THE PHONE (read-only)

- Tested on vivo V2356 / Android 16: "vos", that is vOS 7)
- Disabling stops them running, but frees RAM, not storage." Tested on a Motorola edge 70 fusion / Android 17 (SDK 37): all 67 preinstalled-app uninstalls were refused with "Failure [only root can delete system app for a particular user]", while "pm disable-user --user 0" worked.
- Same on an OPPO K14 5G / ColorOS 17 / Android 17: all 31 preinstalled system apps were refused, the 22 downloaded-type apps (†) uninstalled, and "pm disable-user" worked for 29 of 33.
- Same on a Samsung SM-M476B / One UI 9 / Android 17: all 71 preinstalled system apps were refused the same way, only the 14 downloaded-type apps (†) uninstalled, and "pm disable-user" worked for all 71, which stayed disabled after the restart.

## PHASE 2: INVENTORY, SAFETY NET AND "BEFORE" MEASUREMENTS

- Tested on HyperOS 3 / Android 16: 18 downloaded-type apps were removed, and packages_all went from 434 to 416.
- Tested on realme UI 7 / Android 16: apps in /my_stock/del-app and /my_preload/del-app (Backup & Restore, realme Community, preinstalled games) were deleted completely too, and packages_all went from 446 to 426 over two rounds.
- Tested on OriginOS 6 / Android 16: com.vivo.feedback (/system/custom/app/Feedback) disappeared from "pm list packages -f -u", and packages_all went from 398 to 369 over two rounds.
- Tested on Motorola / Android 17: com.glance.lockscreenM, Gemini, Maps and Chrome were in /data/app but were system apps.
- Tested on Motorola / Android 17: 61 apps were already disabled before the session, including many Group A and Recommended candidates (Taboola, Aura, ironSource, carrier apps and two partner placeholders).
- On some phones df shows /data under another "Mounted on" path (tested on realme UI 7: /storage/emulated/0/Android/obb; on Samsung One UI 9: /data/user/0), and the dm-number changes after a restart.
- Reported on a Samsung Galaxy A33 5G / One UI 8 / Android 16: Link to Windows (com.microsoft.appmanager) used 50-144% CPU all the time, the thermal status was 2, and the big CPU cores were held at 533 MHz.

## PHASE 3: BUILD THE CANDIDATE LIST (read-only) / GROUP A: GLANCE, LOCK-SCREEN FEEDS, ADS AND APP-STORE NAGS (always checked first)

- Tested: the package-name search found nothing, but the phone's Wallpaper services menu showed "Glance on Samsung", and disabling com.samsung.android.dynamiclock removed it.
- Moto Smart Feed (com.motorola.smartfeed) was found on a motorola edge 70 fusion / Android 17 after all the other Motorola ad apps were already off, and the ads were still there.
- Indus Appstore (com.indus.appstore, not in UAD-ng) was preinstalled on phones sold in India; tested on Motorola and Xiaomi.
- Tested: "pm disable-user --user 0 com.motorola.smartfeed" printed "new state: disabled-user", and the "Games" folder and the "Newsfeed" app disappeared from the app drawer right away, with no restart); on Samsung: android.autoinstalls.config.samsung (auto-installs apps at setup), com.aura.oobe.samsung (AppCloud), com.samsung.android.mapsagent and com.samsung.android.app.omcagent (install "recommended" partner apps), com.samsung.android.service.stplatform (sponsored-app installer), com.samsung.android.mfi (Galaxy Widget, shows ads), com.samsung.discover and com.samsung.discover.sep (Discover pane that pushes app installs).
- All UAD-ng Recommended; tested on Samsung One UI 9 / Android 17.
- ColorOS 16 and 17 (OPPO / realme / OnePlus, including OxygenOS 16) note for A3 and A4: "cmd appops set" from ADB can be blocked with "java.lang.SecurityException: uid 2000 does not have android.permission.MANAGE_APP_OPS_MODES" (tested on an OPPO K14 5G / ColorOS 17, and on an OPPO Reno13 5G and a OnePlus Nord 5, both ColorOS 16.0.5 / Android 16).
- If muting an A4 store failed and Google Play Store is installed, offer "disable instead" in the end-of-pass question (tested on OPPO K14: Game Center, com.nearme.gamecenter, disabled with "Success"; App Market refused, see "new state: default" in Phase 5).
- Reported on a vivo 1820 / Android 8.1: restricting Truecaller in A3 stopped its caller-ID banner.
- Tested on Samsung One UI 9 / Android 17: Galaxy Store had SYSTEM_ALERT_WINDOW "allow", and restricting it to "ignore" stuck.
- Tested on realme UI 7 / Android 16: com.heytap.market and com.nearme.gamecenter both refused to uninstall.
- Tested on vivo OriginOS: com.vivo.appstore refused with DELETE_FAILED_USER_RESTRICTED.
- Tested on a vivo T5 / OriginOS 6 / Android 16 with com.vivo.appstore: granted went from true to false, flags showed USER_SET|USER_FIXED, and the POST_NOTIFICATION app-op became "ignore".
- On Android 13 and newer, notifications are a runtime permission, and the system may undo POST_NOTIFICATION right away (tested on HyperOS 3 / Android 16: after "set ... ignore", "get" showed "allow" again).
- Same result on Motorola / Android 17 with com.indus.appstore: POST_NOTIFICATION read back "allow", and both background ops read back "ignore", also after the restart.
- Same on Samsung One UI 9 / Android 17 with Galaxy Store (com.sec.android.app.samsungapps, UAD-ng Expert, neededBy Samsung Pay, so Mute, never uninstall).

## PHASE 3: BUILD THE CANDIDATE LIST (read-only) / GROUP B: OTHER BLOATWARE

- Reported on a vivo 1820 / Funtouch OS 4.5 / Android 8.1: YouTube, Maps, Gmail, Drive and Google Photos were put in Recommended, so "go + all Recommended" would have removed them.
- Tested on HyperOS 3 (Redmi Note 17): a preinstalled Amazon was put in "Probably yours" and stayed on the phone; the owner wanted it removed.
- Tested on a Samsung SM-M476B sold in India: all three were preinstalled downloaded-type apps (in packages_before_downloaded.txt) and uninstalled with "Success".
- Tested on a Samsung SM-M476B sold in India: Paytm was preinstalled downloaded-type and uninstalled with "Success".
- Every preloaded loan, credit and "instant cash" app, from any lender, for example Mi Credit on Xiaomi and FinShell Pay (com.finshell.fin) on OPPO / realme (tested on realme UI 7: uninstalled with "Success").
- Tested on a vivo T5 (V2607) / Android 16, India: Truecaller was preinstalled downloaded-type and was put in "Probably yours"; the owner wanted it removed.
- Tested on HyperOS 3 (Redmi Note 17): all three were preinstalled and were left in "Probably yours"; the owner wanted them removed.
- OPPO / realme / OnePlus (ColorOS), tested on an OPPO K14 5G / ColorOS 17 / Android 17, India:
- Partner preloads seen on that phone, all uninstalled with "Success": Agoda, MakeMyTrip, LinkedIn, ChatGPT, Snapchat, Meesho, Amazon, Facebook, Spotify, PhonePe, FinShell Pay, katanlabs games, com.nebula.arrows, Vita Mahjong, Water Sort, Block Blast, Candy Crush.
- OnePlus (OxygenOS 16, ColorOS-based), tested on a OnePlus Nord 5 / Android 16, India: there is no Lock Screen Magazine.
- SAMSUNG (One UI), tested on SM-M476B / One UI 9 / Android 17:
- VIVO / iQOO (Funtouch OS / OriginOS / vOS), reported on a vivo 1820 / Funtouch OS 4.5 / Android 8.1 (SDK 27), Jio, India:

## PHASE 3: BUILD THE CANDIDATE LIST (read-only) / GROUP C: KEEP, BUT STOP RUNNING IN THE BACKGROUND (optional, never pre-selected)

- Also the fallback in Phase 5 when the phone refuses both uninstalling and disabling an app (tested on vivo V2356 / vOS 7 / Android 16: the two app-ops worked on all 18 apps that refused uninstall, disable and suspend).
- ColorOS / OxygenOS 16 and 17: when the app-ops are refused (see the note above A3), the standby bucket still works and reads back 45, but the Phase 6 restart put almost every app back in its old bucket (tested on a OnePlus Nord 5 / ColorOS 16.0.5 / Android 16).
- Reported on a Samsung Galaxy A33 / One UI 8 / Android 16: "am set-standby-bucket <package> restricted" stopped background alarms, jobs and network for MyJio, Airtel and shopping apps without removing them.

## PHASE 3: BUILD THE CANDIDATE LIST (read-only) / OPTIMIZE (optional, never pre-selected, offered after Groups A-C)

- If it prints "Job cancelled" (tested on an OPPO Reno13 5G / ColorOS 16: three times, because the phone was in use and Android's idle condition was not met), ask me to leave the phone on the charger with the screen off and try once more.
- Reported on a Samsung Galaxy A33 / One UI 8 / Android 16 (Exynos 1280): speed-compiling com.android.systemui, the launcher and the lock-screen / fingerprint packages fixed notification-shade, gesture and lock-screen stutter.
- Tested on vivo V2356 / vOS 7 / Android 16 after bg-dexopt-job: Chrome cold start 1,562 -> 1,296 ms (-17%), YouTube 999 -> 677 ms (-32%).
- Animations: never change animation scales; many phones (tested: vivo) reset them to 1x when Developer options is turned off.

## PHASE 3: BUILD THE CANDIDATE LIST (read-only) / HARD DENYLIST (applies to every group)

- Tested on OPPO K14: com.heytap.mcs looked safe while every HeyTap app was a candidate, but HeyTap Cloud, Quick pairing (com.heytap.accessory) and App Market stayed, and all three list it in "dependencies", so it had to be kept.
- Tested on realme UI 7: com.oplus.mediacontroller (kept) lists com.oplus.statistics.rom and com.coloros.scenemode as dependencies, and com.heytap.cloud, com.heytap.market and com.heytap.accessory all list com.heytap.mcs.
- Reported on a vivo 1820 / Android 8.1: com.volte.config was listed both in Recommended and under "left out for safety".

## PHASE 4: REVIEW. STOP AND WAIT FOR MY APPROVAL.

- Tested on HyperOS 3: all seven were refused.
- Tested on realme UI 7 / Android 16: all four were refused.
- Tested on OriginOS 6 / Android 16, all were refused: com.vivo.appstore, com.vivo.pushservice, com.vivo.assistant, com.vivo.assistantfunction, com.bbk.iqoo.logsystem, com.bbk.cloud, com.vivo.doubleinstance, com.vivo.floatingball, com.vivo.gamewatch, com.vivo.minscreen, com.vivo.SmartKey, com.vivo.vms, com.vivo.vtouch, com.vivo.weather.provider.
- Tested on vivo V2356 / Android 16: com.vivo.cota, com.vivo.pushservice, com.vivo.globalsearch, com.vivo.assistant, com.vivo.weather.provider, the vivo video editor, com.bbk.cloud, the vivo UPnP server, com.vivo.vtouch, com.vivo.gamewatch, com.vivo.floatingball, com.vivo.minscreen, com.android.bbkmusic, com.vivo.hiboard, com.bbk.iqoo.logsystem and the vivo fuel summary refused both "pm uninstall" (DELETE_FAILED_USER_RESTRICTED) and "pm disable-user" ("Cannot disable ... no root permission"); the vivo game cube and ring-clip apps refused disable.
- Tested on Motorola / Android 17: com.ertanto.kompas.official and com.zte.iptvclient.android.idmnc.

## PHASE 5: APPLY CHANGES ONE PACKAGE AT A TIME, ROLLBACK FIRST

- "Failure [DELETE_FAILED_INTERNAL_ERROR]" (seen on OPPO / realme / OnePlus and on vivo / iQOO, for example com.vivo.magazine on OriginOS): the system protects that app from uninstalling.
- On vivo / iQOO, the system blocks that app (tested: com.vivo.appstore).
- "Failure [only root can delete system app for a particular user]" (tested on Motorola / Android 17, for every preinstalled app): the system blocks uninstalling preinstalled apps without root.
- "Failure: package is non-disable" (tested on Motorola / Android 17: com.motorola.paks.notification, com.motorola.ccc.devicemanagement, com.amazon.appmanager): the system protects this app from being uninstalled and marks it as one that cannot be disabled.
- Tested on OPPO K14 / ColorOS 17: com.nearme.instant.platform, com.nearme.instant.card, com.oplus.olc, com.heytap.market.
- Two causes, both harmless: (1) the app was already off (tested on Motorola / Android 17); (2) the phone protects the app from being disabled although it was on (reported on Samsung Galaxy A33 / One UI 8 / Android 16: com.samsung.android.aremoji and com.samsung.android.app.spage).
- "java.lang.SecurityException: Cannot disable <package> no root permission" from pm disable-user, or "Cannot suspend <package>, no root permission" from pm suspend (tested on vivo V2356 / vOS 7 / Android 16): the phone protects the app.
- POST_NOTIFICATION reads back as "allow" on Android 13+, or SYSTEM_ALERT_WINDOW reads back as "default" or "allow" instead of "ignore": the system overrode the change (tested on realme UI 7: com.oplus.themestore read back "allow").
- Tested on OriginOS 6: com.vivo.magazine refused to uninstall but "pm disable-user" worked, and the lock screen then showed a normal wallpaper.
- Tested on Motorola / Android 17: 47 of the refused apps were disabled this way.
- Tested on Samsung One UI 9 / Android 17: all 71 refused apps, including Glance (com.samsung.android.dynamiclock), were disabled this way, and none turned itself back on after the restart.

## PHASE 6: ONE RESTART, THEN VERIFY

- If one turned itself back on (Glance often does: tested twice on Motorola / Android 17 with com.glance.lockscreenM), retry the same disable once now (I already approved it; rollback line first), check again with adb shell pm list packages --user 0 -d <package> after adb shell sleep 30, and tell me the Settings path to switch that feature off by hand (Settings > Lock screen > Glance on Motorola).
- Turning "Hot apps & hot games" off does NOT remove them (tested).
- Tested on an OPPO CPH2869 / ColorOS 17: both tiles ("Apps" and "Games", 8-badge each) were removed this way and did not come back.
- Tested on an OPPO CPH2869 / ColorOS 17 / Android 17 (India, App Market 26.8.60_IN): the after-install ad page came from com.heytap.market (screen com.oplus.exp.installed.rec.core.InstalledRecommendActivity), not from Phone Manager, and the "Security test for apps not from App Market" switch was on by default.
- On vOS 7 the settings screen is not exported, so "am start" fails with a "Permission Denial" / "not exported" error (tested on vivo V2356 / Android 16).
- Tested on a vivo T5 (V2607) / OriginOS 6 / Android 16: after both switches were off, both tiles were gone from the home screen.

## PHASE 7: "AFTER" MEASUREMENTS AND FINAL REPORT

- Tested on realme UI 7: one game disappeared that no command had removed.
- Also name any package that appeared during the session, and do not act on it (tested on an OPPO Reno13 5G: com.daemon.shelper appeared after the restart).
- Tested on Motorola / Android 17: com.glance.lockscreenM was "disabled-user" before the restart and enabled again after it, while the other 46 stayed disabled.
- Tested: the retry worked and Glance stayed off.
- If I deleted files or apps on the phone myself during the session, say that this change includes them, and credit the debloat only with its own removals (tested on a OnePlus Nord 5: Used fell by about 70 GB, mostly because the owner deleted a 60 GB folder by hand).
- On some phones (tested: HyperOS 3 / Android 16, realme UI 7 / Android 16 and Samsung One UI 9 / Android 17), diskstats has no "Package Names", "App Sizes", "App Data Sizes" or "Cache Sizes" lines at all, only partition totals.
- "Used" on /data can even go up a little after a restart (tested on Motorola / Android 17: +20.6 MB).
- Tested on Motorola / Android 17: the main number was 246.1 MB.
- "Free RAM" is often much lower shortly after a restart, because Android has not refilled its caches yet (tested on OPPO K14: 778 MB less free, while Used RAM fell 55 MB).
- Tested on HyperOS 3: a "Games" folder of 10 preinstalled games was uninstalled with "Success", and the empty folder disappeared.

## PHASE 8: ASK IF I WANT TO REMOVE MORE APPS

- Tested on realme UI 7: "Tile Explorer" was com.oakever.tiletrip, "Collect Ball" was com.katanlabs.matchballgame, "Worm family" was com.katanlabs.worm.ioeatemall.
- Tested on OriginOS 6: "Axe Ace" and "EVO" were com.kncbetru.weryu and com.lgzddt.sk.yfv.opcyzl.bitjiz.
- Tested: I named "Feedback" after com.vivo.feedback was already uninstalled.

