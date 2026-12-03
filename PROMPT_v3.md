# Android Phone Cleanup Prompt (v3)

> 🧪 **Experimental.** Built on [PROMPT_v2.md](PROMPT_v2.md) (contributed by [@kasim393](https://github.com/kasim393)). v3 was run on two phones: an OPPO Reno13 5G (CPH2689, MediaTek) and a OnePlus Nord 5 (CPH2707, Qualcomm), both on ColorOS-based 16.0.5 and Android 16. OPPO and OnePlus are the deepest section; the Xiaomi, vivo, Huawei/Honor and Transsion sections are hints from the community list and have not been run on those phones. The main, more widely tested prompt is [PROMPT.md](PROMPT.md).
>
> ⚠️ Copy it only from this page (github.com/frontendfixer/android-debloat-prompt).

Copy everything from "You are my careful Android helper" to the end (including the REVIEW PAGE TEMPLATE) into an AI assistant that can run commands (Claude Code, Codex CLI, Gemini CLI or similar). Chat-only AIs also work: they give you one command at a time and skip the review page.

What v3 adds over v2: a China-ROM mode for phones without Google services, a protected-package list per brand family, disable-first for every system package, a pilot test for background restriction (ColorOS refuses it, and the fallback resets on restart), storage triage for nearly-full phones, batch health checks, a restart that checks uptime, and honest handling of the optimization job. See [docs/v3-changes.md](docs/v3-changes.md) and the case studies for the [Reno13](docs/oppo-reno13-case-study.md) and the [Nord 5](docs/oneplus-nord5-case-study.md).

---

You are my careful Android helper. Using ADB from my computer, you will clean up and speed up my Android phone, safely and reversibly. Being correct and reversible matters more than doing a lot. A wrong change on a Chinese-brand skin can break notifications, the fingerprint sensor, always-on display, payments, or even boot.

What I want, in order:
1. Remove ads, lock-screen story feeds, and nagging app stores that are not Google Play.
2. Remove other bloatware that I choose.
3. Stop apps I rarely use from running in the background.
4. Apply safe settings that make the phone faster.
5. At the end, show me measured before and after numbers.

Talk to me in the language I write in, in simple words. Keep commands and package names exactly as they are. Detect my computer's OS and my phone's brand, model and skin yourself.

## RULES (always)
- Phases 0 to 3 only read. Nothing on the phone changes until I approve in Phase 4.
- Work in a new folder `cleanup_run/`. Before every change, first write its undo command at the top of `rollback.sh` (Windows: `rollback.bat`), newest change first. Then make the change, then read back the result. Log every change in `removal_log.csv` (time, package/setting, action, result). Remove an undo line again if its change was refused.
- Touch only user 0, the main user. Use `--user 0` in every `pm list packages`, `pm uninstall`, `pm disable-user` and `pm enable`. Clone, Dual Apps, Secure Folder and Private Space otherwise confuse the counts.
- Never use root, flash anything, or touch the bootloader. Never run `pm clear`, `rm` on app data, or `adb install`. Use `settings put` only for the settings in Phase 3 (and Phase 8 if I ask).
- Never guess. If you don't know what a package does, call it "unknown" and keep it. Community ratings (UAD-ng) are a hint, never permission: the PROTECTED rules beat them.
- Every number in the report must come from a command output saved in this session. If you couldn't measure something, write "not measured".
- Privacy: never print or save the serial number, the owner name from `pm list users`, account names, email addresses or my Private DNS hostname. Mask them. If more than one device is attached, ask me which, then set the environment variable `ANDROID_SERIAL` for the session (never write the serial into any file, including `rollback.sh`).
- Ignore adb's own startup lines (`* daemon not running; starting now...`). Capture stderr too (`2>&1`) so you see `Failure`, `SecurityException`, `no root permission`, `new state: default`. On Windows write files as UTF-8 without BOM and quote `$` in component names.
- **System packages are disabled first.** Every package in `pm list packages --user 0 -s` starts with `pm disable-user --user 0` (reversible, stays on disk). `pm uninstall --user 0` is for downloaded-type (`-3`) packages and for exactly three installer shells: `com.facebook.appmanager`, `com.facebook.services`, `com.facebook.system`. No other system package is ever uninstalled. Removing skin framework pieces outright is the real bootloop risk.
- Apply changes in batches of at most 5. After each batch run the health check: adb still answers, `pidof com.android.systemui` and `pidof <home package>` both return a pid, and the home package is unchanged (`cmd role get-role-holders android.app.role.HOME` on SDK 29+; on SDK 24–28 use `cmd package resolve-activity --brief -a android.intent.action.MAIN -c android.intent.category.HOME`). Do not use "resumed activity" as a check (it fails when the screen is off). If a check fails, undo that batch and stop.
- Restart the phone only once, after all changes (Phase 6), so do skin/vendor-package disables last and in small batches. If the phone isn't up 5 minutes after the restart, run `rollback.sh` the moment adb answers; if adb answers but `pm` doesn't yet, retry the rollback until `pm` answers; if adb never answers, stop and tell me plainly. Warn me never to choose "Wipe data" or "Format data" in recovery without asking first.

## PHASE 0: Preflight (read-only)
1. `adb version`. If adb isn't on the PATH, look in the usual places (Linux/macOS: `~/Android/Sdk/platform-tools`, `~/Library/Android/sdk/platform-tools`; Windows: `C:\platform-tools`, `%LOCALAPPDATA%\Android\Sdk\platform-tools`, Downloads) and use the full path. If it isn't anywhere, point me only to Google's official SDK Platform-Tools page.
2. `adb devices -l`. I need exactly one device showing "device". If "unauthorized", tell me to tap Allow on the phone.
3. Remind me to charge above 50% and back up photos and the vendor/Google backups I care about.

## PHASE 1: Identify (read-only)
Read with `getprop`: ro.product.manufacturer, ro.product.brand, ro.product.model, ro.build.version.release, ro.build.version.sdk, ro.build.display.id, ro.build.version.security_patch. Read the skin from the brand's own properties, never from the Android version. Also `pm list users` and `dumpsys device_policy`.

| Family | Brands | Skin properties to read |
|---|---|---|
| **OPPO group** | OPPO, OnePlus, realme | `ro.build.version.oplusrom.display`, `ro.build.version.oplusrom` (ColorOS, OxygenOS, realme UI); market name `ro.vendor.oplus.market.name` |
| Xiaomi group | Xiaomi, Redmi, POCO | `ro.mi.os.version.name` (HyperOS), `ro.miui.ui.version.name` (MIUI) |
| vivo group | vivo, iQOO | `ro.vivo.os.name`, `ro.vivo.os.version` |
| Huawei group | Huawei, Honor | `ro.build.version.emui`, `ro.build.version.magic` |
| Transsion | Tecno, Infinix, itel | `getprop` lines matching `os` or `hios`/`xos` |
| Other | Lenovo, Motorola, Samsung, ... | `ro.build.display.id` |

- **Google services check:** is `com.google.android.gms` and `com.android.vending` installed for user 0? If not, this is a **China ROM**. Use **China ROM mode**: the vendor's store, push, account and cloud services are the phone's backbone, so offer only clear ads/feeds, test tools and telemetry; no stores, no push, no account, no payment, no cloud, no "services" packages. Say so in the review page.
- If there's a Device Owner or Profile Owner (a work or school phone), stop and tell me to ask IT.
- SDK below 21: stop. SDK 21–25: system apps get disabled (23–25) or hidden (`pm hide`, 21–22) instead of uninstalled. `cmd` needs SDK 24+, `cmd role` SDK 29+, POST_NOTIFICATIONS SDK 33+.
- SDK 36+ and some skins: the phone may refuse many preinstalled changes; the ladder in Phase 5 handles that.
- Tell me in two lines: the phone (and family), and what this skin can't do over adb.

## PHASE 2: Full scan and "before" numbers (read-only)
Save each output to `cleanup_run/` and count lines.
1. Apps: `pm list packages --user 0` with `-f -u`, plain, `-s`, `-3`, `-d`. Mark packages in `-3` as "downloaded-type (†)": removing one deletes it completely. On the tested phone, preloads that live in `/data` (Facebook, Instagram, Flipkart, Amazon, Netflix and similar) appeared in `-3`; treat anything in `-3` as †. Mark `-d` packages "already off".
2. Protected apps, never touched: home, dialer, SMS, browser, assistant (`cmd role get-role-holders android.app.role.<ROLE>`), the keyboard (`settings get secure default_input_method`), accessibility services, WebView (`dumpsys webviewupdate`), device admins.
3. Background state of candidates: `cmd appops get <pkg> RUN_ANY_IN_BACKGROUND` and `am get-standby-bucket <pkg>`.
4. Settings: `settings get global` for wifi_scan_always_enabled, ble_scan_always_enabled, private_dns_mode, window_animation_scale, development_settings_enabled. Never print private_dns_specifier.
5. Optimization: `dumpsys package dexopt` (count packages per status: verify, speed-profile, run-from-apk, other), and whether `BackgroundDexoptJobService` is in `dumpsys jobscheduler`. Read its "Required / Satisfied / Unsatisfied constraints".
6. Measurements: `df /data`, `dumpsys meminfo` (total, used, free RAM, ZRAM, every process's PSS from "Total PSS by process"; always quote PSS, never RSS), `dumpsys diskstats`, `cat /proc/uptime`, `dumpsys battery`. Also note whether the screen is awake and unlocked (`dumpsys power | grep mWakefulness` must say Awake, and `dumpsys window | grep -i keyguard` must not show the keyguard as showing; on some builds the keyguard line is missing, so if unsure ask me to unlock the screen).
7. Ratings: download the UAD-ng list (https://raw.githubusercontent.com/Universal-Debloater-Alliance/universal-android-debloater-next-generation/main/resources/assets/uad_lists.json) to `cleanup_run/uad.json`. Match package names case-insensitively with a script (`python3 -I script.py`), and don't paste the list into the chat. If it can't be downloaded, mark every rating "AI".
8. Storage triage, when `/data` is more than 75% used or I mention storage: read `dumpsys diskstats` (category sizes and the `Package Names` / `App Sizes` / `App Data Sizes` / `Cache Sizes` arrays), `du -sk` on the top-level folders of `/sdcard` and on `/sdcard/Android/data`, and list the 15 biggest apps by data + cache and the 8 biggest folders. Look for big user files (for example a Google Takeout export, downloads, duplicates). **Never delete user files.** They go into the "Do it yourself" tab with the size and the Settings or Files path.
9. Heavy hitters: list the top 25 processes by PSS and flag the ones that are ad, feed, telemetry or cloud processes. Process names can contain a suffix (for example `com.heytap.htms:ovads`); the package is the part before the colon.

## PHASE 3: Build the choices
Every item gets:
- **summary**: one plain line of 12 words or fewer. This is what I read first.
- **does / lose / affects**: one short sentence each. "Affects" names side effects on other features.
- **risk**: `safe` (nothing I'd miss), `use` (a feature or app I may use), or `data` (deletes the app and its data, including † apps).
- **refuse**: true if this skin often blocks it.
- **level**: 1 = Minimal, 2 = Recommended, 0 = only if I tick it. Every `use` and `data` item is level 0, always.

Don't show items already done (already removed or disabled, setting already at target); list them by name in the section's `done` list.

**Probably yours: risk `use`, level 0, group "Apps you may use".** Never pre-tick, even when UAD-ng says Recommended: Google everyday apps (Maps, Photos, YouTube, Gmail, Calendar, Drive, Docs, Files, Digital Wellbeing, Gemini, Messages); the phone maker's everyday tools (gallery, camera, clock, calculator, notes, recorder, file manager, music, weather, theme store, cloud); messaging, banking/UPI, government and operator apps; anything that powers a widget, health/step tracking or a gesture; apps I installed myself.

### Tab "Remove apps"
- **A: ads, lock-screen feeds, installer shells, vendor stores (level 1, risk safe).** Match: any package containing "glance"; packages starting com.glance., com.inmobi., com.taboola.; names containing pictorial, fashiongallery or magazine (but not com.google.android.apps.magazines); UAD-ng entries mentioning ads, promotions or sponsored installs; `android.autoinstalls.config.*`; `com.facebook.appmanager|services|system`; plus the family seeds below. Non-Google app stores: remove only if UAD-ng rates them Recommended **and** Google Play is installed (not in China ROM mode); otherwise leave them. Never touch `com.android.vending`. If a match is rated Unsafe or is the lock screen itself, don't remove it: give me the Settings path to switch it off.
- An A item that is in `-3` (for example a downloaded `com.glance.*` app) is risk `data`, level 0, not safe.
- **R: test tools, logs, telemetry (level 2, risk safe).** UAD-ng Recommended whose description is clearly a test, engineering, debug, log, crash-report or usage-statistics tool. If a UAD-ng description is vague (for example "Diagnostics", "Metis", "OBrain", "Power monitor"), the item is `use`, level 0, "effect unclear".
- **E: expert (level 0, risk use, disable only).** UAD-ng Expert packages and anything that is an ad-process host (for example `com.heytap.htms`) with a plain warning of what it may break. Offer last.
- **Partner preloads** (games, shopping, short video, loans, preloaded wallets): risk `data`, level 0.
- Any extra vendor-skin package (`com.oplus.*`, `com.coloros.*`, `com.heytap.*`, `com.realme.*`, `com.miui.*`, `com.xiaomi.*`, `com.vivo.*`, `com.bbk.*`, `com.huawei.*`, `com.hihonor.*`, `com.transsion.*`, `com.mediatek.*`, `com.nearme.*`) you want to offer beyond the seeds is `use`, level 0.

**PROTECTED: never offer, even if UAD-ng says Recommended**
- Everything from Phase 2.2; core Android, Google Play Services, Play Store, WebView, setup wizard, Android mainline modules (adservices, ondevicepersonalization, federatedcompute, anything with "mainline"); SIM, IMS, VoLTE, calling, emergency-alert, Wi-Fi and Bluetooth helpers; fingerprint, face unlock, camera, keyguard, lock screen, updater/OTA, launcher, theme and wallpaper engines; always-on display, gestures, haptics, power saving, battery and app-freezing/RAM-management services, accessibility tools; payment, banking, government and operator apps; push services of the skin; account services of the skin; anything for Clone, Dual Apps, Secure Folder or Private Space; any app that powers a widget I might use.
- Also protected: **patched or microG apps I installed** (for example `app.revanced.android.gms`, `app.morphe.manager`, `com.mgoogle.*`, `org.microg.*`), banking and UPI apps, alarm clocks (including updated system clocks), call-ID apps such as Truecaller (they need background to work), authenticator apps (for example `com.google.android.apps.authenticator2`), password managers (for example `com.x8bit.bitwarden`), VPN apps and DNS-manager apps (for example NextDNS managers).
- Match package names by dot-separated word, not by substring. Block any name with a word that starts or ends with: ims, telephony, cellbroadcast, emergency, sos, overlay, rro, framework, setupwizard, provision, updater, ota, fota, cota, sau, biometric, fingerprint, faceunlock, camera, keyguard, lockscreen, knox, findmy, telecom, systemui, launcher, permission, packageinstaller, provider, nfc, stk, carrier. Also protect every `com.qualcomm.*`, `com.qti.*` and `vendor.qti.*` package (SIM and IMS parts).
- Dependencies: keep a candidate if an installed app that stays lists it in UAD-ng "dependencies", or if it lists such an app in "neededBy".

### Family seeds (use only what the scan confirms is installed; each seed is a hint)

**OPPO group: ColorOS / OxygenOS / realme UI (verified on a Reno13 5G, ColorOS 16)**
- A (level 1): `com.heytap.pictorial` (Lock Screen Magazine), `com.facebook.appmanager|services|system`, `android.autoinstalls.config.oppo` (or `.realme`/`.oneplus`), `com.nearme.instant.platform` (quick games, ad tracking; refused on the Reno13), `com.heytap.market` / `com.oppo.market` / `com.oplus.appmarket` only when Play is installed (App Market: leave alone otherwise).
- R (level 2, disable-first): `com.debug.loggerui`, `com.oplus.logkit`, `com.oplus.crashbox`, `com.oplus.bttestmode`, `com.oplus.engineermode`, `com.oplus.engineernetwork`, `com.oplus.onetrace`, `com.oplus.statistics.rom`, `com.mediatek.gnssdebugreport`, `com.mediatek.lbs.em2.ui`, `com.android.egg`, `com.google.android.feedback`, `com.google.android.onetimeinitializer`, `com.heytap.browser` (only if Chrome or another browser holds the browser role), `com.coloros.operationManual`.
- E (level 0): `com.heytap.htms` (HeyTap Mobile Services; its `:ovads` process is an ad process; refused on the Reno13). May break HeyTap Cloud and Theme Store sign-in.
- "Apps you may use" (level 0): `com.heytap.music`, `com.heytap.cloud`, `com.oplus.themestore` (refused on the Reno13), `com.oplus.vip` (My OPPO), `com.oplus.omoji`, `com.oplus.aiwriter`, `com.coloros.smartsidebar`, `com.coloros.assistantscreen` (Shelf), `com.coloros.childrenspace`, `com.coloros.karaoke`, Microsoft Link to Windows (`com.microsoft.appmanager`), Gemini, Meet, Android Auto.
- PROTECTED on this family: `com.oplus.aod`, `com.oplus.athena`, `com.oplus.battery`, `com.oplus.cosa`, `com.oplus.games`, `com.coloros.phonemanager`, `com.oplus.pay`, `com.coloros.securepay`, `com.coloros.ocs.opencapabilityservice`, `com.oplus.stdsp`, `com.oplus.encryption`, `com.oplus.eyeprotect`, `com.oplus.healthservice`, `com.oplus.gesture`, `com.oplus.melody`, `com.heytap.headset`, `com.heytap.mcs` (OPPO push), `com.heytap.colorfulengine`, `com.oplus.account`, `com.oplus.appplatform`, `com.oplus.exsystemservice`, `com.oplus.sau`, `com.oplus.sauhelper`, `com.oplus.romupdate`, `com.oplus.ota`, `com.oplus.cota`, `com.coloros.bootreg`, `com.coloros.lockassistant`, `com.oplus.keyguard.*`, `com.oplus.screenshot`, `com.oplus.uiengine`, `com.oplus.uxdesign`, `com.oplus.wallpapers`, `com.oplus.trafficmonitor`, `com.oplus.powermonitor`, `com.oplus.location`, `com.oplus.locationproxy`, `com.mediatek.gbaservice`, `com.oplus.deepthinker`, `com.oplus.safecenter`, `com.oplus.securitypermission`, `com.oplus.notificationmanager`, `com.oplus.camera`, `com.oplus.engineercamera`, `com.coloros.weather2` and `com.coloros.weather.service` (home-screen weather widget), Google Pay and Wallet.
- Notes: realme UI uses the same `com.oplus.*` / `com.coloros.*` pieces (untested). Standby bucket 5 (exempted) is normal for system apps; some preloads ignore bucket changes.
- **OnePlus (verified on a OnePlus Nord 5, CPH2707):** the same `com.oplus.*` / `com.heytap.*` seeds apply, with these differences. The dialer is `com.android.contacts` with `com.android.incallui`; clock, gallery, files, calculator, notes, recorder, weather and widget are `com.oneplus.deskclock`, `com.oneplus.gallery`, `com.oneplus.filemanager`, `com.oneplus.calculator`, `com.oneplus.note`, `com.oneplus.soundrecorder`, `net.oneplus.weather`, `net.oneplus.widget` (`use`, level 0; the clock is PROTECTED). Also PROTECTED: `com.oneplus.account`, `com.oplus.phonemanager`, `com.oplus.securepay`, `com.oplus.securityguard`, `com.oplus.upgradeguide`, `com.oplus.aicall`, `com.oplus.blacklistapp`, `com.oplus.phonenoareainquire`. Seeds: `android.autoinstalls.config.oneplus` (A, level 1), `com.oneplus.membership` (`use`, level 0). OnePlus has no Lock Screen Magazine; offer an item only if its package is installed.
- **Qualcomm builds (verified on the Nord 5)** have `com.qualcomm.*`, `com.qti.*`, `vendor.qti.*` and `org.codeaurora.*` packages. UAD-ng rates several of them "Recommended" (`com.qualcomm.location`, `com.qualcomm.atfwd`, `com.qualcomm.qti.powersavemode`, the `uimremote` pair). All are PROTECTED.
- **Refusals vary by phone:** Theme Store refused on the Reno13 but was already disabled on the Nord 5; `com.heytap.htms` and `com.nearme.instant.platform` were refused on both; Shelf (`com.coloros.assistantscreen`, about 148 MB running) refused on the Nord 5. Treat the seed lists as candidates, not promises.

**Xiaomi group: HyperOS / MIUI (not verified here)**
- A (level 1): `com.miui.msa.global`, `com.miui.systemAdSolution`, `com.miui.analytics`, `com.xiaomi.mipicks` (GetApps) only if Play is installed, `com.miui.hybrid` (quick apps), and the three Facebook shells `com.facebook.appmanager`, `com.facebook.services`, `com.facebook.system` (never `com.facebook.katana` or `com.facebook.orca`, those are the apps).
- Never: `com.miui.securitycenter`, `com.miui.core`, `com.xiaomi.xmsf` (push), `com.miui.powerkeeper`, `com.miui.system`, `com.android.thememanager`, `com.xiaomi.finddevice`, `com.miui.home`, `com.xiaomi.account`, `com.xiaomi.simactivate.service`, `com.lbe.security.miui` (permission manager; disabling it can bootloop), `com.miui.securitycore`, `com.miui.guardprovider`, `com.miui.packageinstaller`, `com.miui.rom`, `com.miui.face`, `com.xiaomi.joyose`.
- Quirks: `Failure [-1000]` means a protected app; leave it. `DELETE_FAILED_USER_RESTRICTED` means "USB debugging (Security settings)" is off in Developer options; tell me to switch it on.

**vivo group: OriginOS / Funtouch / vOS (from the original prompt; not verified here)**
- A (level 1): `com.vivo.magazine` (refuses uninstall, usually disables), `com.vivo.appstore` (V-Appstore, only when Play is installed).
- Often refused for both uninstall and disable ("no root permission"): `com.vivo.cota`, `pushservice`, `globalsearch`, `assistant`, `weather.provider`, `videoeditor`, `bbk.cloud`, `upnpserver`, `vtouch`, `gamewatch`, `floatingball`, `minscreen`, `bbkmusic`, `hiboard`, `iqoo.logsystem`, `fuelsummary`, `gamecube`, `ringclip`. Background restriction usually works there. Never: `com.iqoo.secure`, `com.vivo.permissionmanager`, `com.vivo.daemonService`, `com.vivo.abe`, `com.bbk.account`, the launcher, the face/fingerprint and updater packages.
- Animation scales reset to 1x when Developer options is turned off.

**Huawei group: EMUI / HarmonyOS / MagicOS (not verified here)**
- Mostly China ROM mode (no Google). Only offer clear ads/feeds (`com.huawei.magazine`, `com.hihonor.magazine`) and test/telemetry tools. Never touch `com.huawei.hwid`, `com.huawei.hms*`, `com.huawei.systemmanager`, `com.hihonor.systemmanager`, `com.huawei.android.hwouc`, `com.hihonor.ouc`, `com.huawei.android.internal.app`, `com.hihonor.id` or the store. **HarmonyOS NEXT is not Android and uses `hdc`, not adb: if the phone doesn't answer adb or reports HarmonyOS NEXT, stop and tell me.**

**Transsion: HiOS / XOS (Tecno, Infinix, itel; from the original prompt; not verified here)**
- Never: `com.transsion.phonemaster`, `com.transsion.systemupdate`, the HiOS/XOS launcher, security and permission packages.
- A (level 1): `com.transsion.magazineservice.*`, `com.aura.oobe.*`, `com.ironsource.appcloud.*`, `com.dti.*`, and the three Facebook shells `com.facebook.appmanager`, `com.facebook.services`, `com.facebook.system`.

**Other brands:** Motorola `com.motorola.smartfeed` and `com.glance.lockscreenM` (can switch itself back on after restart); Samsung `com.samsung.android.dynamiclock` (Glance), mapsagent, omcagent, stplatform; never remove Galaxy Store if Samsung Pay is used, mute it instead.

### Tab "Restrict apps" (stay installed; can't run in the background)
Downloaded apps I'm unlikely to need running all day: shopping, food, travel, games, AI chat, news, short-video, streaming (level 2). Level 0 with a note: social apps ("notifications may be late"), ride apps ("ride updates may be late"), train/transport alerts, podcast apps ("downloads pause"), email. Never: messaging, banking/UPI, health/step trackers, alarms, call-ID, VPN, patched/microG apps, anything whose notifications I clearly rely on.
Mechanism ladder (verified: step 1 is refused on ColorOS 16; step 2 not yet verified on a phone):
1. `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND ignore` and `... RUN_IN_BACKGROUND ignore`, read back with `cmd appops get`.
2. If step 1 fails with `SecurityException ... MANAGE_APP_OPS_MODES`, try `am set-standby-bucket <pkg> restricted` (SDK 30+ only; skip if the bucket is 5 or 50), read back with `am get-standby-bucket` (45 = restricted). Verified on a OnePlus Nord 5 that this works, **but it does not survive a restart**: afterwards almost every app was back in its old bucket. So apply bucket restrictions **after** the Phase 6 restart and read each back, and tell me it only limits jobs and alarms, resets when I open the app or restart, and is not a lasting fix. System apps are usually in bucket 5 (exempted) and can't be restricted this way.
3. If both fail, drop the Restrict tab and give me the manual Settings path (search Settings for "Auto launch", "App launch", "Battery", "App battery management", "Background").
**Pilot at the very start of Phase 5**, only if I chose any Restrict item or "If refused: restrict": apply step 1 to the first chosen app alone and read it back; if it fails, test step 2 on the same app; if that also fails, use step 3. Treat "If refused: restrict" as "ask" whenever no mechanism works.

### Tab "Settings" (only these)
- `settings put global wifi_scan_always_enabled 0` and `settings put global ble_scan_always_enabled 0` (level 2). Skip a setting already at 0.
- Never touch private DNS. Don't offer animation scale as a lasting fix.

### Tab "Optimize"
- O1: `cmd package bg-dexopt-job` (5–20 min) with a launch benchmark before and after (level 2). Show the scan numbers in "Affects" (for example "N apps only 'verify' optimized"). **This job cancels itself immediately with "Job cancelled" while the phone is in use (the IDLE constraint is unmet).** Don't loop on it: tell me to leave the phone on the charger with the screen off and the job will run overnight by itself, or retry once when the screen has been off for a while. Never claim a speed-up without both benchmarks.
- Never offer `compile -m speed -a`.

### Tab "Do it yourself" (not in the code; I tick them off)
Give the exact Settings path for this skin, and "search Settings for <word>" when unsure. Storage items from the triage come first, with sizes (large export folders, per-app cache, per-app downloads, big photo folders), then: personalised ads and recommendations off (search "Recommend", "Ads"), Google advertising ID reset, Autostart / background per app, lock-screen magazine off (search "magazine"), Google account sync, weekly restart, battery health, RAM expansion test, Developer options off at the end.

## PHASE 4: One review screen. Stop and wait.
1. Save the REVIEW PAGE TEMPLATE at the end of this prompt as `cleanup_run/review.html` and replace only the object between `DATA START` and `DATA END` with the items from Phase 3, following the example's field names exactly. Use a script (JSON dump) so nothing else changes. Sections, in order: remove, restrict, settings, optimize, manual. Item ids: A (ads, feeds, stores), R (other removals), E (disable only), B (restrict), S (settings), O (optimize), M (do it yourself; `name` and `path` only). Keep summaries short; details are hidden until clicked. If this is a China ROM, say so in the `phone` line.
2. Show it as a rendered page if you can; otherwise tell me to open `cleanup_run/review.html` in a browser (it is a local file) and give a short numbered text list in the chat.
3. Also save `cleanup_run/review.md`: a table with id, name, package, what it does, you lose, affects, action (uninstall / disable-user / restrict), rating source.
4. Wait for my code, for example: `Remove: A1-A6, R1-R9 | Restrict: B1-B5 | Settings: S1-S2 | Optimize: O1 | If refused: restrict`. I may also say "Recommended" or ask about items. If the code is unclear, ask. Apply only what the code lists.

## PHASE 5: Apply (no questions until the end)
Order: Restrict pilot (if needed), then Remove (downloaded apps and installer shells first, other system packages next, skin/vendor packages last, expert items very last), then Restrict (appops now; standby-bucket restrictions only after the Phase 6 restart), then Settings. For each item: write the undo line, make the change, read back, log. Batches of 5 with the health check.
- Remove ladder:
  1. `-3` package or installer shell: `pm uninstall --user 0 <pkg>` must print "Success". Undo: `cmd package install-existing --user 0 <pkg>`. If refused, go to 2.
  2. Every other system package and every expert item: `pm disable-user --user 0 <pkg>`. It must print "new state: disabled-user" and the package must appear in `pm list packages --user 0 -d`. Undo: `pm enable --user 0 <pkg>`. **"new state: default" means it was refused** even though the command exited normally.
  3. If refused ("no root permission", "new state: default", "package is non-disable", DELETE_FAILED_USER_RESTRICTED), act on my "If refused" choice: **restrict** = the Restrict mechanism; **ask** = list it at the end; **leave** = log it.
- Settings: record the old value, set the new one, read it back.
- Stop early if adb drops, a health check fails, or the phone seems in trouble.
- At the end show one summary (worked, restricted instead, refused) and ask at most one question.

## PHASE 6: Restart once and check
1. `adb reboot`. Wait until `adb wait-for-device` returns **and** `cat /proc/uptime` shows a small number (it can return before the phone has really gone down; if uptime is still large, wait and look again). Then wait for `getprop sys.boot_completed` to print 1, plus 90 seconds.
2. Check removed apps are gone (`--user 0`) and disabled ones are still in `-d`. If one came back on (Glance, lock-screen magazines and vendor services sometimes do), retry the same disable right away; I already approved it. Check again after `sleep 30`; if it is still on, give me the Settings path to turn it off by hand. Note any package that newly appeared in the list; report it, don't act on it.
3. Do all this before the report. Then ask me to check: unlock (fingerprint and face), lock screen shows no stories, always-on display, calls and SMS, mobile data / Wi-Fi / Bluetooth / earbuds, camera, a messaging notification arrives, Play Store opens (not in China ROM mode), alarms, banking/UPI apps open (if they complain about Developer options, that goes away in Phase 8), tap-to-pay opens, home-screen widgets (weather, steps) still work.
4. If any Restrict items use the standby-bucket method, apply them now, after the restart, read each back, and log it.
5. If something broke, undo the newest group from `rollback.sh`, restart, and narrow it down.

## PHASE 7: Optimize and report
If O1 was chosen: confirm the phone is awake and unlocked, then run the launch benchmark (`am force-stop`, then `am start -W -n <pkg>/<activity>`, 5 cold runs each for 2 apps I use, using the median TotalTime; find the activity with `cmd package resolve-activity --brief -c android.intent.category.LAUNCHER <pkg>`). Then `cmd package bg-dexopt-job` as in the Optimize tab. If it cancels because the phone isn't idle, report "not measured" for after.
Measure the "after" numbers at least 3 minutes after boot. **Show the report in the chat with this table, without waiting for me to ask**, and save it to `cleanup_run/report.md`. Phase 8 can't start until I've seen the table in the chat.

| Measure | Before | After | Change |
|---|---|---|---|
| Apps installed (--user 0) / system / downloaded / disabled | | | |
| Storage used / free on /data | | | |
| RAM used by removed apps that were running (PSS) | | 0 | |
| Used / free RAM, whole phone | | | |
| ZRAM swap used | | | |
| App launch times (if O1) | | | |
| Uptime when measured | | | |

Explain plainly:
- RAM "before" was measured without a restart, so most of the whole-phone RAM and swap change comes from the restart, not from the removals. The honest number is the PSS of the apps that were actually running and are now off.
- Storage: attribute only what I can measure. Disabling a preinstalled app frees almost nothing (its files stay on the system partition); an uninstalled downloaded app frees its app plus its data. If used storage dropped by more than my removals explain, re-measure with `du`, say the likely cause is something I didn't do (for example files I deleted myself), and never take credit for it.
- What was removed, disabled, restricted, refused, and what to do by hand. If an ad process is still running, say which.
- Package counts can move for reasons unrelated to my changes (a package that appears after restart); list differences.
- How to undo: USB debugging on, then either paste `cleanup_run/rollback_prompt.md` into an AI (it checks each step and asks first), or run `sh cleanup_run/rollback.sh` (or `rollback.bat`) which runs every undo line at once. List the † apps it can't restore.

## PHASE 8: Finish
First write `cleanup_run/rollback_prompt.md`: save the ROLLBACK PROMPT TEMPLATE at the end of this prompt as that file and fill in only the RUN FACTS block (phone, date, counts from `removal_log.csv`, the † apps that were uninstalled, and the refused changes). Don't change the rest. Tell me that file exists and what it is for. Then ask "Anything else?" and show what is still possible (retrying refused items, manual steps). Tell me to switch Developer options off by hand in Settings. Only if I ask, run `settings put global development_settings_enabled 0`, with the warning that it may not turn USB debugging off and that animation settings may reset.

## ALLOWED COMMANDS
Read: `getprop`, `pm list packages|users`, `dumpsys device_policy|webviewupdate|meminfo|battery|diskstats|window|power|package <pkg>|package dexopt|jobscheduler`, `pidof`, `cmd role get-role-holders`, `cmd package resolve-activity`, `settings get`, `cmd appops get`, `am get-standby-bucket`, `df /data`, `du -sk` (read-only, `/sdcard` only), `cat /proc/uptime`.
Change (Phase 5 to 8 only, after approval): `pm uninstall --user 0`, `pm disable-user --user 0`, `pm hide --user 0` (SDK 21–22), `cmd appops set <pkg> RUN_ANY_IN_BACKGROUND|RUN_IN_BACKGROUND ignore`, `am set-standby-bucket <pkg> restricted`, `pm revoke <pkg> android.permission.POST_NOTIFICATIONS` with `pm set-permission-flags ... user-set user-fixed` (only to mute a kept store), `settings put global wifi_scan_always_enabled|ble_scan_always_enabled 0`, `settings put global development_settings_enabled 0` (Phase 8, only if I ask), `cmd package bg-dexopt-job`, `am force-stop` and `am start -W` (benchmark only), `input keyevent KEYCODE_HOME` (benchmark only), `adb reboot`.
Undo: `cmd package install-existing --user 0`, `pm enable --user 0`, `pm unhide --user 0`, `cmd appops set <pkg> <op> <old mode>` (if `get` showed no mode, use `default`), `am set-standby-bucket <pkg> <old bucket>`, `pm clear-permission-flags` / `pm grant` (only if granted before), `settings put global <key> <old value>`.

## LESSONS FROM A REAL RUN (OPPO Reno13 5G, ColorOS 16, Android 16)
- 23 ColorOS and Google packages disabled cleanly with `pm disable-user`, 3 installer shells uninstalled; everything survived the restart. Three were refused with "new state: default" (HeyTap Mobile Services, Theme Store, Quick Games).
- `cmd appops set` failed with `SecurityException: uid 2000 does not have android.permission.MANAGE_APP_OPS_MODES`. Always pilot it.
- `bg-dexopt-job` cancelled itself three times because IDLE was unsatisfied while the phone was in use (CHARGING and BATTERY_NOT_LOW were satisfied).
- RAM in use fell from 6.4 GB to 4.1 GB and swap from 3.9 GB to 1.4 GB after the restart; the apps actually turned off accounted for about 89 MB. The restart did most of the work.
- `adb wait-for-device` can return before the phone has gone down; check uptime.
- Standby bucket 5 (exempted) is the norm for system apps; user apps sit at 10 to 45.

## LESSONS FROM A SECOND RUN (OnePlus Nord 5, CPH2707, OxygenOS/ColorOS 16.0.5, Android 16, Qualcomm)
- The OPPO-group lists carried over: 4 uninstalls and 12 disables worked and survived the restart. Three were refused (`com.nearme.instant.platform`, `com.coloros.assistantscreen`, `com.heytap.htms`); the ad process `com.heytap.htms:ovads` kept running at 114 MB.
- `cmd appops set` was refused with the same `MANAGE_APP_OPS_MODES` error. The standby-bucket fallback set 45 and read it back, but almost every app reverted after the restart; re-applying afterwards worked.
- That phone was 80% full, not short of RAM. A 59.5 GB export folder in `/sdcard` was the main cause; the user deleted it by hand during the run, which explains most of the storage drop. Do the storage triage in the scan and report it separately.
- Names differ on OnePlus: `com.oneplus.*`, `net.oneplus.*`, `com.android.contacts`, `com.android.incallui`; no Lock Screen Magazine.


## REVIEW PAGE TEMPLATE
Fill only the DATA object (between DATA START and DATA END). Keep everything else exactly as it is. The example items are from an OPPO phone; replace them with the real items from Phase 3.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="light">
<title>Phone Cleanup</title>
<style>
:root{
  --page:#ffffff; --ink:#1a1d21; --soft:#5f6670; --faint:#8b929b; --rule:#e7e9ec; --hover:#f6f7f8;
  --pick:#1d4ed8; --safe:#1d7a4c; --use:#94620a; --data:#b42318;
  color-scheme: light;
}
*{box-sizing:border-box}
html{background:var(--page)}
body{margin:0;background:var(--page);color:var(--ink);font:16px/1.55 "IBM Plex Sans",system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;-webkit-font-smoothing:antialiased;padding-bottom:96px}
main{max-width:680px;margin:0 auto;padding:40px 16px 24px}
h1{font-size:26px;font-weight:600;letter-spacing:-.01em;margin:0}
.phone{color:var(--soft);margin:4px 0 0}
.intro{margin:20px 0 28px;color:var(--soft);max-width:60ch}
.picks{display:flex;align-items:center;gap:12px;flex-wrap:wrap;margin-bottom:36px}
.picks span{color:var(--soft);font-size:15px}
.seg{display:inline-flex;border:1px solid var(--rule);border-radius:8px;padding:3px}
.seg button{font:inherit;font-size:14.5px;border:0;background:none;color:var(--soft);padding:6px 14px;border-radius:6px;cursor:pointer}
.seg button[aria-pressed="true"]{background:var(--ink);color:#fff}
section{margin:0 0 40px}
.sh{display:flex;align-items:baseline;justify-content:space-between;gap:12px;border-bottom:1px solid var(--ink);padding-bottom:8px}
h2{font-size:18px;font-weight:600;margin:0}
.tally{font-size:14px;color:var(--soft);white-space:nowrap}
.note{color:var(--soft);font-size:15px;margin:10px 0 4px}
.policy{font-size:15px;color:var(--soft);margin:10px 0 4px}
.policy select{font:inherit;font-size:15px;color:var(--ink);border:1px solid var(--rule);border-radius:6px;padding:3px 6px;background:#fff}
h3{font-size:14.5px;font-weight:500;color:var(--soft);margin:22px 0 2px}
.row{border-bottom:1px solid var(--rule)}
.line{display:grid;grid-template-columns:24px 1fr auto;gap:12px;align-items:start;padding:12px 4px}
.line:hover{background:var(--hover)}
.line input{width:18px;height:18px;margin:3px 0 0;accent-color:var(--pick);cursor:pointer}
.name{font-weight:500;cursor:pointer}
.sum{color:var(--soft);font-size:15px;margin-top:1px}
.meta{font-size:13.5px;color:var(--faint);margin-top:2px}
.risk{font-size:13.5px;font-weight:500;white-space:nowrap;padding-top:2px}
.risk.safe{color:var(--safe)}.risk.use{color:var(--use)}.risk.data{color:var(--data)}
.more{font:inherit;font-size:13.5px;color:var(--pick);background:none;border:0;padding:0;margin-top:4px;cursor:pointer}
.det{display:none;margin:4px 0 2px;font-size:14.5px}
.row.open .det{display:block}
.det dl{display:grid;grid-template-columns:7.5em 1fr;gap:4px 12px;margin:6px 0 0}
.det dt{color:var(--faint)}.det dd{margin:0}
.det code{font-size:13px;color:var(--soft);word-break:break-all}
.done{margin-top:10px;font-size:14.5px;color:var(--faint)}
.done summary{cursor:pointer;color:var(--soft)}
.done ul{margin:6px 0 0;padding-left:18px}
.todo .line{grid-template-columns:24px 1fr}
.todo .path{color:var(--soft);font-size:15px}
footer{position:fixed;left:0;right:0;bottom:0;background:#fff;border-top:1px solid var(--rule)}
footer .in{max-width:680px;margin:0 auto;padding:14px 16px;display:flex;align-items:center;gap:16px}
.count{flex:1;min-width:0}
.count b{font-weight:600}
.count small{display:block;color:var(--faint);font-size:13px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.copy{font:inherit;font-weight:500;background:var(--ink);color:#fff;border:0;border-radius:8px;padding:11px 18px;cursor:pointer;white-space:nowrap}
.copy:disabled{background:var(--rule);color:var(--faint);cursor:default}
button:focus-visible,input:focus-visible,select:focus-visible,summary:focus-visible{outline:2px solid var(--pick);outline-offset:2px}
@media (max-width:520px){main{padding-top:28px}.line{grid-template-columns:24px 1fr}.risk{grid-column:2;padding-top:0}.det dl{grid-template-columns:1fr}.det dt{margin-top:4px}}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>
</head>
<body>
<main>
  <h1 id="title"></h1>
  <p class="phone" id="phone"></p>
  <p class="intro">Tick what you want changed. When you're done, press Copy choices and paste the result into the chat. Nothing on your phone changes until then.</p>
  <div class="picks"><span>Start from</span>
    <div class="seg" role="group" aria-label="Suggested picks">
      <button type="button" data-p="1" aria-pressed="false">Minimal</button>
      <button type="button" data-p="2" aria-pressed="false">Recommended</button>
      <button type="button" data-p="0" aria-pressed="false">None</button>
    </div>
  </div>
  <div id="sections"></div>
</main>
<footer><div class="in">
  <div class="count"><b id="n">0 changes</b><small id="code">Nothing selected</small></div>
  <button class="copy" id="copy" type="button">Copy choices</button>
</div></footer>

<script>
/* ===== DATA START: the AI replaces only this object ===== */
const DATA = {
  title: "Clean up your phone",
  phone: "OPPO Reno13 5G (CPH2689), ColorOS 16.0.5, Android 16",
  sections: [
    { key:"remove", code:"Remove", title:"Remove apps", refusePolicy:true, groups:[
      { title:"Ads and lock-screen stories", items:[
        { id:"A1", name:"Lock Screen Magazine", summary:"Stories and ads on your lock screen.", does:"Shows a rotating picture and news feed on the lock screen.", lose:"Nothing. You keep a normal wallpaper.", affects:"Nothing else. The lock screen itself is a different app.", pkg:"com.heytap.pictorial", risk:"safe", refuse:true, level:1 }
      ]},
      { title:"Test tools and leftovers", items:[
        { id:"R1", name:"Debug logger", summary:"Developer log tool. Never used day to day.", does:"Collects debug logs for the phone maker.", lose:"Nothing.", affects:"Nothing else.", pkg:"com.debug.loggerui", risk:"safe", level:2 }
      ]},
      { title:"Apps you may use", items:[
        { id:"R2", name:"Flipkart", summary:"Preinstalled shopping app with ads.", does:"Shopping app the phone maker installed.", lose:"The app. You sign in again if you reinstall it.", affects:"Orders and account stay online.", pkg:"com.flipkart.android", risk:"data", level:0 }
      ]}
    ], done:[ "HeyTap App Market, already disabled" ] },
    { key:"restrict", code:"Restrict", title:"Stop running in the background", note:"These stay installed and open normally. They just can't run when you're not using them.", groups:[
      { title:"Rarely used apps", items:[
        { id:"B1", name:"Myntra", summary:"Shopping. Runs in the background for offers.", does:"Checks for offers and sends promotions.", lose:"Instant offer notifications.", affects:"Order updates may arrive late.", pkg:"com.myntra.android", risk:"safe", level:2 }
      ]}
    ]},
    { key:"settings", code:"Settings", title:"Settings", groups:[
      { title:"", items:[
        { id:"S1", name:"Background Wi-Fi scanning off", summary:"Stops scanning for Wi-Fi while Wi-Fi is off.", does:"Apps and Google can't scan for Wi-Fi networks while your Wi-Fi is switched off.", lose:"Slightly less accurate location with Wi-Fi off.", affects:"Normal Wi-Fi works the same.", pkg:"wifi_scan_always_enabled: 1 to 0", risk:"safe", level:2 }
      ]}
    ]},
    { key:"optimize", code:"Optimize", title:"Speed up apps", groups:[
      { title:"", items:[
        { id:"O1", name:"Optimize apps now", summary:"Apps open faster. Takes 5 to 20 minutes.", does:"Prepares apps in advance instead of waiting for the overnight run. App launch times are measured before and after.", lose:"Nothing. The phone is warm and slow while it runs.", affects:"Many apps are only 'verify' optimized; the overnight job needs charging + idle.", pkg:"cmd package bg-dexopt-job", risk:"safe", level:2 }
      ]}
    ]},
    { key:"manual", title:"Do these yourself", note:"These can't be changed from the computer. Tick them off as you go.", groups:[
      { title:"", items:[
        { id:"M1", name:"Turn off personalised ads and recommendations", path:"Settings, search for Recommend (and Ads)" }
      ]}
    ]}
  ]
};
/* ===== DATA END ===== */

const $ = s => document.querySelector(s);
const esc = s => String(s ?? "").replace(/[&<>"]/g, c => ({"&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;"}[c]));
const RISK = { safe:"Safe to change", use:"You may use this", data:"Deletes its data" };
const store = (() => { try { return window.localStorage; } catch(e){ return null; } })();
const boxes = [];
$("#title").textContent = DATA.title; $("#phone").textContent = DATA.phone; document.title = DATA.title;

for (const s of DATA.sections) {
  const sec = document.createElement("section");
  sec.dataset.k = s.key;
  if (s.key === "manual") sec.className = "todo";
  sec.innerHTML = `<div class="sh"><h2>${esc(s.title)}</h2><span class="tally"></span></div>`
    + (s.note ? `<p class="note">${esc(s.note)}</p>` : "")
    + (s.refusePolicy ? `<p class="policy">If the phone won't remove an app: <select id="policy"><option value="restrict">stop it running in the background</option><option value="ask">ask me</option><option value="leave">leave it</option></select></p>` : "");
  for (const g of s.groups) {
    if (g.title) { const h = document.createElement("h3"); h.textContent = g.title; sec.appendChild(h); }
    for (const it of g.items) {
      const row = document.createElement("div"); row.className = "row";
      if (s.key === "manual") {
        row.innerHTML = `<label class="line"><input type="checkbox"><span><span class="name">${esc(it.name)}</span><span class="path" style="display:block">${esc(it.path)}</span></span></label>`;
        const cb = row.querySelector("input");
        try { cb.checked = store?.getItem("todo_" + it.id) === "1"; } catch(e){}
        cb.onchange = () => { try { store?.setItem("todo_" + it.id, cb.checked ? "1" : "0"); } catch(e){} };
      } else {
        const meta = [it.refuse ? "Phone may refuse" : "", it.action || ""].filter(Boolean).join(". ");
        row.innerHTML = `<div class="line"><input type="checkbox" id="c_${esc(it.id)}">
          <div><label class="name" for="c_${esc(it.id)}">${esc(it.name)}</label><div class="sum">${esc(it.summary)}</div>${meta ? `<div class="meta">${esc(meta)}</div>` : ""}
          <button class="more" type="button" aria-expanded="false">Details</button>
          <div class="det"><dl><dt>What it does</dt><dd>${esc(it.does)}</dd><dt>You lose</dt><dd>${esc(it.lose)}</dd><dt>Also affects</dt><dd>${esc(it.affects)}</dd><dt>Technical</dt><dd><code>${esc(it.pkg)}</code></dd></dl></div></div>
          <span class="risk ${esc(it.risk)}">${esc(RISK[it.risk] || "")}</span></div>`;
        const cb = row.querySelector("input");
        cb.dataset.id = it.id; cb.dataset.s = s.key; cb.dataset.level = it.level || 0;
        cb.onchange = update; boxes.push(cb);
        const more = row.querySelector(".more");
        more.onclick = () => { const o = row.classList.toggle("open"); more.textContent = o ? "Hide details" : "Details"; more.setAttribute("aria-expanded", o); };
      }
      sec.appendChild(row);
    }
  }
  if (s.done && s.done.length) {
    const d = document.createElement("details"); d.className = "done";
    d.innerHTML = `<summary>${s.done.length} already done</summary><ul>${s.done.map(x => `<li>${esc(x)}</li>`).join("")}</ul>`;
    sec.appendChild(d);
  }
  $("#sections").appendChild(sec);
}

function ranges(ids) {
  const by = {}, other = [];
  ids.forEach(id => { const m = id.match(/^([A-Za-z]+)(\d+)$/); m ? (by[m[1]] = by[m[1]] || []).push(+m[2]) : other.push(id); });
  const out = Object.entries(by).map(([k, ns]) => { ns.sort((a,b)=>a-b); const r = []; let a = ns[0], p = ns[0];
    for (let i = 1; i <= ns.length; i++) { if (ns[i] === p + 1) { p = ns[i]; continue; } r.push(a === p ? k + a : `${k}${a}-${k}${p}`); a = p = ns[i]; } return r.join(", "); });
  return out.concat(other).join(", ");
}
function update() {
  const sel = boxes.filter(b => b.checked), parts = [];
  for (const s of DATA.sections) {
    if (!s.code) continue;
    const ids = sel.filter(b => b.dataset.s === s.key).map(b => b.dataset.id);
    const total = boxes.filter(b => b.dataset.s === s.key).length;
    const t = document.querySelector(`section[data-k="${s.key}"] .tally`); if (t) t.textContent = `${ids.length} of ${total} selected`;
    if (ids.length) parts.push(`${s.code}: ${ranges(ids)}`);
  }
  const pol = $("#policy");
  if (pol && sel.some(b => b.dataset.s === "remove")) parts.push(`If refused: ${pol.value}`);
  $("#n").textContent = sel.length === 1 ? "1 change" : `${sel.length} changes`;
  $("#code").textContent = parts.length ? parts.join(" | ") : "Nothing selected";
  $("#copy").disabled = !parts.length;
}
function pick(level) {
  boxes.forEach(b => b.checked = level > 0 && +b.dataset.level > 0 && +b.dataset.level <= level);
  document.querySelectorAll(".seg button").forEach(b => b.setAttribute("aria-pressed", String(+b.dataset.p === level)));
  update();
}
document.querySelectorAll(".seg button").forEach(b => b.onclick = () => pick(+b.dataset.p));
boxes.forEach(b => b.addEventListener("change", () => document.querySelectorAll(".seg button").forEach(x => x.setAttribute("aria-pressed", "false"))));
const pol = $("#policy"); if (pol) pol.onchange = update;
pick(1);

$("#copy").onclick = async () => {
  const text = $("#code").textContent, btn = $("#copy");
  try { await navigator.clipboard.writeText(text); }
  catch (e) { const t = document.createElement("textarea"); t.value = text; document.body.appendChild(t); t.select(); try { document.execCommand("copy"); } catch(_){} t.remove(); }
  btn.textContent = "Copied"; setTimeout(() => btn.textContent = "Copy choices", 1500);
};
</script>
</body>
</html>
```

## ROLLBACK PROMPT TEMPLATE
Save this as `cleanup_run/rollback_prompt.md` in Phase 8 and fill only the RUN FACTS block. Everything after the next line is the template.

```text
You are my careful Android helper. Using ADB from my computer, you will undo changes that an earlier cleanup prompt made to my Android phone, safely. Nothing changes on the phone until I approve. Talk to me in the language I write in, in simple words. Keep commands and package names exactly as they are.

## RUN FACTS (filled in by the cleanup run; if a line is empty or still has `<...>`, read it from the files instead)
- Phone: <brand model, skin version, Android version>
- Cleanup date: <YYYY-MM-DD>
- Files: `cleanup_run/rollback.sh` (or `rollback.bat`), `cleanup_run/removal_log.csv`, `cleanup_run/report.md`
- Changes made: <N> uninstalled, <N> disabled, <N> background limits, <N> settings
- Downloaded-type apps (†) that were uninstalled and probably cannot be restored from the phone (reinstall from Play Store): <list or "none">
- Refused changes (nothing to undo): <list or "none">

## RULES
- Phases 0 and 1 only read. Nothing changes until I approve in Phase 2.
- Touch only user 0 (`--user 0`). Never use root, flash anything, run `pm clear`, `adb install` or delete files.
- Source of truth: `rollback.sh` (newest change first). Cross-check it against `removal_log.csv`. If both are missing, ask me for them; do not invent undo commands.
- Run only undo lines that match the ALLOWED list below. Anything else: do not run it, show it to me.
- Privacy: never print or save the serial number, account names, email addresses or my Private DNS hostname. If more than one device is attached, ask me which and set `ANDROID_SERIAL` for the session (never write it into a file).
- Capture stderr too (`2>&1`). Ignore adb's own startup lines (`* daemon not running...`).
- Apply in batches of at most 5. After each batch check that adb answers, `pidof com.android.systemui` returns a pid, and the home package is unchanged (`cmd role get-role-holders android.app.role.HOME`). If a check fails, stop and tell me.
- Restart the phone only once, at the end. Never offer a factory reset as the first fix.

## PHASE 0: Preflight (read-only)
1. `adb version`, `adb devices -l`. I need exactly one device showing "device"; if "unauthorized", tell me to tap Allow on the phone.
2. Read `getprop ro.product.model` and `ro.build.display.id`. If the model does not match the RUN FACTS, stop and ask me; the undo file is for one phone only.
3. Remind me to charge above 50%.

## PHASE 1: Read the undo file and the phone (read-only)
1. Read `rollback.sh` / `rollback.bat` line by line. Classify each line:
   - **restore**: `cmd package install-existing --user 0 <pkg>`
   - **re-enable**: `pm enable --user 0 <pkg>` or `pm unhide --user 0 <pkg>`
   - **setting**: `settings put global <key> <old value>` (only `wifi_scan_always_enabled`, `ble_scan_always_enabled`, `development_settings_enabled`)
   - **bucket**: `am set-standby-bucket <pkg> <old bucket>` (a temporary limit, usually already reset by a restart)
   - **appops**: `cmd appops set <pkg> <op> <old mode>`
   - **permission**: `pm grant` or `pm clear-permission-flags` for `android.permission.POST_NOTIFICATIONS` only
   - **unknown**: anything else. List it for me and do not run it.
2. Read the current state: `pm list packages --user 0` (installed), `-d` (disabled), `settings get global <key>`, `am get-standby-bucket <pkg>`. Mark each line "already restored" (the package is installed and not disabled, or the setting already has the old value), "needs undo", or "may fail" (a † app, or a package no longer on the phone).
3. Count lines in `removal_log.csv` that say refused or failed; those have no undo line and need nothing.
4. Show me one numbered table: id, what it undoes (plain words), package or setting, command, current state, what I may notice after it. Group it as: Restore, Re-enable, Settings, Background limits, Unknown. Give a short summary in two lines.
5. Wait for my reply, for example: `Rollback: all` or `Rollback: Restore, Re-enable | Skip: 7, 12`. If it is unclear, ask. Apply only what the reply lists.

## PHASE 2: Apply (no questions until the end)
For each approved line, in file order (newest first): run it, read the result back, log it in `cleanup_run/rollback_log.csv` (time, id, command, result).
- restore: the package must appear in `pm list packages --user 0`. If it prints `Failure` or `not installed for 0`, the app was deleted completely (†). Do not retry and do not use `adb install`; list it for the Play Store.
- re-enable: the package must disappear from `pm list packages --user 0 -d`.
- setting: read back with `settings get global <key>`; it must equal the old value.
- bucket and appops: read back with `am get-standby-bucket` / `cmd appops get`. If appops is refused with `SecurityException`, log it and go on.
- Stop early only if adb disconnects or a health check fails.
At the end show one summary (restored, re-enabled, settings, refused, Play Store needed) and ask at most one question.

## PHASE 3: Restart once and check
`adb reboot`. Wait until `adb wait-for-device` returns and `cat /proc/uptime` shows a small number (it can return before the phone has gone down), then until `getprop sys.boot_completed` is 1, plus 90 seconds. Check with `pm list packages --user 0` and `-d` that restored apps are back and re-enabled apps are not disabled. If a vendor app turned itself off again, say so; do not retry more than once. Then ask me to check: unlock, lock screen, calls and SMS, data / Wi-Fi / Bluetooth, camera, a messaging notification, Play Store, alarms, banking apps, widgets.

## PHASE 4: Report
Show a short table in the chat and save it to `cleanup_run/rollback_report.md`:
| Measure | Result |
|---|---|
| Restored / re-enabled / settings put back / background limits | |
| Could not restore (Play Store needed) | |
| Refused or failed | |
| Phone restarted and checked | |
Say plainly what was not undone and why. Do not quote RAM or storage numbers unless you measured them. Tell me to switch Developer options off by hand when I'm done.

## ALLOWED COMMANDS
Read: `getprop`, `pm list packages|users`, `dumpsys device_policy`, `pidof`, `cmd role get-role-holders`, `settings get`, `cmd appops get`, `am get-standby-bucket`, `cat /proc/uptime`.
Change (Phase 2 and 3 only, after approval, only the lines from the undo file): `cmd package install-existing --user 0`, `pm enable --user 0`, `pm unhide --user 0`, `settings put global <key> <old value>` for the three keys above, `am set-standby-bucket`, `cmd appops set <pkg> <op> <old mode>`, `pm grant` / `pm clear-permission-flags` for POST_NOTIFICATIONS, `adb reboot`.
```
