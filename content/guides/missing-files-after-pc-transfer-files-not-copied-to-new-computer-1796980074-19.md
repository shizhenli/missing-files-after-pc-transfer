---
title: "Files Not Copied to New Computer: Fixing a Silent Partial Copy"
description: "Your first PC-to-PC copy finished, but user folders are missing on the new computer. Diagnose a silent partial copy with file counts, hidden items, and a recovery step."
seo_title: "Files Not Copied to New Computer: Fix a Silent Partial Copy"
seo_description: "Your first PC-to-PC copy finished, but user folders are missing on the new computer. Diagnose a silent partial copy with file counts, hidden items, and a recovery step."
keywords:
  - "files not copied to new computer"
date: 2026-12-18T11:00:13+08:00
publishDate: 2026-12-18T11:00:13+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You finished the first copy from your old PC to the new one, but when you open File Explorer, your user folders are simply not there. This is a common case of **files not copied to new computer** because the copy job ended early without an error. Here is how to confirm what happened and restore your folders.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the source and destination counts

On the old PC, open Command Prompt and run `dir /s /a C:\Users\YourName` (replace YourName). Note the total file count. On the new PC, run the same command against the destination folder. If the destination count is much lower, the copy did not complete. Also check that hidden items are visible: in File Explorer, open View > Show > Hidden items. If your user folders appear only after enabling hidden items, the copy likely skipped them.

## Verify the copy log or history

If you used a migration tool or robocopy, open its log. Look for lines like "ERROR 5 (Access is denied)" or "The process cannot access the file." Those lines mean the tool skipped locked or protected folders. If you used drag-and-drop, there is no log, so rely on the file count comparison above.

## Run a verification test

Create a small test folder on the old PC with one text file inside. Copy it to the same destination on the new PC. If the test folder appears, the destination path is writable and the earlier failure was likely a permissions or locked-file issue. If it does not appear, the destination path itself is wrong.

## Recovery note

Do not delete anything from the old PC yet. Re-run the copy using a tool that reports errors, such as robocopy with `/E /COPYALL /R:1 /W:1 /LOG:copy.log`. If folders still do not appear, stop and [Ask for help](/#consult) before making further changes.
