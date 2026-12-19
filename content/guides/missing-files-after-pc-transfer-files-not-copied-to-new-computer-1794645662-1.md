---
title: "Files Not Copied to New Computer: Why User Folders Stay Empty"
description: "Diagnose why user folders stay empty after a PC transfer, confirm what actually copied, and repair the profile copy without overwriting good data."
seo_title: "Files Not Copied to New Computer: Empty User Folders After Transfer"
seo_description: "Diagnose why user folders stay empty after a PC transfer, confirm what actually copied, and repair the profile copy without overwriting good data."
keywords:
  - "files not copied to new computer"
date: "2026-11-14T19:18:45+08:00"
publishDate: "2026-11-14T19:18:45+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

The first copy finished without an error, yet Desktop, Documents, Pictures, and AppData are empty or half empty on the new machine. When **files not copied to new computer** is the symptom you are chasing, the usual cause is that the transfer tool skipped hidden and system items, followed a redirected folder path, or copied from a different profile folder than the one you are now signed in to. The fix is to confirm what exists on the source, compare it against the destination, and only then re-copy the missing set.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Desktop and Documents empty, but Pictures has files | Folder redirection to OneDrive or a network path on the source | Source `HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders` values |
| Folders exist but contain only shortcuts or `desktop.ini` | Hidden/system files were excluded, or only the folder shell was created | Source folder size vs. destination folder size in Explorer properties |
| Files visible on the old PC, absent on the new one, no error shown | Copy ran under a different account or into `C:\Users\Default` | Compare `C:\Users` on both machines and check the signed-in account name |
| AppData missing entirely | The tool skipped hidden folders, or the profile was never copied | `%APPDATA%` and `%LOCALAPPDATA%` paths on the new PC |
| Copy log shows "access denied" or "path too long" | Locked files, permissions, or paths over 260 characters | Copy log file and the specific failing path |
| Files present but the app shows an empty library | App points at the old path or an old drive letter | App settings and any mapped drive letters |

## Confirm what actually exists on the source

Before touching the new PC, establish the source state. Sign in to the old computer with the same account that owned the files, then check the real profile path rather than trusting the Desktop icon.

```powershell
# Run on the OLD computer, in an elevated PowerShell window
$profile = $env:USERPROFILE
Write-Output "Profile: $profile"

# Size and item count per user folder
Get-ChildItem $profile -Directory -Force | ForEach-Object {
    $items = Get-ChildItem $_.FullName -Recurse -Force -ErrorAction SilentlyContinue
    [PSCustomObject]@{
        Folder = $_.Name
        Files  = ($items | Where-Object { -not $_.PSIsContainer }).Count
        SizeMB = [math]::Round((($items | Measure-Object Length -Sum).Sum / 1MB), 1)
    }
} | Sort-Object SizeMB -Descending | Format-Table -AutoSize
```

The `-Force` switch matters: without it, hidden and system items are skipped and the counts look smaller than reality. If a folder reports zero files but Explorer shows content, you are almost certainly looking at a redirected location. Check the registry values that define the shell folders:

```powershell
Get-ItemProperty 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders' |
    Select-Object Personal, Desktop, '{374DE290-123F-4565-9164-39C4925E467B}'
```

If `Personal` points to `C:\Users\you\OneDrive\Documents` or a UNC path, the files live there, not in the local profile. Copy from the resolved path. If the source machine is already wiped or unbootable, attach the old drive to the new PC and read the profile directly from the mounted volume, for example `D:\Users\you\Documents`.

## Compare source and destination before copying again

A second blind copy over an existing profile is how people lose data. Build a difference list first. The method in [Missing Files After a PC Transfer: Build the Difference List First](/guides/missing-files-after-pc-transfer/) covers the full comparison workflow; the short version is to export a file list from each side and diff them.

```powershell
# Run on each machine, save to a USB drive as source.txt and dest.txt
Get-ChildItem 'C:\Users\you' -Recurse -Force -File -ErrorAction SilentlyContinue |
    Select-Object @{n='Path';e={$_.FullName.Replace('C:\Users\you','')}}, Length, LastWriteTime |
    Export-Csv -NoTypeInformation -Encoding UTF8 'E:\source.txt'

# Then compare the two exports
Compare-Object (Import-Csv 'E:\source.txt') (Import-Csv 'E:\dest.txt') -Property Path |
    Where-Object SideIndicator -eq '<=' |
    Select-Object -ExpandProperty Path |
    Out-File 'E:\missing.txt'
```

`missing.txt` is your work list. Anything in it that also exists on the destination with a newer timestamp needs a decision, not an overwrite. Note the copy log location for whatever tool you used: Robocopy writes to the console unless you redirect it, File Explorer shows failures only in the dialog, and most third-party tools keep a log under `%LOCALAPPDATA%\<Vendor>\Logs`.

## Repair the profile copy without overwriting good data

Work in this order: back up, copy with the right switches, verify, then roll back if the check fails.

1. **Back up the destination profile.** Copy `C:\Users\you` to an external drive, or create a restore point. This is your rollback.
2. **Copy the missing set only.** Use Robocopy with `/E` (include subdirectories, including empty ones), `/COPY:DAT` (data, attributes, timestamps), and `/XO` (exclude older files) so newer destination files are not replaced.
3. **Handle long paths and locked files.** Add `/R:1 /W:1` to avoid endless retries, and `/XJ` to skip junction points that can loop.
4. **Copy AppData separately.** Do not copy `AppData\Local\Temp`, `AppData\Local\Microsoft\Windows\INetCache`, or browser caches while the apps are running. Close Outlook, Teams, and browsers first.

```cmd
robocopy "E:\OldProfile\Documents" "C:\Users\you\Documents" /E /COPY:DAT /XO /R:1 /W:1 /XJ /LOG:"E:\copy-docs.log" /TEE
robocopy "E:\OldProfile\AppData\Roaming" "C:\Users\you\AppData\Roaming" /E /COPY:DAT /XO /R:1 /W:1 /XJ /LOG+:"E:\copy-appdata.log" /TEE
```

If the destination account was created fresh and the folders are empty shells, the profile itself may need rebuilding rather than patching. The steps in [Copy User Profile to New PC: Fixing Missing Desktop, Documents, and AppData Folders](/guides/missing-files-after-pc-transfer-copy-user-profile-to-new-pc-1794652082-2/) cover the account-level repair, including the `NTUSER.DAT` and permission issues that make a copied profile unusable.

### Verification pass condition

The repair is complete only when all of these hold:

- The file count and total size for each user folder on the destination match the source within a small margin (log files and caches will differ).
- `missing.txt` from the comparison step is empty, or every remaining entry has a documented reason.
- You can open three files at random from Desktop, Documents, and Pictures, and each opens from the new path.
- `%APPDATA%` resolves to `C:\Users\you\AppData\Roaming` and contains the expected vendor folders.

If any check fails, restore the destination profile from the backup taken in step 1 and re-run the copy with the failing path isolated.

## When the files live on an external drive

Transfers that used a USB drive or an external enclosure fail differently: the copy can succeed while the drive letter changes, or the drive can be unreadable on the new machine. The checks in [External Drive Files Missing After Transfer: A Step-by-Step Fix](/guides/missing-files-after-pc-transfer-external-drive-files-missing-after-tra-1794652085-3/) cover drive letter reassignment, permission inheritance, and the case where the files are present but hidden by a filter. If the new PC shows the drive but not the folders, check Disk Management before assuming data loss.

## FAQ

### Why are my Desktop and Documents empty after copying my profile?

Either the copy skipped hidden and system items, or the source folders were redirected to OneDrive or a network share. Check the `User Shell Folders` registry values on the old PC; if they point elsewhere, copy from that resolved path instead of `C:\Users\you`.

### Do I need to copy AppData to keep my app settings?

Yes, for most desktop applications. `AppData\Roaming` holds user settings and profiles, and `AppData\Local` holds caches and some app data. Copy Roaming first, then Local selectively, excluding `Temp` and browser caches. Copying AppData while apps are running causes locked-file failures.

### Why did Robocopy report success but files are still missing?

Robocopy exit codes 0 through 7 mean success with some conditions; 8 and above indicate failures. Check the log for `ERROR` lines, confirm you copied from the correct source path, and verify the destination account name matches the path you wrote to. A copy into `C:\Users\Default` will not appear in your signed-in profile.

### Can I recover files that were deleted during the transfer?

Stop writing to the destination drive and check the Recycle Bin first. If the files were overwritten rather than deleted, restore from the backup taken before the repair, or from File History or OneDrive version history if either was enabled on the source.

## Compliance and next steps

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

For migrations involving multiple profiles, domain accounts, or redirected folders, the [diagnostic kit](/diagnostic-kit/) collects the registry values, folder sizes, and copy logs in one pass so the comparison is repeatable. If the source machine is gone and the difference list still does not reconcile, you can [request a review](/#consult) with the collected output rather than re-copying blindly. For the folder-level restore sequence, see [Windows Migration Missing Folders: Restoring Desktop, Documents, and AppData](/guides/missing-files-after-pc-transfer-windows-migration-missing-folders-1794652074-1/).
