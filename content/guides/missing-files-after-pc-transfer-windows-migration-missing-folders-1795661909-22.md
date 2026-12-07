---
title: "Windows Migration Missing Folders: When User Profile Folders Don't Appear"
description: "Fix windows migration missing folders after PC-to-PC transfer. Learn to check profile paths, hidden items, and restore Desktop, Documents, and AppData folders."
seo_title: "Windows Migration Missing Folders: Fix Missing User Profile Folders"
seo_description: "Fix windows migration missing folders after PC-to-PC transfer. Learn to check profile paths, hidden items, and restore Desktop, Documents, and AppData folders."
keywords:
  - "windows migration missing folders"
date: 2026-12-07T09:00:20+08:00
publishDate: 2026-12-07T09:00:20+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You finished a PC-to-PC migration, but Desktop, Documents, or AppData folders are not present on the new computer.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the actual profile path

Open File Explorer and paste `C:\Users` into the address bar. You should see a folder named after your old account. If it is missing, the migration likely copied data into a temporary or default profile. Look for folders named like `Default`, `Public`, or a duplicate of your username with a suffix. If your files are inside one of those, the migration used the wrong destination path. The fix is to move the contents into the correct profile folder, not to re-run the entire transfer.

## Reveal hidden and system folders

AppData is hidden by default. In File Explorer, open View > Show > Hidden items. Then check `C:\Users\YourName\AppData`. If AppData exists but appears empty, the copy skipped hidden system files. This is a common cause of **windows migration missing folders**. You can recover AppData from the old PC or a backup by copying the entire folder while logged into the new account.

## Verification test

Create a test file on the old PC's Desktop, then compare it on the new PC. If it does not appear, the migration did not map the Desktop folder correctly. Also open Command Prompt and run `dir C:\Users\YourName /a` to list all items, including hidden ones. A missing Desktop or Documents entry confirms the profile folder was not transferred.

## Rollback and recovery

Before moving anything, create a restore point. If folders are still missing, reconnect the old drive or backup and copy the user profile folders manually into `C:\Users\YourName`. Do not delete the old profile until the new one is verified. For a guided diagnosis, [ask for help](/#consult).
