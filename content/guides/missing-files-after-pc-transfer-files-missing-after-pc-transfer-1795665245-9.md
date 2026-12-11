---
title: "User Folders Absent on the New PC: Diagnosing a Partial Windows Migration"
description: "Files missing after PC transfer on Windows? Diagnose an incomplete user-folder copy with exact checks, a verification test, and a safe rollback step."
seo_title: "Files Missing After PC Transfer: Diagnose a Partial Windows Migration"
seo_description: "Files missing after PC transfer on Windows? Diagnose an incomplete user-folder copy with exact checks, a verification test, and a safe rollback step."
keywords:
  - "files missing after pc transfer"
date: 2026-12-11T11:00:12+08:00
publishDate: 2026-12-11T11:00:12+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to the new Windows PC, the first copy finished, but Desktop, Documents, or Downloads are absent on the destination.

## Confirm what actually landed on the new PC

Open File Explorer on the new machine and go to C:\Users. You should see a folder named after your old account. Open it and compare the subfolder list against the source PC: Desktop, Documents, Downloads, Pictures, Music, Videos. If the account folder exists but some subfolders are missing, the copy was partial, not failed. If the account folder itself is absent, the copy went somewhere else, often to a folder with a suffix like YourName-PC or into a redirected location such as OneDrive.

## Check the source before copying again

On the old PC, right-click each user folder, choose Properties, and read the Location field. If it points into OneDrive or another path, copying C:\Users\YourName copied a shell folder, not your data. Also check whether the folder shows a shortcut arrow, which means it is redirected. Copy from the real location shown in Properties.

## Verification test

Create a new text file in Documents on the old PC, then copy that folder again to the new PC. If the test file appears, your copy path is correct and the earlier run simply skipped files. If it does not appear, the destination path is wrong.

## Rollback note

Do not delete anything on the old PC until the new copy is verified. Keep the original user folder intact as your recovery source, and remove only the incomplete duplicate on the new PC before retrying.

If the folders still do not appear after these checks, the cause is usually a redirected profile path.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult) to confirm the correct source location before you run another copy, so **files missing after pc transfer** does not repeat.
