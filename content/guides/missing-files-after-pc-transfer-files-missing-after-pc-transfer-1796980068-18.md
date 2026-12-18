---
title: "User Folders Empty After PC Transfer: Checking Hidden Files and Copy Scope"
description: "A practical guide to fix empty user folders after a PC transfer by checking hidden files and copy scope, with a verification test and rollback note."
seo_title: "User Folders Empty After PC Transfer? Check Hidden Files and Copy Scope"
seo_description: "A practical guide to fix empty user folders after a PC transfer by checking hidden files and copy scope, with a verification test and rollback note."
keywords:
  - "files missing after pc transfer"
date: 2026-12-18T09:00:17+08:00
publishDate: 2026-12-18T09:00:17+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

**files missing after pc transfer**. You copied your user folders to the new PC, but now the folders appear empty or some files are missing after a pc transfer.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check hidden files and folders first
Open File Explorer on the new PC, go to View > Show, and enable Hidden items. Then open your user folder (C:\Users\YourName) and look inside Desktop, Documents, and Downloads. If files appear now, they were hidden by default—likely because the copy preserved attributes. If the folders are still empty, continue.

## Confirm the copy scope
Right-click the source folder on the old PC, choose Properties, and note the size and item count. Do the same on the destination folder. A large difference means the copy did not include subfolders or skipped files. Check whether you copied the folder itself or only its contents. Copying only visible files will miss hidden system files and subfolders.

## Verification test
Create a small test file on the old PC inside Documents, copy the entire Documents folder again to the new PC, and confirm the test file appears. If it does, your original copy was incomplete. If it does not, the destination path may be wrong—verify you are looking at C:\Users\YourName\Documents, not a redirected OneDrive folder.

## Rollback and recovery
Before retrying, do not delete the original files. If the new copy overwrote something, restore from File History or a backup. Then use a robust copy method such as robocopy with /E to include empty and hidden subdirectories.

If these checks do not restore your files, [Ask for help](/#consult) for a controlled diagnosis.
