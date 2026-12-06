---
title: "Files Missing After PC Transfer: Confirming the Copy Before You Re-Copy"
description: "A practical check for Windows PC-to-PC transfers where the first copy finishes but user folders are absent on the new PC. Verify the source, the copy, and recover safely."
seo_title: "Files Missing After PC Transfer: Confirming the Copy Before You Re-Copy"
seo_description: "A practical check for Windows PC-to-PC transfers where the first copy finishes but user folders are absent on the new PC. Verify the source, the copy, and recover safely."
keywords:
  - "files missing after pc transfer"
date: 2026-12-06T11:00:13+08:00
publishDate: 2026-12-06T11:00:13+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to the new Windows PC, the progress bar finished, but Desktop, Documents, or other folders are simply not there.

## Check the source before anything else

On the old PC, open File Explorer, paste `%USERPROFILE%` in the address bar, and press Enter. Confirm the folders you expect are visible and not empty. Then right-click each folder, choose Properties, and note the size and item count. If a folder shows 0 bytes or 0 files on the source, the transfer did not lose it; it was empty or redirected. Check OneDrive settings too, since known folders may have been moved there.

## Interpret the destination result

On the new PC, open the same `%USERPROFILE%` path. If the folder exists but is smaller than the source, the copy stopped early. If the folder is absent entirely, the copy went to a different path, such as a temp folder or the wrong user profile. Compare the exact folder names and paths; a mismatch means you copied to the wrong location, not that files vanished.

## Run a verification test

Create a small test file on the old PC inside Documents, then copy that single folder again to the new PC. If the test file appears, the transfer method works and the earlier copy was incomplete. If it does not appear, the destination path or permissions are wrong.

## Rollback and recovery note

Do not delete anything on the old PC until the new copy is verified. If the first copy was incomplete, recopy from the original source rather than from the partial destination. Keep the old drive untouched as your rollback point.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

If these checks show the source is intact but the destination still lacks the folders, the issue is in the copy path or method. For a controlled diagnosis of your **files missing after pc transfer** case, [ask for help](/#consult).
