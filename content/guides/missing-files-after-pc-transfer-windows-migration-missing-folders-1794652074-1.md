---
title: "Windows Migration Missing Folders: Restore Desktop, Documents, AppData"
description: "Diagnose and repair Windows migration missing folders by checking profile paths, OneDrive redirection, and copy logs, then verify and roll back safely."
seo_title: "Windows migration missing folders: fix Desktop, Documents, AppData"
seo_description: "Diagnose and repair Windows migration missing folders by checking profile paths, OneDrive redirection, and copy logs, then verify and roll back safely."
keywords:
  - "windows migration missing folders"
date: "2026-11-14T19:18:45+08:00"
publishDate: "2026-11-14T19:18:45+08:00"
lastmod: "2026-12-20T03:00:00+08:00"
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

After a Windows migration, the new PC boots fine but Desktop, Documents, Pictures, or AppData folders are empty or absent. The most common root cause is not data loss: it is that the copy went to a path the new profile does not use, or OneDrive redirection moved the shell folders before the copy ran. **windows migration missing folders** almost always means a path mismatch, a skipped hidden folder, or a profile that was never fully loaded.

## Quick triage: match the signal to the cause

| Symptom / Signal | Likely Cause | First Check |
| --- | --- | --- |
| Desktop and Documents empty, but files exist under `C:\Users\OldName` | Copied to the wrong profile folder or a renamed account | Compare `C:\Users` folder names against `HKCU\...\User Shell Folders` |
| Documents points to `C:\Users\Name\OneDrive\Documents` and is empty | OneDrive Known Folder Move redirected the path after migration | Check OneDrive sync status and the `User Shell Folders` registry values |
| AppData missing entirely on the new PC | Hidden folder skipped by Explorer copy or a robocopy filter | Run `dir /a` on the source and destination AppData paths |
| Files present on the old drive but not on the new one | Copy job stopped early, ran out of space, or excluded by filter | Read the robocopy log or compare folder counts |
| Folders visible in File Explorer but empty when opened | Permissions on the copied folder deny the new SID | Check folder Security tab and effective access |

## Confirm the real profile path before touching anything

Open an elevated Command Prompt and list the profile folders on both machines. On the new PC:

```cmd
whoami /user
dir /a C:\Users
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\User Shell Folders"
reg query "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Shell Folders"
```

Compare the `Personal` (Documents), `Desktop`, and `{374DE290-123F-4565-9164-39C4925E467B}` (Downloads) values against the folder you actually copied into. If the registry points at a OneDrive path and your files sit in `C:\Users\Name\Documents`, the migration copied to a location Windows no longer reads.

On the old PC or the source drive, confirm the data exists and count it:

```cmd
dir /a "D:\Users\OldName\Desktop"
robocopy "D:\Users\OldName\Documents" NULL /L /E /NJH /NJS /NP
```

The `/L` switch lists what would be copied without writing anything, which tells you whether the source is readable and how many files are involved.

## Check whether OneDrive moved the shell folders

OneDrive Known Folder Move is the most frequent cause of empty Desktop and Documents after a transfer. When OneDrive is signed in during or after setup, it can redirect Desktop, Documents, and Pictures to `C:\Users\Name\OneDrive\...`. If your copied files landed in the local profile, Explorer shows an empty redirected folder.

Look at the OneDrive tray icon for a sync error or a paused state. Then check the registry values above: a path containing `OneDrive` confirms redirection. You can also open File Explorer, right-click Documents, choose Properties, and read the Location tab.

If redirection is the cause, decide which copy is authoritative. Do not merge blindly. Compare file counts and modification dates between the OneDrive folder and the local folder before moving anything. The [difference list method](/guides/missing-files-after-pc-transfer/) gives you a repeatable way to compare both sides before you copy.

## Verify the copy actually completed

A migration copy that stops at 80 percent leaves folders present but empty. Check free space on the destination, then review the copy log. If you used robocopy, the log records skipped files and errors:

```cmd
robocopy "D:\Users\OldName" "C:\Users\NewName" /E /COPYALL /XJ /R:1 /W:1 /LOG:C:\temp\migration.log /TEE
findstr /I "ERROR FAILED Skipped" C:\temp\migration.log
```

`/XJ` excludes junction points, which prevents loops and duplicate copies. `/COPYALL` preserves permissions and timestamps. If the log shows access denied errors, the source files were locked or the account lacked rights. If it shows skipped files, a filter or the `/XO` switch excluded them.

For AppData, confirm hidden folders were included. Explorer's copy dialog skips hidden items unless you enable Show hidden items first. Robocopy copies them by default, but only if the path is correct:

```cmd
dir /a "C:\Users\NewName\AppData\Roaming"
dir /a "C:\Users\NewName\AppData\Local"
```

If AppData is empty, check whether the copy targeted `C:\Users\OldName\AppData` while the active profile is `C:\Users\NewName`. This is common when the account name changed during setup. The guide on [copying a user profile to a new PC](/guides/missing-files-after-pc-transfer-copy-user-profile-to-new-pc-1794652082-2/) covers the profile rename case in detail.

## Safe repair steps

1. Back up the current state first. Create a folder such as `C:\MigrationBackup` and copy the existing (possibly empty) Desktop, Documents, and AppData folders into it, or create a restore point with `SystemPropertiesProtection.exe`.
2. Stop OneDrive syncing temporarily so it does not overwrite files during the repair. Right-click the tray icon and choose Pause syncing.
3. Copy the missing data into the path the registry actually points to. If the registry points to `C:\Users\NewName\Documents`, copy there; if it points to OneDrive, copy there.
4. For AppData, copy `Roaming` and `Local` separately. Do not copy `LocalLow` unless an application specifically requires it. Close applications before copying AppData to avoid locked files.
5. If permissions block access, take ownership of the copied folder and grant the new account full control:

```cmd
takeown /F "C:\Users\NewName\Documents" /R /D Y
icacls "C:\Users\NewName\Documents" /grant "NewName:(OI)(CI)F" /T
```

6. Restart Explorer with `taskkill /f /im explorer.exe` then `start explorer.exe` so the shell reloads the folder paths.

### Verification pass condition

The repair is complete when all of these are true: the registry `User Shell Folders` paths match the folders you copied into; `dir /a` on Desktop, Documents, and AppData shows the expected file counts; File Explorer opens each folder without an access denied prompt; and OneDrive shows no sync errors after you resume syncing. If any folder still opens empty, return to the triage table rather than copying again.

### Rollback

If the repair makes things worse, close Explorer, restore the backed-up folders from `C:\MigrationBackup` to their original locations, and restore the registry values you recorded earlier. If you exported the registry keys before editing, double-click the `.reg` file to restore them. Do not delete the backup until you have confirmed the verification pass condition on a reboot.

## FAQ

### Why are Desktop and Documents empty after a Windows migration even though the files exist on the old drive?

Because the copy landed in a folder the new profile does not use. Check `C:\Users` for a second profile folder and compare it with the `User Shell Folders` registry path. Copy the data into the path Windows actually reads, or correct the registry value if the profile name changed.

### Where did AppData go after the transfer?

AppData is hidden, so Explorer copy operations skip it unless hidden items are shown. It may also have been copied to the wrong profile folder. Run `dir /a` on both `AppData\Roaming` and `AppData\Local` to confirm, then copy the missing subfolders with applications closed.

### Can OneDrive cause missing folders after migration?

Yes. Known Folder Move redirects Desktop, Documents, and Pictures to the OneDrive folder. If your files were copied to the local profile, the redirected folder appears empty. Check the Location tab on each folder and the registry values before copying anything.

### Is it safe to copy AppData from the old PC?

Copying `Roaming` and `Local` is generally safe when applications are closed, but some settings reference the old machine or old account SID. Copy AppData after the core folders are verified, and keep a backup so you can roll back if an application misbehaves.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

If the folders are present but the copy keeps failing, review [why user folders stay empty after the first copy](/guides/missing-files-after-pc-transfer-files-not-copied-to-new-computer-1794645662-1/). For migrations involving multiple drives, network shares, or domain profiles, the [diagnostic kit](/diagnostic-kit/) provides structured checks. If you need hands-on help with a complex environment, you can [request a consultation](/#consult).
