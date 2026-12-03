---
title: "External Drive Shows Fewer Files Than the Source: Fixing an Incomplete Copy"
description: "External drive shows fewer files than the source after a PC-to-PC transfer? Run these checks, interpret the results, and recover the missing copy."
seo_title: "External Drive Files Missing After Transfer: Incomplete Copy Fix"
seo_description: "External drive shows fewer files than the source after a PC-to-PC transfer? Run these checks, interpret the results, and recover the missing copy."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-03T11:00:14+08:00
publishDate: 2026-12-03T11:00:14+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to an external drive during a PC-to-PC migration, but the drive now shows fewer files than the source.

## Confirm what is actually missing
Open File Explorer, right-click the source user folder, choose Properties, and note the file count and size. Do the same on the external drive copy. A smaller count means the copy stopped early; an equal count with a larger source size often means hidden files or folders were skipped. Turn on hidden items in View to check for AppData and similar folders.

## Check the copy log and free space
If you used a copy tool, open its log for errors such as access denied, path too long, or skipped items. Then check the external drive's free space against the source size. Less free space than the source size explains a partial copy; enough free space points to a permissions or path-length problem instead.

## Run a verification test
Create a small test folder in the source with three files, copy it to the external drive, and compare counts. If the test copies fully, the original transfer was interrupted rather than blocked. If it also fails, the drive or connection is the likely cause.

## Recover the missing copy
Do not delete the source. Reconnect the drive to a stable USB port, recopy only the missing folders, and keep the original source until the counts match. If the drive shows errors during recopy, stop and image it before further writes. This is the safe rollback point for **external drive files missing after transfer**.

If the counts still differ after a clean recopy,

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult) before making more changes.
