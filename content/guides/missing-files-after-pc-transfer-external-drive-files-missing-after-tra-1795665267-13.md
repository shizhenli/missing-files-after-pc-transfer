---
title: "External Drive Files Missing After Transfer: Verifying the Copy and Recovering What Is Missing"
description: "External drive files missing after transfer? Check copy completion, verify folder contents, and recover missing files with this step-by-step fix for Windows PC-to-PC migrations."
seo_title: "External Drive Files Missing After Transfer: Fix the Incomplete Copy"
seo_description: "External drive files missing after transfer? Check copy completion, verify folder contents, and recover missing files with this step-by-step fix for Windows PC-to-PC migrations."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-13T09:00:17+08:00
publishDate: 2026-12-13T09:00:17+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You finished copying your user folders to an external drive, moved it to the new PC, and now the folders or files are absent. This is a common incomplete-copy symptom, and you can diagnose it without panic.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the Copy Log and Free Space

First, confirm the copy actually finished. In File Explorer, open the external drive, right-click the destination folder, and choose Properties. Compare the item count and size to the source folder on the old PC. If the destination shows fewer files or a smaller size, the copy stopped early. Also check free space on the external drive: a full drive silently skips remaining files.

## Verify Hidden and System Files

User folders like Desktop, Documents, and AppData often contain hidden files. On the new PC, open File Explorer, go to View, and enable Hidden items. Then navigate to the copied user folder. If the folder appears empty but Properties shows a size, the files are hidden rather than missing. This is normal for AppData and does not mean data loss.

## Run a Verification Test

Create a small test file on the old PC, copy it to the external drive, then open it on the new PC. If the test file appears, the drive and connection work; the issue is the original copy scope. If it does not appear, the drive may have a file system error. Run chkdsk on the external drive from an elevated Command Prompt: chkdsk X: /f (replace X with the drive letter).

## Rollback and Recovery Note

Do not delete the source folders on the old PC until you confirm the new PC has everything. If files are still absent, recopy the specific user folders using a tool that preserves hidden items, or restore from a backup. For **external drive files missing after transfer**, stop overwriting the drive and document what is missing before retrying. If the diagnosis stalls, [ask for help](/#consult) with your folder list and copy log.
