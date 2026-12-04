---
title: "Files Missing After PC Transfer: Confirming the First Copy Completed"
description: "First copy finished but user folders are empty on the new PC? Check copy logs, compare folder counts, and run a verification test before re-copying."
seo_title: "Files Missing After PC Transfer: Confirm the First Copy Completed"
seo_description: "First copy finished but user folders are empty on the new PC? Check copy logs, compare folder counts, and run a verification test before re-copying."
keywords:
  - "files missing after pc transfer"
date: 2026-12-04T09:00:17+08:00
publishDate: 2026-12-04T09:00:17+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

## Troubleshooting

You copied your user folders to the new Windows PC, the progress bar finished, but Desktop, Documents, or Downloads are empty on the destination. Before re-copying anything, confirm whether the first copy actually completed or only appeared to. Open File Explorer on the new PC and navigate to C:\Users\<your-username>. Check that Desktop, Documents, Downloads, Pictures, and Videos exist as folders, not shortcuts. Then right-click each folder, choose Properties, and note the item count and total size. On the old PC, do the same for the matching folders. If the new counts are zero or far smaller, the copy stopped early or wrote to a different path. Next, review the copy tool's log or the transfer window's summary. A completed job should list the same number of files and bytes as the source. If the log shows skipped files, access-denied errors, or a different destination, that explains the gap. Also confirm you copied from C:\Users\<old-username>, not from a public or redirected folder. Run a verification test: create a small text file in the old PC's Documents folder, copy it manually to the new PC's Documents folder, and confirm it appears. If that works, the folders are writable and the earlier job was incomplete. If it fails, check permissions on the destination folder. For recovery, do not delete the old PC's data or the original transfer drive until the new copy is verified. Re-run the copy to the correct path, then compare counts again. If the counts still differ, [ask for help](/#consult) before making further changes. The goal is to prove the first copy finished, then repeat it cleanly so **files missing after pc transfer** are restored.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")
