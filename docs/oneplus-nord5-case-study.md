# Case study: OnePlus Nord 5 (CPH2707, India), ColorOS-based OxygenOS 16.0.5, Android 16

Run with PROMPT_v3 on 2026-12-03 over adb on Linux. The serial number, account names and the user's installed apps are not recorded.

## The phone
| Item | Value |
|---|---|
| SoC / RAM / storage | Qualcomm SM8635, 7.5 GB RAM, 230 GB /data (80% used at the start) |
| Users | one (user 0), no Device Owner |
| Packages (user 0) | 499 = 428 system + 71 downloaded + 7 disabled |
| Uptime at start | 3.6 days |
| Roles | home `com.android.launcher`, dialer `com.android.contacts`, SMS Google Messages |

## What the scan found
- Storage, not RAM, was the problem. A read-only look at `/sdcard` showed a ~60 GB export folder, 24 GB of camera photos, 18 GB of pictures, 7 GB of downloads and 17 GB in `Android/data` (a short-video app alone held 5.6 GB, a music app 4 GB).
- The ad process `com.heytap.htms:ovads` was running (77 MB).
- App Market, OPPO Browser, Theme Store and Google IMS were already disabled by the user.
- No Lock Screen Magazine on OnePlus. Alarm clock, gallery, files and weather use `com.oneplus.*` / `net.oneplus.*` names.
- Qualcomm packages (`com.qualcomm.*`, `com.qti.*`, `org.codeaurora.*`) are rated "Recommended" by the community list in several cases, and were all kept.

## What was applied (user selection)
- Uninstalled 4: the three Facebook installer shells and a short-video app (about 5.7 GB).
- Disabled 12: the OnePlus auto-install config, Google feedback, Link to Windows, three logging/crash/test services, usage statistics, Help, HeyTap Cloud, Omoji, AI Writer and Smart Sidebar. All stayed off after the restart.
- Restricted 11 apps with the standby-bucket fallback. Facebook (bucket 5, exempted) was skipped.
- Refused with `new state: default`: `com.nearme.instant.platform`, `com.coloros.assistantscreen` (Shelf, 148 MB), `com.heytap.htms` (the ad process kept running at 114 MB).
- `cmd appops set` was refused with `MANAGE_APP_OPS_MODES`. The standby-bucket fallback worked, but after the restart almost every app was back in its old bucket, so it was re-applied afterwards. It is a temporary limit.

## Numbers
| Measure | Before | After |
|---|---|---|
| Apps (total / system / downloaded / disabled) | 499 / 428 / 71 / 7 | 495 / 425 / 70 / 19 |
| Storage used on /data | 174.9 GB (80%) | 105.5 GB (49%) |
| Used RAM | 5.82 GB | 4.50 GB |
| ZRAM swapped | 4.48 GB | 1.51 GB |
| RAM held by turned-off apps that were running | about 98 MB | 0 |

The storage drop is mostly not from the run: the user deleted the ~60 GB export folder by hand between the scan and the restart, and the run's own contribution was the short-video app. Most of the RAM and swap drop comes from the restart. The optimize job and launch benchmark were not part of this selection.
