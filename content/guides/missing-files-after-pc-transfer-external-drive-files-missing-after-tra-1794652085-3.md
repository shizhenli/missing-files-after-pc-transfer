---
title: "External Drive Files Missing After Transfer: Find and Restore Them"
description: "Diagnose why external drive files vanish after a transfer: check hidden folders, drive letters, and copy logs, then repair and verify safely."
seo_title: "External Drive Files Missing After Transfer: Diagnose and Restore"
seo_description: "Diagnose why external drive files vanish after a transfer: check hidden folders, drive letters, and copy logs, then repair and verify safely."
keywords:
  - "external drive files missing after transfer"
date: "2026-11-14T19:18:45+08:00"
publishDate: "2026-11-14T19:18:45+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

When **external drive files missing after transfer** is the symptom you are facing, the files usually still exist on the drive. The most common root cause is that the copy operation nested the folder structure rather than the contents, or that Windows reassigned the drive letter so your shortcuts and paths now point at an empty location. Before you copy anything again, confirm what actually exists on the source and destination.

If you are still at the planning stage, the companion guide on [building the difference list first](/guides/missing-files-after-pc-transfer/) explains how to compare source and destination before touching either drive.

## Quick triage: match the symptom to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Drive shows less free space than expected after copy | Files copied into a nested folder (e.g. `D:\Backup\Backup`) | Open the destination root and look for a duplicate folder name |
| Folder appears empty but properties show size | Hidden or system attributes carried over from the source | Enable "Show hidden items" in File Explorer View options |
| Drive letter changed after replugging | Windows reassigned the letter; shortcuts and paths now point elsewhere | Open Disk Management (`diskmgmt.msc`) and compare letters |
| Files visible on one PC, missing on another | Permissions or encryption (EFS/BitLocker) tied to the original user account | Check file properties > Security and the drive's encryption status |
| Copy finished with errors but no visible message | Long paths, locked files, or a failing USB connection | Review the copy log or rerun with `robocopy /LOG` |

## Diagnostic steps before you change anything

Work from the source drive first. Connect it directly to the machine (avoid hubs), note the assigned letter, and open a Command Prompt or PowerShell window.

```powershell
# List the drive root and confirm the letter
Get-PSDrive -PSProvider FileSystem

# Count files and total size on the source, excluding system folders
robocopy "E:\" NULL /L /S /NJH /NJS /XD "$RECYCLE.BIN" "System Volume Information"

# Show hidden and system items at the root
Get-ChildItem -Path "E:\" -Force
```

The `/L` switch runs a listing only, so nothing is written. Compare the reported file count and byte total against what you expected. If the numbers match, the files exist and the problem is path, visibility, or permissions on the destination.

Next, check the destination the same way. If the destination root contains a folder with the same name as the source root, the copy nested the tree. That is the single most frequent cause of "missing" files after an external drive transfer.

For deeper checks, look at these locations:

- **Copy logs:** if you used `robocopy`, the log path is whatever you passed to `/LOG:`; check for `ERROR` lines.
- **Event Viewer:** `eventvwr.msc` > Windows Logs > System, filter for source `disk` or `Ntfs` around the copy time.
- **Drive health:** `chkdsk E: /scan` (read-only scan) reports file system issues without modifying anything.
- **USB connection:** Device Manager (`devmgmt.msc`) > Universal Serial Bus controllers; look for yellow warning icons or repeated disconnect entries.

If the source drive itself reports errors, stop. Do not copy from a drive with failing sectors until you have imaged it or confirmed the data is readable elsewhere.

## Repair steps that do not overwrite good data

1. **Fix the nesting.** If files landed in `D:\Backup\Backup`, move the inner folder's contents up one level with `robocopy` in move mode, then verify counts before deleting the empty shell.
2. **Restore visibility.** In File Explorer, View > Show > Hidden items. For system-attribute files, use `attrib -h -s "D:\Folder\*" /s /d` only on folders you own.
3. **Correct the drive letter.** In Disk Management, right-click the volume > Change Drive Letter and Paths. Pick the letter your shortcuts and scripts expect.
4. **Fix permissions.** Right-click the folder > Properties > Security > Advanced > Enable inheritance, or take ownership if the files came from another user profile.
5. **Re-copy with a log.** Use a command that records what happened so the next failure is visible:

```powershell
robocopy "E:\Data" "D:\Data" /E /COPY:DAT /R:2 /W:2 /LOG:"C:\Temp\copy-log.txt" /TEE
```

`/E` copies subdirectories including empty ones, `/COPY:DAT` preserves data, attributes, and timestamps, and `/R:2 /W:2` limits retries so a locked file does not stall the job.

**Verification pass condition:** the destination file count and total byte size match the source (excluding recycle bin and system folders), and a spot-check of at least three nested folders opens without permission prompts. If counts differ, do not delete the source.

**Backup and rollback:** before any move or attribute change, keep the source drive untouched and disconnected. If you must modify the destination, copy the affected folder to a third location first. To roll back, restore that copy over the destination and re-run the listing command to confirm the original state.

If the drive holds a full user profile with Desktop, Documents, and AppData, the steps differ; see [restoring Desktop, Documents, and AppData](/guides/missing-files-after-pc-transfer-windows-migration-missing-folders-1794652074-1/) and [copying a user profile to a new PC](/guides/missing-files-after-pc-transfer-copy-user-profile-to-new-pc-1794652082-2/).

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## When the environment is more complex

Multiple drives, network shares, or domain-managed permissions can hide files in ways a single-machine check will not reveal. If the listing commands show mismatched counts you cannot explain, the [diagnostic kit](/diagnostic-kit/) covers structured collection of drive, permission, and log data. For hands-on help with a migration that keeps failing verification, you can [request a consultation](/#consult).

## FAQ

### Why do files disappear from an external drive after copying to a new PC?

Usually they did not disappear. The copy created a nested folder, the drive letter changed, or the files carry hidden/system attributes from the source. Confirm with a listing command before assuming data loss.

### The folder shows as empty but properties show several gigabytes. What does that mean?

It means the files exist but are hidden, have restricted permissions, or are encrypted under a different user account. Enable hidden items and check the Security tab and encryption status.

### Can I recover files if the copy was interrupted?

Often yes, if the source drive is intact. Reconnect the source, run a listing to confirm the files are readable, and re-copy with a log. Avoid writing to the source until the copy verifies.

### Should I delete the source drive after a successful transfer?

Not immediately. Keep it until the destination passes the count and size verification and you have opened representative files. A short retention period protects against a drive that fails days later.
