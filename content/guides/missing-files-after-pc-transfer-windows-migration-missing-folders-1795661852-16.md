---
title: "Windows Migration Missing Folders: Recovering Absent Desktop, Documents, and AppData"
description: "After a PC-to-PC migration, your Desktop, Documents, or AppData folders are missing. Follow these steps to diagnose and recover them."
seo_title: "Windows Migration Missing Folders: Fix Missing User Folders"
seo_description: "After a PC-to-PC migration, your Desktop, Documents, or AppData folders are missing. Follow these steps to diagnose and recover them."
keywords:
  - "windows migration missing folders"
date: 2026-12-05T09:00:18+08:00
publishDate: 2026-12-05T09:00:18+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You migrated from an old Windows PC to a new one, but now your Desktop, Documents, or AppData folders are missing—this happens when the migration skips user profile folders. Here’s how to diagnose and recover them.

## Check the Source Profile Path

On the old PC, open File Explorer and navigate to C:\Users\[YourUsername]. Confirm that Desktop, Documents, and AppData are present. If they are, the issue is with the transfer, not the source. If they are missing there, check for a Windows.old folder or a backup.

## Inspect the Destination Profile

On the new PC, go to C:\Users\[YourUsername]. Look for the same folders. If they are absent, the migration tool likely excluded them. Also check for hidden folders: in File Explorer, enable “Hidden items” on the View tab. AppData is hidden by default, so it may exist but be invisible.

## Verify Folder Redirection

Sometimes folders are redirected to OneDrive or another location. Right-click Desktop or Documents, choose Properties, and check the Location tab. If the path points elsewhere, that explains the absence. You can restore the default location or copy files from the redirected path.

## Run a Verification Test

Create a test file on the old PC’s Desktop, then manually copy it to the new PC’s Desktop. If it appears, the folder exists and the migration simply missed the contents. If the folder itself is missing, create it manually and copy the contents from the old PC.

## Rollback and Recovery

If the migration was incomplete, do not overwrite the new profile. Instead, reconnect the old drive or use a backup to manually copy the missing folders. For AppData, copy only the necessary subfolders (e.g., Roaming) to avoid conflicts.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

If these steps don’t resolve your **windows migration missing folders** issue, [ask for help](/#consult) for a guided diagnosis.
