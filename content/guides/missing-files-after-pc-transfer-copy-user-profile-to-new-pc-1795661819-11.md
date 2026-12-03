---
title: "Migration Misses User Profile Folders: Restoring Desktop, Documents, and AppData"
description: "Fix a Windows PC migration that misses user profile folders like Desktop, Documents, and AppData. Step-by-step checks and verification."
seo_title: "Migration Misses User Profile Folders: Restoring Desktop, Documents, and AppData"
seo_description: "Fix a Windows PC migration that misses user profile folders like Desktop, Documents, and AppData. Step-by-step checks and verification."
keywords:
  - "copy user profile to new pc"
date: 2026-12-02T11:00:10+08:00
publishDate: 2026-12-02T11:00:10+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user profile to a new PC, but now Desktop, Documents, or AppData folders are missing.

## Check the source profile path
On the old PC, open File Explorer and navigate to C:\Users. Confirm your username folder exists and contains Desktop, Documents, and AppData. If AppData is hidden, enable hidden items via View > Show > Hidden items. If these folders are present, the source is intact; the issue is in the copy process.

## Verify the destination profile
On the new PC, go to C:\Users\<YourUsername>. Compare the folder list. If Desktop or Documents are absent, the copy likely skipped them due to permissions or hidden attributes. Right-click the destination folder, choose Properties > Security, and ensure your account has Full control. If AppData is missing, it may have been excluded because it is hidden by default.

## Perform a controlled copy
Use File Explorer to copy the entire user profile folder from the old PC to an external drive, then paste it into C:\Users on the new PC. When prompted, choose 'Replace the files in the destination.' This ensures hidden folders like AppData are included. Avoid using Windows Easy Transfer or third-party tools that may filter folders.

## Verification test
Open a new File Explorer window and navigate to C:\Users\<YourUsername>\Desktop. Create a test text file. Then check Documents and AppData\Roaming. If all three locations are accessible and the test file appears, the profile is restored.

## Rollback note
If the copy fails or overwrites existing data, restore from a backup or use System Restore on the new PC to revert to a previous state. Always keep a backup of the original profile before retrying.

For a guided diagnosis of why your **copy user profile to new pc** step missed folders, [ask for help](/#consult).

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")
