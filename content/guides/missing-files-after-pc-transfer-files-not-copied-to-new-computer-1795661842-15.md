---
title: "Why Your First Copy Leaves Files Behind on the Old PC"
description: "Your first copy finished, but user folders are missing on the new PC. Learn how to check the source, interpret copy results, and verify the transfer."
seo_title: "Files Not Copied to New Computer: Fixing the Incomplete First Copy"
seo_description: "Your first copy finished, but user folders are missing on the new PC. Learn how to check the source, interpret copy results, and verify the transfer."
keywords:
  - "files not copied to new computer"
date: 2026-12-04T11:00:12+08:00
publishDate: 2026-12-04T11:00:12+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to the new PC, but when you open File Explorer, Documents, Desktop, and Pictures are empty or absent.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the source before copying again

On the old PC, open File Explorer and navigate to C:\Users\<your-username>. Right-click each user folder (Desktop, Documents, Downloads, Pictures) and choose Properties. Under the General tab, compare the Size and Contains values with what you see on the new PC. If the source folder shows a size but the destination folder shows 0 bytes or does not exist, the copy never wrote those files. If the source itself shows 0 bytes, the files were stored elsewhere (often OneDrive) and you must copy from that location instead.

## Interpret the copy result correctly

A progress bar reaching 100% does not guarantee every file was transferred. Re-run the copy and watch for skipped items, access-denied messages, or a prompt to merge folders. If Windows asks whether to merge or replace, choose merge and confirm that subfolders appear afterward. A silent skip usually means the destination path was wrong or a folder name differed by one character.

## Verification test

After copying, open the new PC's user folder and count the top-level folders. Then open Documents and confirm at least one known file is present and opens. Compare the total size of the copied folder against the source Properties value; a large mismatch means **files not copied to new computer** and the transfer must be repeated with the correct source path.

## Rollback and recovery

Do not delete anything from the old PC until verification passes. If the copy is incomplete, recopy from the original source rather than from the partial destination, which may contain truncated files. For a guided diagnosis, [ask for help](/#consult).
