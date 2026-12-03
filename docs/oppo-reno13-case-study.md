# Case study: OPPO Reno13 5G (CPH2689, India), ColorOS 16.0.5, Android 16

Run with PROMPT_v3 on 2026-12-03 over adb on Linux. The serial number and account names are not recorded.

## The phone
| Item | Value |
|---|---|
| SoC / RAM / storage | MediaTek MT6897, 7.6 GB RAM, 230 GB /data (48% used) |
| Users | one (user 0), no Device Owner |
| Packages (user 0) | 477 = 413 system + 64 downloaded + 6 disabled |
| Uptime at start | 5.7 days |
| UAD-ng match | 372 of 478 packages: 128 Recommended, 99 Advanced, 94 Expert, 51 Unsafe |

## What the scan found
- RAM and swap were the problem, not storage: 3.9 GB of swap in use after almost 6 days without a restart.
- An ad process, `com.heytap.htms:ovads` (73 MB), ran inside HeyTap Mobile Services.
- Installed ad and bloat items: Lock Screen Magazine, three Facebook installer shells, an auto-install config, a quick-games platform. App Market was already disabled.
- About 15 engineering, log and telemetry packages (Debug logger, log kit, crash box, EngineerMode, OneTrace, usage statistics, two MediaTek debug apps).
- Patched/microG apps, if present, must never be touched; the prompt protects them.

## What was applied (user selection)
- Uninstalled 3 Facebook shells; disabled 23 packages (Lock Screen Magazine, auto-install config, log and test tools, OPPO Browser, Help, Link to Windows, My OPPO, OPPO Music, HeyTap Cloud, Omoji, Smart Sidebar); background Wi-Fi and Bluetooth scanning set to 0. All 28 changes have an undo line in `rollback.sh`.
- Refused with `new state: default`: `com.nearme.instant.platform`, `com.oplus.themestore`, `com.heytap.htms`.
- Background restriction refused (`MANAGE_APP_OPS_MODES`), so the Restrict tab was dropped.
- The forced app-optimization job cancelled itself (IDLE constraint unmet while the phone was in use), so no "after" launch times.

## Numbers
| Measure | Before | After |
|---|---|---|
| Apps (total / system / downloaded / disabled) | 477 / 413 / 64 / 6 | 475 / 411 / 64 / 29 |
| Storage used on /data | 103.7 GB | 101.6 GB |
| Used RAM / free RAM | 6.37 GB / 3.53 GB | 4.10 GB / 3.85 GB |
| ZRAM swapped | 3.89 GB | 1.41 GB |
| RAM held by the removed apps that were running | about 89 MB | 0 |
| Uptime | 5.7 days | 3.8 min |

Most of the RAM and swap change comes from the restart. Launch times were measured only before (WhatsApp 397 ms, Chrome 813 ms, median of 5).
