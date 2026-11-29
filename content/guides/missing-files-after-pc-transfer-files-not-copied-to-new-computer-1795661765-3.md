---
title: "Files Not Copied to New Computer: Fixing an Incomplete First Copy"
description: "First copy finished but user folders are empty on the new PC? Check hidden items, copy scope, and profile paths, then verify and recover safely."
seo_title: "Files Not Copied to New Computer: Fix an Incomplete First Copy"
seo_description: "First copy finished but user folders are empty on the new PC? Check hidden items, copy scope, and profile paths, then verify and recover safely."
keywords:
  - "files not copied to new computer"
date: 2026-11-29T11:00:08+08:00
publishDate: 2026-11-29T11:00:08+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You finished the first copy to your new PC, but when you open File Explorer, your user folders and files are simply not there.

## Check what was actually copied

Open the destination drive or folder on the new PC and enable hidden items (View > Show > Hidden items). If you see only a few top-level folders but no Documents, Desktop, or Downloads inside your user profile, the copy likely skipped the user-profile contents. Confirm the source path: it should be C:\Users\<your name>, not just C:\Users. If the destination contains a folder named after your old PC but not your files, the copy may have targeted the wrong level.

## Check copy scope and permissions

Right-click the source user folder, choose Properties, and compare the item count with the destination. A large mismatch means the copy was incomplete. Also check whether OneDrive was redirecting Desktop, Documents, or Pictures: if those folders show a cloud icon, the real files may live under C:\Users\<your name>\OneDrive. Copy from that location instead. If access was denied during the copy, run the copy again as administrator or take ownership of the source folder first.

## Verification test

Create a test file on the old PC inside Documents, copy it manually to the same relative path on the new PC, and confirm it appears. If it does, your earlier copy missed that folder; re-copy the missing user folders. If it does not, permissions or the destination path are still wrong.

## Rollback and recovery

Do not delete anything on the old PC until the new copy is verified. If files were overwritten, restore them from File History or a previous backup before retrying. For a structured diagnosis of why **files not copied to new computer**,

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult).
