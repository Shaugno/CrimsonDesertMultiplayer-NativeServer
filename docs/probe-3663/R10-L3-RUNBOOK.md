# R10 L3 runbook — first live test on 1.0.0.3732

Claude prepared the original runbook on November 19. The December 1 procedure
uses a standalone 3732 depot and a disposable host save. Ask Shaugn separately
before launching the host and the guest. A depot download or a completed
Prepare step grants no launch approval.

## What this test asks

1. Does the 3732 port start cleanly in both copies? (A startup failure ends
   the sitting; report the captured fault site and stop.)
2. After the shared Enter, does the host's milestone send the guest its own
   2941, and does the guest then send 2789 and receive 2891, reaching control?
3. If both players reach control: mutual walking and turning, guest removal on
   exit, one reconnect attempt, host save reload (the R7 L3 criteria).

## Build and gates (sealed, checked)

| Item | Value |
| --- | --- |
| Game | 1.0.0.3732, SHA-256 `DFCF5C50…A9D5` |
| Branch | `gpt/3663-port` (sources sealed at commit with `r10_arm.py`) |
| Arming receipt | `build/r10/r10-l3-arming-receipt.json` (ASI `B507B79D…`, runner `A2F205AC…`) |
| Validation | `docs/probe-3663/port-evidence/r10/r10-l3-validation.json`: 121/121 tests, v1 smoke 78 states / 0 rejects |
| Host | `core_milestone=2` (asks the game for the guest's own 2941) |
| Both | `remote_actor_guard=1` (exact null-playback skip for other-player actors) |
| Guest | save-folder-only NT redirect, default deny; host has no sandbox |

The receipt is invalidated by any change to `src/`, `tests/`, `scripts/`,
`tools/` or `CMakeLists.txt`. Docs may change. Re-seal with a new prefix if
code changes.

**Budgets.** After R10 A2 on December 1, Shaugn approved a fresh budget of
**three startup attempts and two joins**. A1 (first-launch shader compilation)
and A2 (missing add-on) each used one startup attempt under the prior budget.
Both are recorded as setup problems. The November 18 16:18
autosave requires **Charting the Unknown**, which the standalone host
reported missing on its Load screen. Consult the
[attempt ledger](port-evidence/r10/attempts.json) before a later sitting.
A run ending before native guest login counts as startup. A run reaching
native guest login counts as a join.

## Before the sitting (Claude, with Shaugn's go-ahead)

1. Wait for Steam to report completion of app 3321460, depot 3321461,
   manifest 1669007755731719796. Copy that complete depot outside the Steam
   library. Verify the copied files against the depot manifest and record the
   result. For the November 18 16:18 autosave, also verify expansion depot
   `5001841` at manifest `740133775573207903` in the standalone copy.
   See the [expansion receipt](port-evidence/r10/2026-12-01-charting-3732.json).
   Run every stage below from the checkout in **Windows PowerShell
   5.1**. The sealed launcher compares a UTC timestamp string in the receipt.
   PowerShell 7.6.9 converts that field to a DateTime and refuses the receipt.
   Confirm both game processes are closed and that Steam is signed in.
   Set both paths and check the standalone executable against the sealed receipt.

   ```powershell
   $gameBin = 'D:\CDMP-Test\CrimsonDesert-3732\bin64'
   $session = Join-Path $env:LOCALAPPDATA ('CDMP-R10-L3-' + (Get-Date -Format 'yyyyMMdd-HHmmss'))
   $receiptPath = '.\build\r10\r10-l3-arming-receipt.json'
   $seal = Get-Content -LiteralPath $receiptPath -Raw | ConvertFrom-Json
   $exe = Get-Item -LiteralPath (Join-Path $gameBin 'CrimsonDesert.exe') -ErrorAction Stop
   if ($exe.VersionInfo.FileVersion -ne '1.0.0.3732' -or
       (Get-FileHash -LiteralPath $exe.FullName).Hash -ne $seal.executable_sha256) {
       throw 'Standalone executable differs from the R10 receipt'
   }
   ```
2. Recheck the receipt, source manifest, ASI, runner and watchdog. Rebuilds
   require fresh validation. The sealed launcher already accepts `-GameDir`
   and passes that exact image to the desktop runner and watchdog. Supply
   `-GameDir $gameBin` at every stage. The retail 3850 install is outside this test.
3. The host opens the normal Windows save directory. Backward compatibility for
   a save written by 3850 is unverified. Before the sitting, with both games
   closed, make and verify a fresh SHA-256 backup of the current saves outside
   OneDrive. Use the verified November 19 `host-backup` as the source of a new
   disposable working copy. The seed and its digest are in the
   [preparation record](port-evidence/r10/2026-12-01-separate-3732.json).

   Steam synced this app's native save directory on December 1. Record its
   per-game Steam Cloud setting and pause sync for Crimson Desert before
   exposing the working copy. With Shaugn ready, verify the current backup
   again. Under `%LOCALAPPDATA%`, move only `Pearl Abyss\CD\save` to a fresh
   same-volume holding directory outside the save path, and move the verified
   disposable tree into its place. Journal both absolute paths and their
   manifests before the first move. If setup is interrupted, restore the
   held original on exit using the recovery in step 10. Keep the rest of the
   user profile intact. Prepare fresh host/guest backups and the guest sandbox
   from the disposable tree.

   ```powershell
   .\scripts\launch-2inst-3663.ps1 -Stage Prepare -GameDir $gameBin -SessionRoot $session -SessionKind L3
   ```

## The sitting (Shaugn present)

4. Get Shaugn's explicit approval for the host launch. Issue the two-minute
   host plan after approval.

   ```powershell
   .\scripts\launch-2inst-3663.ps1 -Stage Run -GameDir $gameBin -SessionRoot $session -ArmingReceipt $receiptPath -LaunchRole host -SessionKind L3 -Present -DesktopLaunchPlan
   ```
   Open `r5_host_desktop.exe` from the session folder on the desktop. It
   re-checks hashes and starts the host. One shared 14-minute watchdog starts
   here.
5. **Shaugn: press Load on the host immediately**, pick an identifiable slot,
   and stand still. Claude waits for `3663 v1 host world ready` in
   `cdmp.host.log` and checks the host log for `3663 milestone active (send)`.
6. Get Shaugn's explicit approval for the guest. The sealed launcher requires
   the guest plan within six minutes of host start. Check that the shared
   watchdog also has more than six minutes left when starting the guest.

   ```powershell
   .\scripts\launch-2inst-3663.ps1 -Stage Run -GameDir $gameBin -SessionRoot $session -ArmingReceipt $receiptPath -LaunchRole guest -SessionKind L3 -Present -DesktopLaunchPlan
   ```
   Open `r5_guest_desktop.exe` from the session folder.
7. Arrange HOST left, GUEST right. Claude takes the window report; Shaugn
   confirms both windows are usable. **Shaugn starts recording (Win+Alt+R).**
8. Shaugn picks the **same slot** once in the guest.

## What to watch (Claude reads the logs live)

| Where | Expected line | Meaning |
| --- | --- | --- |
| host log | `3663 join Enter native guest-owned field … result 0x0` | staging Enter |
| host log | `3663 join Enter: outcome 1 … result 0x0 field key …` | shared Enter |
| host log | `3663 MoveFieldAck 2364 guest copy: owner_alias=aliased` | owner alias |
| host log | `3663 milestone trip 1: eligible \| returned` | **the fix fired** |
| host log | `3663 milestone trip 1: <reason>` | the fix refused; the reason names the check |
| guest ring | 2268, 2792, **2941**, then **2789** out, **2891** in | loading completes |
| guest log | `Local: pos …` that changes when Shaugn moves | guest in control |
| crash logs | `null_playback_controller … remote_controlled=1` | guard evidence |

Shaugn reports what each window shows: loading screen or world, the other
player visible or not, any freeze.

If both reach control: walk and turn in each window and confirm the other
sees it; quit the guest from its menu and confirm it disappears on the host;
try one reconnect; then reload a save on the host.

## Stop rules

Stop the trial and do not relaunch on: any crash or freeze, an activation
error, a wrong executable hash, failed save verification, a missing window
pair, the milestone refusing with a fault, or less than six minutes of
watchdog reserve for the guest. Close the surviving copy from its menu.
On an activation or anti-tamper error, record the displayed message, exit
immediately and leave both copies closed. Do not select Retry.

## After the sitting (always, even after a crash)

9. Verify and finish. Finish collects both logs, packet rings and crash files
   into `evidence`, verifies the real saves and backups, and restores the game
   folder:

   ```powershell
   .\scripts\launch-2inst-3663.ps1 -Stage Verify -GameDir $gameBin -SessionRoot $session -SessionKind L3
   ```
   ```powershell
   .\scripts\launch-2inst-3663.ps1 -Stage Finish -GameDir $gameBin -SessionRoot $session -SessionKind L3
   ```
10. Check the standalone folder for leftover test files. Verify the disposable
    tree against the session manifest and record host writes. With both
    games closed, verify the held original against the fresh pre-launch
    manifest. If the disposable tree is at the native path, move it into the
    session archive. Move the held original back into the now-vacant native
    path and verify it again. If a path or hash differs unexpectedly, preserve
    both trees and resolve the discrepancy before restoring Steam Cloud.
    Restore the prior per-game Cloud setting only after the original passes.
11. Append the attempt to `port-evidence/r10/attempts.json`, decode the
    guest ring with `tools/port3663/r8_guest_trace.py`, write the result
    section in `HANDOFF-CURRENT.md`, and push. (R9 A3 was lost because this
    step was skipped.)
