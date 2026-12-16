---
title: "Files Not Copied to New Computer: Verifying and Restoring Missing User Folders"
description: "First copy finished but user folders are missing on the new PC? Learn how to verify the copy, check hidden folders, and restore missing files after a PC transfer."
seo_title: "Files Not Copied to New Computer? Fix Missing User Folders"
seo_description: "First copy finished but user folders are missing on the new PC? Learn how to verify the copy, check hidden folders, and restore missing files after a PC transfer."
keywords:
  - "files not copied to new computer"
date: 2026-12-16T11:00:12+08:00
publishDate: 2026-12-16T11:00:12+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You finished the first copy to your new PC, but when you open File Explorer, your Desktop, Documents, or entire user folders are missing. This is a common **files not copied to new computer** issue, and it usually means the copy skipped folders rather than deleted them.

## Check the source and destination paths

On the old PC, open File Explorer and navigate to C:\Users\<YourName>. Confirm the folders you expect (Desktop, Documents, Downloads, Pictures) are visible. If they are hidden, enable View > Hidden items. On the new PC, open the same path and compare. If the folders are absent there but present on the source, the copy did not include them. If they are present but empty, the copy started but did not finish.

## Inspect copy logs and hidden items

If you used a copy tool, check its log for skipped or excluded items. Look for messages like "access denied" or "path too long." On the new PC, enable hidden items and show file extensions. Sometimes folders exist but are marked hidden or system. Also check C:\Users\Public and any custom library locations.

## Run a verification test

Create a small test folder on the old PC with one text file. Copy it to the same destination on the new PC using the same method. If the test folder appears, your method works and the issue is specific to certain folders. If it does not appear, the destination path or permissions are blocking the copy.

## Rollback and recovery

Do not delete anything from the old PC yet. If the copy was incomplete, recopy the missing folders directly using File Explorer drag-and-drop or a robocopy command with logging. If space is tight, move rather than copy only after verifying the new PC has the files. For persistent permission errors, take ownership of the source folders before copying again.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

If these checks do not restore your folders, [Ask for help](/#consult) with your copy log and folder paths.
