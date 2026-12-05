---
title: "User Profile Folders Missing After Copy to New PC: A Focused Fix"
description: "Desktop, Documents, or AppData folders missing after copying your user profile to a new PC? Follow these checks to diagnose and restore the expected outcome."
seo_title: "Copy User Profile to New PC: Fix Missing Desktop, Documents, AppData"
seo_description: "Desktop, Documents, or AppData folders missing after copying your user profile to a new PC? Follow these checks to diagnose and restore the expected outcome."
keywords:
  - "copy user profile to new pc"
date: 2026-12-05T11:00:12+08:00
publishDate: 2026-12-05T11:00:12+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user profile to a new PC, but Desktop, Documents, or AppData folders are missing, and you're stuck before running a controlled diagnosis.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the source profile path and hidden items
On the old PC, open File Explorer and navigate to C:\Users. Confirm your profile folder name. Then enable hidden items via View > Show > Hidden items. Look for Desktop, Documents, and AppData. If AppData is absent, it may have been excluded by default. Result interpretation: if these folders exist but were hidden, the copy likely skipped them because hidden items were not selected.

## Verify the copy method and exclusions
If you used File Explorer drag-and-drop or a basic copy command, hidden and system folders are often omitted. Check whether your copy tool had filters like "skip hidden" or "exclude system files." Result interpretation: any active exclusion explains missing AppData and possibly Desktop or Documents if they were marked hidden.

## Run a verification test
On the new PC, open Command Prompt and run: dir C:\Users\YourName /a. This lists all items including hidden. If Desktop, Documents, or AppData are missing from the output, the copy truly omitted them. Next, compare folder counts between old and new profiles using: dir C:\Users\YourName /a /s | find /c "Directory". A lower count on the new PC confirms incomplete transfer.

## Recovery and rollback
Do not delete the source profile. Re-copy the missing folders manually with hidden items visible, or use a transfer tool that includes hidden and system files. If you already changed settings on the new PC, create a restore point first. For a controlled recovery, consider copying the entire profile folder while logged into a different admin account to avoid file locks.

When you need a guided diagnosis for why your migration misses user profile folders, [ask for help](/#consult). To avoid this next time, use a method that explicitly includes hidden items when you **copy user profile to new pc**.
