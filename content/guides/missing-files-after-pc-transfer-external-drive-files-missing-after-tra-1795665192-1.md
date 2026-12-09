---
title: "External Drive Files Missing After Transfer: Verifying the Copy Completed"
description: "First copy finished but user folders are missing on the new PC? Check file counts, hidden items, and copy logs to confirm whether the transfer actually completed."
seo_title: "External Drive Files Missing After Transfer: Verifying the Copy Completed"
seo_description: "First copy finished but user folders are missing on the new PC? Check file counts, hidden items, and copy logs to confirm whether the transfer actually completed."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-09T09:00:17+08:00
publishDate: 2026-12-09T09:00:17+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to an external drive, the progress bar finished, but the folders are missing on the new PC. Before assuming data loss, confirm whether the copy actually completed or only appeared to.

## Check the source and destination counts

On the old PC, open the external drive and navigate to the folder where you saved the user folders. Right-click the folder, choose Properties, and note the total file count and size. Then compare that to the original user folder on the old PC. A large gap means the copy stopped early, often because of a path length limit or a locked file.

Next, on the new PC, open the destination folder. If it is empty or missing subfolders, the transfer did not finish. If the folder exists but files are absent, check whether hidden items are enabled: in File Explorer, View > Show > Hidden items. User folders like AppData are hidden by default and may be present but invisible.

## Run a verification test

Create a small test folder on the old PC with three files. Copy it to the external drive, then to the new PC. If the test files appear, the drive and cable are fine and the issue is specific to the original copy. If they do not appear, try a different USB port or cable before retrying the full transfer.

## Rollback and recovery

Do not delete anything from the old PC or the external drive until you confirm the new PC has the expected files. If the copy was incomplete, recopy the missing folders rather than moving them. For persistent **external drive files missing after transfer** cases, keep the original drive untouched and seek a guided diagnosis.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult) if the counts still do not match after a second copy attempt.
