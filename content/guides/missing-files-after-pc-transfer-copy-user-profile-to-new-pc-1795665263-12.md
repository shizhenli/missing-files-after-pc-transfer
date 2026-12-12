---
title: "Copy User Profile to New PC: When Desktop, Documents, and AppData Folders Are Missing"
description: "Troubleshoot missing user profile folders after copying to a new PC. Learn how to check hidden folders, verify permissions, and recover missing Desktop, Documents, and AppData."
seo_title: "Copy User Profile to New PC: Fix Missing Desktop, Documents, and AppData Folders"
seo_description: "Troubleshoot missing user profile folders after copying to a new PC. Learn how to check hidden folders, verify permissions, and recover missing Desktop, Documents, and AppData."
keywords:
  - "copy user profile to new pc"
date: 2026-12-12T11:00:23+08:00
publishDate: 2026-12-12T11:00:23+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user profile to a new PC, but now Desktop, Documents, or AppData folders are missing. This is a common issue when the copy process skips hidden or protected folders.

## Check for Hidden Folders and Permissions

First, open File Explorer on the new PC and navigate to C:\Users\YourUsername. Click View > Show > Hidden items. If AppData appears, the copy included hidden files but they were hidden by default. If not, the copy may have skipped them.

Next, right-click the user folder and choose Properties > Security. Ensure your new account has Full control. If permissions are wrong, you may not see subfolders. Compare with the source PC: the folder should have the same owner and permissions.

## Verify the Copy Method

If you used a manual drag-and-drop, Windows often skips hidden system folders like AppData. Instead, use a tool that preserves attributes, such as Robocopy with /COPYALL. For a proper **copy user profile to new pc**, ensure you include hidden and system files. Check the source PC: are Desktop and Documents present there? If yes, the issue is on the destination side.

## Verification Test

Create a test file on the source PC's Desktop, then copy the Desktop folder again using Robocopy. If the test file appears on the new PC, your method works. If not, the destination path may be incorrect or permissions blocked.

## Rollback and Recovery

Before making changes, create a restore point on the new PC. If folders are still missing, you can recover from the source PC's backup or use File History. If the source PC is unavailable, check for a Windows.old folder on the new PC, which may contain your old profile.

Still stuck?

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult) for a guided diagnosis.
