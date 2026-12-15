---
title: "Windows Migration Missing Folders: Diagnosing Empty User Profile Folders Before You Copy Again"
description: "Desktop, Documents, or AppData folders missing after a PC-to-PC migration? Follow these checks to diagnose the incomplete copy and restore your user profile folders."
seo_title: "Windows Migration Missing Folders: Fix Empty Desktop, Documents, AppData"
seo_description: "Desktop, Documents, or AppData folders missing after a PC-to-PC migration? Follow these checks to diagnose the incomplete copy and restore your user profile folders."
keywords:
  - "windows migration missing folders"
date: 2026-12-15T11:00:12+08:00
publishDate: 2026-12-15T11:00:12+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You finished a Windows PC-to-PC migration, but when you open your new profile, Desktop, Documents, or AppData folders are simply not there. Before you copy anything else, run a controlled diagnosis so you know whether the data was skipped, hidden, or left behind.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the source profile path first

On the old PC, open File Explorer and paste this into the address bar: C:\Users. Confirm your old username folder exists and is not just a shortcut. Then open it and check for Desktop, Documents, and AppData. If AppData is absent, enable hidden items via View > Show > Hidden items. Result: if the folders appear only after enabling hidden items, the migration tool skipped hidden content, not your files.

## Compare folder sizes, not just folder names

Right-click each user folder on the old PC, choose Properties, and note the size. Do the same on the new PC. A Documents folder showing 0 bytes or a few kilobytes on the new machine means the copy created the folder shell but not the contents. That points to a partial transfer, often caused by permissions or an interrupted job.

## Run a verification test

Create a small test file in the old Desktop folder, then repeat only that folder's copy to the new PC. If the test file arrives, your migration path works and the earlier job was incomplete. If it does not, the destination profile is redirecting or blocking writes.

## Rollback and recovery note

Do not delete the old drive or profile until the new PC passes this test. If folders are still absent, stop copying and preserve the source. For a guided review of your **windows migration missing folders** case, [Ask for help](/#consult).
