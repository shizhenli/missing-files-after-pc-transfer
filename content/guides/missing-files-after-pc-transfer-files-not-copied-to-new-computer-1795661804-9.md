---
title: "Files Not Copied to New Computer: Diagnosing a Silent First-Copy Failure"
description: "First copy finished but user folders are missing on the new PC? Run these targeted checks to confirm whether files were skipped, hidden, or redirected, then restore them."
seo_title: "Files Not Copied to New Computer: Fix a Silent Copy Failure"
seo_description: "First copy finished but user folders are missing on the new PC? Run these targeted checks to confirm whether files were skipped, hidden, or redirected, then restore them."
keywords:
  - "files not copied to new computer"
date: 2026-12-01T11:00:12+08:00
publishDate: 2026-12-01T11:00:12+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

## Check the copy log and source paths

You copied your user folders to the new PC, the progress bar finished, but Desktop, Documents, or Downloads are empty. Before recopying anything, confirm what the first copy actually did. Open File Explorer on the new PC, navigate to the destination folder, and enable View > Show > Hidden items. If the folders appear only when hidden items are shown, the copy succeeded but attributes were carried over; clear the hidden attribute on the parent folder and recheck. Next, compare the source path you selected with the destination. If you copied C:\Users\YourName but pasted into C:\Users\YourName on the new PC, Windows may have merged folders and skipped same-named files. Check the copy log if you used a tool that writes one, and look for skipped, access denied, or path-too-long entries. A log showing zero bytes copied for a folder means the source path was wrong or the folder was a junction, not real data.

## Run a verification test

Create a small test folder on the old PC with one text file inside. Copy it to the same destination you used before. If the test file appears, the destination is writable and the earlier failure was path-specific. If it does not appear, the destination is redirected, read-only, or on a drive that disconnected mid-copy. This confirms whether **files not copied to new computer** because of a destination problem rather than a source problem.

## Recovery note

Do not delete the old PC's user folders until the new copy is verified. If the first copy merged folders, restore from the old PC by copying each subfolder individually into a fresh destination folder, then move it into place. If access was denied, take ownership of the source folder before retrying. For a guided diagnosis of your specific paths,

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult).
