---
title: "External Drive Copy Incomplete: Why Files Are Missing After PC Transfer"
description: "Fix an incomplete external drive copy after PC transfer: check hidden files, verify folder counts, and recover missing files with a controlled diagnosis."
seo_title: "External Drive Copy Incomplete: Restore Missing Files After Transfer"
seo_description: "Fix an incomplete external drive copy after PC transfer: check hidden files, verify folder counts, and recover missing files with a controlled diagnosis."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-16T09:00:17+08:00
publishDate: 2026-12-16T09:00:17+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to an external drive during a PC-to-PC migration, but the drive now shows fewer files than the source.

## Confirm the copy is actually incomplete

First, compare folder counts, not just the top-level view. Open the source user folder, right-click Properties, and note the file count. Do the same on the external drive copy. A lower count means files are genuinely missing, not just hidden.

Next, check for hidden items. In File Explorer, enable View > Hidden items. If the count matches after unhiding, the files were copied but marked hidden. If the count still differs, continue.

## Check the copy method and drive health

Review how the transfer was done. A drag-and-drop that was interrupted, or a copy that hit a file-path-too-long error, often leaves folders partially populated. Look for a skipped-files dialog you may have dismissed.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

Run a quick drive check: open Command Prompt as administrator and run chkdsk X: /f, replacing X with the external drive letter. If errors are reported, the drive may have dropped files during writing.

## Verification test

Create a small test folder on the source with three files, copy it to the external drive, and confirm all three appear. If they do, the drive is writable and the original copy was likely interrupted. If they do not, stop using the drive for recovery.

## Rollback and recovery

Do not delete the source folders. Re-copy the missing user folders using a tool that logs skipped files, such as robocopy /MIR with a log file. If the **external drive files missing after transfer** persist after a clean re-copy, the drive itself may be failing. For a guided diagnosis, [Ask for help](/#consult).
