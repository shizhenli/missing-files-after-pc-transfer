---
title: "Files Missing After PC Transfer? Build a Difference List Before You Copy"
description: "Compare source and destination folders to find files missing after a PC transfer, then repair the gaps and verify the copy before deleting the old drive."
seo_title: "Files Missing After PC Transfer: Compare Source and Destination"
seo_description: "Compare source and destination folders to find files missing after a PC transfer, then repair the gaps and verify the copy before deleting the old drive."
keywords:
  - "files missing after pc transfer"
date: "2026-11-13"
publishDate: "2026-11-13"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

Files missing after a PC transfer usually means the copy finished without errors but the destination is incomplete: skipped hidden folders, a user profile that was never selected, or a drive letter that changed mid-job. Before recopying anything, build a difference list that shows exactly which files exist on the old machine and not on the new one. Working from that list is the fastest way to resolve **files missing after pc transfer** without overwriting data that already copied correctly.

## Quick triage: match the symptom to the likely cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Desktop, Documents, or Pictures empty on the new PC | Only the top-level profile folder was copied, not its contents, or the wrong profile name was used | Compare `C:\Users\<name>` on both machines, including hidden items |
| Files present in File Explorer but missing in an app | AppData was excluded, or the app reads a different profile path | Check `%APPDATA%` and `%LOCALAPPDATA%` on both machines |
| Whole folders absent, no error shown | Copy job skipped items it could not read, or robocopy exit code was ignored | Review the copy log and the robocopy exit code |
| Files missing only from an external drive | Drive letter changed, or the copy targeted the wrong volume | Confirm the drive letter in Disk Management on both machines |
| Counts differ but no file names differ | Hidden/system files, junctions, or cloud placeholder files | Compare with `robocopy /L` and check OneDrive sync state |

## Build the difference list before touching the new PC

The goal is a plain text list of paths that exist on the source and not on the destination. Work from the old machine or from a backup of it, and treat the new machine as read-only until the list is complete.

1. Confirm both machines see the same drive letters. On the new PC, open **Disk Management** (`diskmgmt.msc`) and note the letter assigned to each volume. If the old drive was `D:` and is now `E:`, every path in your copy command is wrong.
2. Open an elevated Command Prompt or PowerShell on the new PC. Run a listing-only comparison with robocopy. The `/L` switch logs what would be copied without writing anything, and `/E` includes empty subfolders.

```powershell
robocopy "D:\Users\alex" "C:\Users\alex" /E /L /NJH /NJS /FP /NDL /NP /XJ /R:1 /W:1 > C:\temp\diff-list.txt
```

3. Read `C:\temp\diff-list.txt`. Each line is a path that exists on the source and is missing or different on the destination. `/XJ` excludes junction points, which prevents loops through folders like `Application Data`. If the list is thousands of lines, the copy never really ran; if it is a few dozen, you are looking at skipped items.
4. For a second opinion that ignores timestamps, compare file names only:

```powershell
$src = Get-ChildItem "D:\Users\alex" -Recurse -Force -File | ForEach-Object { $_.FullName.Replace("D:\Users\alex","") }
$dst = Get-ChildItem "C:\Users\alex" -Recurse -Force -File | ForEach-Object { $_.FullName.Replace("C:\Users\alex","") }
Compare-Object $src $dst | Where-Object SideIndicator -eq "<=" | Out-File C:\temp\missing-names.txt
```

5. Check the copy log from the original transfer if one exists. Robocopy writes skipped and failed items to the log with codes such as `ERROR 5 (0x00000005) Access is denied`. Those lines explain most gaps that the difference list surfaces.
6. Compare folder sizes as a sanity check. Right-click each top-level folder, open **Properties**, and note the size. A destination folder that is a fraction of the source size confirms a partial copy rather than a display problem.

If the missing items cluster in one area, narrow the investigation. Empty user folders point to a profile-level problem covered in [Files Not Copied to New Computer: Why User Folders Stay Empty After the First Copy](/guides/missing-files-after-pc-transfer-files-not-copied-to-new-computer-1794645662-1/). Missing Desktop, Documents, and AppData together are covered in [Windows Migration Missing Folders: Restoring Desktop, Documents, and AppData](/guides/missing-files-after-pc-transfer-windows-migration-missing-folders-1794652074-1/). If the gaps are on a removable drive, use [External Drive Files Missing After Transfer: A Step-by-Step Fix](/guides/missing-files-after-pc-transfer-external-drive-files-missing-after-tra-1794652085-3/).

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Repair the gaps without overwriting good data

Recopy only what the difference list shows as missing. Do not run a full mirror over the destination; `/MIR` deletes destination files that are absent from the source, which is the wrong tool when the source itself may be incomplete.

1. Close applications that hold files open in the target folders, including Outlook, OneDrive, and any sync client.
2. Recopy the missing set with robocopy, keeping the log this time:

```powershell
robocopy "D:\Users\alex" "C:\Users\alex" /E /COPY:DAT /DCOPY:DAT /XJ /R:2 /W:2 /LOG:C:\temp\repair.log /TEE
```

3. Check the exit code. Robocopy returns 0 through 7 for success with varying levels of copying; 8 or higher means failures. In PowerShell, run `$LASTEXITCODE` immediately after the command.
4. For AppData, copy it while the user is signed out. Sign in as a different administrator, then copy `C:\Users\alex\AppData` to the same path on the new machine. Copying AppData while the profile is loaded produces locked-file errors and partial folders.
5. For cloud-backed folders, open OneDrive settings and confirm the folders are selected for sync. Files shown as online-only are not missing; they are placeholders. Right-click the folder and choose **Always keep on this device** if the files must exist locally.
6. Recheck permissions if the copy log shows access denied. Right-click the destination folder, open **Properties > Security > Advanced**, and confirm the user account has full control. Inherited permissions from the old drive can block writes on the new one.

### Verification pass condition

The repair is complete when the difference list is empty. Re-run the listing command from the diagnostic section and confirm `diff-list.txt` contains no file paths. Then spot-check three things: the file count per top-level folder matches the source, a sample of documents opens correctly, and the robocopy log shows no `ERROR` lines. If any path remains in the list, read its error line before running the copy again.

### Backup and rollback

Before the repair copy, create a restore point on the new PC and export a copy of the destination profile to an external drive if space allows:

```powershell
Checkpoint-Computer -Description "Before file repair" -RestorePointType MODIFY_SETTINGS
robocopy "C:\Users\alex" "E:\backup\alex-before-repair" /E /COPY:DAT /XJ /R:1 /W:1
```

If the repair makes things worse, restore the profile folder from `E:\backup\alex-before-repair` with the same robocopy command in reverse, or use **System Restore** (`rstrui.exe`) to return to the checkpoint. Keep the old machine or its drive untouched until the verification pass succeeds; it is your only reliable source.

## FAQ

### Why did my files copy but the folders look empty?

File Explorer hides items marked hidden or system, and it may show a folder as empty when the contents are in a subfolder you did not copy. Turn on **View > Show > Hidden items** and compare the folder path directly with `dir /a` on both machines.

### Does robocopy copy hidden and system files by default?

Yes. Robocopy copies hidden and system files unless you exclude them with `/XA:H` or `/XA:S`. If those files are missing, check the original command for exclusion switches and for `/XF` or `/XD` filters that skipped specific names or folders.

### Why are AppData folders missing after a transfer?

AppData sits inside the user profile and is often skipped by manual drag-and-drop copies or by tools that exclude hidden folders. Copy it with the user signed out, and expect some application caches to be rebuilt on first launch rather than restored.

### Can I delete the old PC once the files appear on the new one?

Not until the difference list is empty and the verification pass is done. Keep the old drive until you have opened a sample of files from each top-level folder and confirmed the counts match.

## When the comparison does not settle it

If the difference list keeps changing between runs, or the machines are domain-joined, encrypted, or managed by an IT policy, the copy path is probably being altered by something outside your control. The [diagnostic kit](/diagnostic-kit/) covers logging and environment checks for those setups. If you would rather have the comparison and repair handled with you, you can [book a session](/#consult) and bring the diff list and copy log.
