# PROMPT_v3: what changed from v2 and why

[PROMPT_v3.md](../PROMPT_v3.md) is experimental. It was run end to end on two phones: an OPPO Reno13 5G (MediaTek) and a OnePlus Nord 5 (Qualcomm), both ColorOS-based 16.0.5 on Android 16. Everything below that comes from those runs is marked **(verified)**. Everything else is a design decision or a community-list hint.

## Changes driven by the real run
| Finding on the Reno13 | Change in v3 |
|---|---|
| `cmd appops set ... RUN_ANY_IN_BACKGROUND` fails with `SecurityException: uid 2000 does not have android.permission.MANAGE_APP_OPS_MODES` **(verified)** | The first chosen Restrict item is a pilot at the start of Phase 5. Ladder: appops, then `am set-standby-bucket ... restricted` (not yet verified on a phone), then manual Settings steps. "If refused: restrict" becomes "ask" when nothing works. |
| `pm disable-user` can exit normally and print `new state: default`, meaning it was refused **(verified: HeyTap Mobile Services, Theme Store, Quick Games)** | A disable only counts if the package shows up in `pm list packages --user 0 -d`. |
| 23 ColorOS and Google packages disabled cleanly and stayed off after restart **(verified)** | Every system package is disabled first; uninstall is only for `-3` packages and exactly three Facebook installer shells. Vendor packages go last, in batches of 5. |
| `adb wait-for-device` returned before the phone had actually gone down **(verified)** | Phase 6 checks `/proc/uptime` and waits for `sys.boot_completed` plus 90 s. |
| "Resumed activity" is a bad health check (fails with the screen off) | Health check is: adb answers, `pidof` systemui and the home package, and the HOME role holder unchanged. |
| `cmd package bg-dexopt-job` printed `Job cancelled` three times because the IDLE constraint was unmet **(verified)** | The prompt reads the job's constraints in the scan, tells the user to leave the phone on the charger with the screen off, and reports "not measured" instead of inventing a speed-up. |
| RAM fell 6.4 GB to 4.1 GB and swap 3.9 GB to 1.4 GB, but the apps actually turned off only held about 89 MB **(verified)** | The report says the restart did most of the RAM work and quotes the PSS of the apps that were really running and are now off. |
| A package (`com.daemon.shelper`) appeared after the restart without any action from us **(verified)** | The report lists package-count differences and doesn't act on them. |
| Community "Recommended" ratings include Always-On Display, Game Space, Phone Manager, secure pay, health service, HeyTap push and the colorful engine | Explicit PROTECTED list that beats the rating. |

## Changes from the second run (OnePlus Nord 5)
| Finding | Change in v3 |
|---|---|
| `cmd appops set` refused again with `MANAGE_APP_OPS_MODES` **(verified)** | Unchanged: pilot first, then fallback. |
| `am set-standby-bucket <pkg> restricted` works and reads back as 45, but almost every app was back in its old bucket after the restart **(verified)** | Bucket restrictions are applied **after** the Phase 6 restart, read back, and described as temporary (they also reset when the app is opened). System apps in bucket 5 are skipped. |
| The phone was 80% full while RAM was fine; a ~60 GB export folder in `/sdcard` was the main cause **(verified)** | New read-only storage triage in Phase 2 (`dumpsys diskstats`, `du -sk` on `/sdcard`, top apps by data + cache). Findings go to the "Do it yourself" tab; user files are never deleted. |
| Used storage dropped by about 70 GB, far more than the removals explain, because the user deleted that folder during the run **(verified)** | The report must attribute only measured changes and never take credit for the rest. |
| OnePlus names differ: `com.oneplus.*`, `net.oneplus.*`, dialer `com.android.contacts` + `com.android.incallui`, `com.oplus.phonemanager`, `com.oplus.securepay` **(verified)**; no Lock Screen Magazine | OnePlus names added to seeds and PROTECTED; items are offered only if the package is installed. |
| Qualcomm phones carry `com.qualcomm.*`, `com.qti.*`, `vendor.qti.*`, `org.codeaurora.*`; the community list rates several "Recommended" **(verified)** | All four prefixes are PROTECTED. |
| Refusals differ per phone: Theme Store refused on the Reno13 but was already disabled on the Nord 5; Shelf refused only on the Nord 5; HeyTap Mobile Services and Quick Games refused on both **(verified)** | The prompt states that seed lists are candidates, not promises. |
| The phone had authenticator, password-manager, VPN and DNS-manager apps | These classes are PROTECTED. |

## Changes for other brands (not verified)
- Brand-family table with the skin properties to read (ColorOS/OxygenOS/realme UI, HyperOS/MIUI, vivo, EMUI/MagicOS/HarmonyOS, HiOS/XOS).
- **China-ROM mode** when `com.google.android.gms` and `com.android.vending` are missing: only clear ads/feeds, test tools and telemetry are offered, never stores, push, account, payment or cloud packages.
- Per-family seed and protected lists. The OPPO group is from the real run; the rest come from the community UAD-ng list and the generic prompt.
- HarmonyOS NEXT uses `hdc` rather than adb; the prompt stops there.

## Safety rules added after an independent review
- Closed uninstall list (three Facebook shells); never `com.facebook.katana` or `com.facebook.orca`.
- Larger protected word list (telecom, systemui, launcher, permission, packageinstaller, provider, nfc, stk, carrier, Qualcomm `qti` packages).
- Downloaded `com.glance.*`-style apps are `data`, level 0, not "safe".
- `ANDROID_SERIAL` is used instead of writing the serial into any file.
- If the phone does not boot: retry `rollback.sh` until `pm` answers; never choose "Wipe data" in recovery without asking.
- SDK 24-28 fall-backs for the health check, SDK 30+ only for the `restricted` bucket.

## Rollback
- Each v3 run now ends by saving `cleanup_run/rollback_prompt.md`, a filled-in copy of the rollback prompt embedded at the end of PROMPT_v3.md.
- [PROMPT_rollback.md](../PROMPT_rollback.md) is the same prompt for standalone use. It reads `rollback.sh` / `rollback.bat` and `removal_log.csv`, checks the phone model, shows a table of what it would undo, waits for approval, applies in batches with health checks, restarts once and reports. It only runs undo lines from a short allowed list and never uses `adb install` (apps marked † go back via Play Store).
- It has not yet been run end to end on a phone; the undo files from both test runs were checked against the allowed list.

## Structure
- The review page template is embedded at the end of PROMPT_v3.md, as in v2, so the prompt can be copied from one page.
- Phase 4 tells the agent to fill only the `DATA` object with a script.
