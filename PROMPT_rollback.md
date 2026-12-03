# Android Cleanup Rollback Prompt

> 🧪 **Experimental.** Companion to [PROMPT_v3.md](PROMPT_v3.md). Use it later to undo what a cleanup run changed, from the `cleanup_run/` folder that run created (`rollback.sh` or `rollback.bat`, and `removal_log.csv`). It has been written to the same safety rules as v3 but has not yet been run end to end on a phone.
>
> ⚠️ Copy it only from this page (github.com/frontendfixer/android-debloat-prompt).

Run it from the computer that has the `cleanup_run/` folder, with the same phone connected and USB debugging on. Open an AI that can run commands (Claude Code, Codex CLI, Gemini CLI or similar) in the folder that contains `cleanup_run/`, then paste everything below the line. The RUN FACTS block can stay as it is: the AI reads those facts from the files. Each v3 cleanup run also saves a filled-in copy as `cleanup_run/rollback_prompt.md`.

Without an AI you can run `sh cleanup_run/rollback.sh` (Windows: `cleanup_run\rollback.bat`) instead. That runs every undo line at once, with no checks.

---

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
