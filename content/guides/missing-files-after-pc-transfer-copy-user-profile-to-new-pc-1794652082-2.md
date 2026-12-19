---
title: "Copy User Profile to New PC: Desktop, Documents, AppData Missing"
description: "Diagnose and repair a user profile copy that left Desktop, Documents, or AppData behind, with triage checks, verification steps, and rollback."
seo_title: "Copy User Profile to New PC: Fix Missing Desktop and AppData"
seo_description: "Diagnose and repair a user profile copy that left Desktop, Documents, or AppData behind, with triage checks, verification steps, and rollback."
keywords:
  - "copy user profile to new pc"
date: "2026-11-14T19:18:45+08:00"
publishDate: "2026-11-14T19:18:45+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

When you **copy user profile to new pc** and the Desktop, Documents, or AppData folders arrive empty, the usual cause is that the copy ran under a different account, skipped hidden and junction-point content, or landed in the wrong profile path. The files often still exist on the source drive; the destination just points somewhere else.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Desktop and Documents empty, but Pictures and Music are intact | Known Folder paths still point to OneDrive or the old profile | `reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders"` on the new PC |
| AppData missing entirely after copy | Hidden folders excluded, or a robocopy run without `/E` and hidden-file flags | `dir /a "C:\Users\<name>\AppData"` on both machines |
| Files present under `C:\Users\OldName` but not under the new account | Profile folder copied as a plain folder instead of being mapped to the account | Compare SID folders under `C:\Users` and `ProfileList` registry keys |
| Copy reported errors on `Application Data`, `Local Settings`, or `Documents and Settings` | Recursive copy followed legacy junction points | Review the robocopy log for `ERROR 1921` or access-denied lines |
| Some folders copied, then the copy stopped partway | Disk space, a locked file, or a disconnected external drive | Check free space and the tail of the copy log |

## Reproduce the gap before you change anything

Confirm what actually transferred. Open an elevated Command Prompt or PowerShell on the new PC and list the profile root with hidden items visible:

```powershell
# List the destination profile including hidden and system items
dir /a "C:\Users\<NewName>"

# Count files per top-level folder on both machines for comparison
Get-ChildItem "C:\Users\<NewName>" -Directory -Force |
  ForEach-Object { "{0}`t{1}" -f $_.Name, (Get-ChildItem $_.FullName -Recurse -Force -File -ErrorAction SilentlyContinue).Count }
```

Run the same count on the source profile. A large difference in `Desktop`, `Documents`, or `AppData` confirms the copy was incomplete rather than the files being deleted. If the counts match but the folders still look empty in File Explorer, the problem is redirection, not missing data.

Next, check where Windows thinks those folders live:

```powershell
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders"
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders"
```

If `Desktop` or `Personal` (Documents) resolves to a OneDrive path, a network share, or `C:\Users\OldName`, Explorer will show that location and the copied data will appear absent. Check the profile mapping as well:

```powershell
reg query "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList" /s /v ProfileImagePath
```

Each SID key should point to an existing folder. A key pointing at a folder that no longer exists, or two keys pointing at the same folder, explains a profile that loads with empty user folders. For a broader comparison method, see [Missing Files After a PC Transfer: Build the Difference List First](/guides/missing-files-after-pc-transfer/).

## Repair the copy without overwriting good data

Work from the source machine or the source drive, and treat the destination as read-only until the copy verifies.

1. **Back up the destination profile first.** Create a folder such as `D:\ProfileBackup-<date>` and copy the current `C:\Users\<NewName>` into it, or create a System Restore point if the profile is small. Keep this until verification passes.
2. **Copy with junction points excluded.** Use robocopy with hidden and system files included, and skip the legacy junctions that cause recursive loops:

```cmd
robocopy "E:\Users\OldName" "C:\Users\NewName" /E /COPYALL /DCOPY:DAT /XJ /R:1 /W:1 /LOG:"D:\profile-copy.log" /TEE
```

`/XJ` excludes junction points such as `Application Data` and `Local Settings`, which is what prevents the access-denied errors and runaway recursion. `/COPYALL` preserves hidden and system attributes so AppData is not silently dropped.
3. **Fix redirection if the folders exist but display empty.** In File Explorer, right-click Desktop or Documents, open Properties, then the Location tab, and use Restore Default or point it at `C:\Users\<NewName>\Desktop`. Do the same for Documents. Avoid pointing Known Folders at a OneDrive path unless that sync is intentional.
4. **Repair a broken profile mapping only if needed.** If the account loads a temporary profile, back up the profile folder, then correct the `ProfileImagePath` value under the matching SID in `ProfileList` and reboot. Do not delete SID keys unless you have exported them first with `reg export`.
5. **Re-register AppData-dependent apps.** Some applications rebuild caches on first launch. Copy `AppData\Roaming` for settings and `AppData\Local` for caches, but expect a few apps to recreate local data.

If the copy keeps failing on specific folders, check the log tail for the failing path before retrying:

```powershell
Get-Content "D:\profile-copy.log" -Tail 40
```

## Verification pass condition

Treat the migration as complete only when all of these are true:

- The per-folder file counts for `Desktop`, `Documents`, `Downloads`, `Pictures`, and `AppData\Roaming` match the source within a small margin for cache files.
- `User Shell Folders` resolves every Known Folder to a path under `C:\Users\<NewName>` or an intentional sync location.
- Opening Desktop, Documents, and `%APPDATA%` in File Explorer shows the expected files, and a sample file opens without a path error.
- The robocopy log ends with a summary showing zero failed files, or the failures are explained and resolved.

If counts still differ after a clean copy, compare the two trees directly with a tool or script rather than copying again blindly. The guide on [Files Not Copied to New Computer: Why User Folders Stay Empty After the First Copy](/guides/missing-files-after-pc-transfer-files-not-copied-to-new-computer-1794645662-1/) covers the common exclusions that cause this.

## Rollback if the repair makes things worse

If the new profile behaves incorrectly after redirection or registry changes, restore the backup folder over `C:\Users\<NewName>` from a recovery environment or another admin account, then reboot. If you changed `ProfileList`, import the exported `.reg` file to restore the previous mapping. Keep the source drive untouched until the new PC has been used for a few days; that drive is your rollback of last resort.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## FAQ

### Why is AppData missing after copying a user profile?
AppData is hidden and contains junction points that older copy methods skip or loop on. A plain drag-and-drop in File Explorer often omits hidden items, and a recursive copy without `/XJ` can fail on `Application Data`. Use robocopy with `/E /COPYALL /XJ` and confirm with `dir /a`.

### Why do Desktop and Documents look empty when the files exist?
The Known Folder paths in the registry still point to OneDrive, a network share, or the old profile name. Check `User Shell Folders` and correct the Location tab in each folder's Properties. The files are usually present under `C:\Users\<NewName>`.

### Can I copy a user profile by renaming the folder?
Renaming the folder alone does not update the SID mapping in `ProfileList`, so Windows may load a temporary profile. Copy the contents into the new account's folder instead, or update `ProfileImagePath` after exporting the registry key as a backup.

### How do I know the profile copy is complete?
Compare per-folder file counts and review the robocopy log for failed files. If the counts match and the Known Folder paths resolve correctly, the copy is complete. For complex multi-drive setups, the [diagnostic kit](/diagnostic-kit/) can help structure the comparison, and you can [request a review](/#consult) if the mapping still fails. For external drives that lost files during the same move, see [External Drive Files Missing After Transfer: A Step-by-Step Fix](/guides/missing-files-after-pc-transfer-external-drive-files-missing-after-tra-1794652085-3/).
