---
title: "External Drive Copy Incomplete: Restoring Missing Files After a PC Transfer"
description: "Fix an incomplete external drive copy after a PC-to-PC transfer. Check file counts, hidden items, and use a verification test to restore missing files."
seo_title: "External Drive Copy Incomplete: Restoring Missing Files"
seo_description: "Fix an incomplete external drive copy after a PC-to-PC transfer. Check file counts, hidden items, and use a verification test to restore missing files."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-19T09:00:19+08:00
publishDate: 2026-12-19T09:00:19+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

**external drive files missing after transfer**. You copied your user folders to an external drive during a PC-to-PC migration, but the drive now shows fewer files than the source. Let's diagnose why the external drive copy is incomplete before you change anything.

## Check the copy method and file counts

First, confirm how the transfer was done. If you used drag-and-drop in File Explorer, the copy may have stopped on a long path or a locked file. Open the source user folder, right-click, and choose Properties to note the total file count. Do the same on the external drive copy. A lower count on the drive is your first concrete sign of an incomplete copy.

## Look for hidden and system files

In File Explorer, enable hidden items and protected operating system files. User folders like AppData are hidden by default. If AppData or similar folders are absent from the drive but present in the source, the copy skipped hidden content. This is common when copying only visible folders.

## Run a verification test

Create a small test folder in the source with three files, copy it to the external drive, then compare counts. If the test copy matches, the drive and connection are fine, and the original transfer likely failed on specific files. If the test copy also loses files, check the drive's free space and cable connection.

## Rollback and recovery note

Do not delete the source folders. Re-copy the missing folders using a tool that reports errors, such as Robocopy, and keep the original drive untouched until the counts match. If files are still missing from the external drive after transfer, stop and document the exact folders affected.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

For a controlled diagnosis of your specific folder set, [Ask for help](/#consult).
