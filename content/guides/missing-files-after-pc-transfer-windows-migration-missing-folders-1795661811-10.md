---
title: "Windows Migration Missing Folders: How to Verify and Restore User Profile Folders"
description: "After a PC-to-PC migration, your Desktop, Documents, or AppData folders are missing. Follow these steps to verify the copy and restore your user profile folders."
seo_title: "Windows Migration Missing Folders: How to Verify and Restore User Profile Folders"
seo_description: "After a PC-to-PC migration, your Desktop, Documents, or AppData folders are missing. Follow these steps to verify the copy and restore your user profile folders."
keywords:
  - "windows migration missing folders"
date: 2026-12-02T09:00:18+08:00
publishDate: 2026-12-02T09:00:18+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You migrated from one Windows PC to another, but now your Desktop, Documents, or AppData folders are missing—this happens when the transfer skips user profile folders. Here's how to diagnose and fix it.

## Check the Source and Destination Paths

First, confirm where the folders should be. On the new PC, open File Explorer and navigate to C:\Users\[YourUsername]. Look for Desktop, Documents, and AppData. If they're absent, the migration didn't copy them. Next, check the source PC (or the backup drive) at the same path. If the folders exist there, the issue is with the transfer method, not data loss.

## Verify Hidden Items and Permissions

AppData is a hidden folder by default. In File Explorer, go to View > Show > Hidden items. If AppData appears now, it was simply hidden, not missing. Also, right-click the user folder, choose Properties > Security, and ensure your account has read access. If not, take ownership or adjust permissions.

## Run a Verification Test

Create a test file on the source PC's Desktop, then manually copy it to the new PC's Desktop. If it transfers, the connection works. Then check whether the migration tool logged errors—many skip folders with long paths or special characters. This is a common cause of **windows migration missing folders**.

## Rollback and Recovery

If folders are still missing, don't overwrite anything. Use the original migration tool's rollback feature if available, or recopy the folders manually via USB or network. For AppData, copying while logged into the same user account can cause conflicts—log in as another admin or use safe mode.

If you're unsure, [ask for help](/#consult) before making changes.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")
