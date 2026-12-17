---
title: "External Drive Shows Fewer Files Than Source After Transfer: Fixing an Incomplete Copy"
description: "External drive shows fewer files than the source after a PC-to-PC transfer? Diagnose the incomplete copy with file counts, hidden items, and a verification test."
seo_title: "External Drive Shows Fewer Files Than Source: Incomplete Copy Fix"
seo_description: "External drive shows fewer files than the source after a PC-to-PC transfer? Diagnose the incomplete copy with file counts, hidden items, and a verification test."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-17T11:00:14+08:00
publishDate: 2026-12-17T11:00:14+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

## Troubleshooting

You copied your user folders to an external drive as part of a PC-to-PC migration, but the drive now shows fewer files than the source. Before assuming data loss, check whether the copy actually finished. Open File Explorer, right-click the source user folder, choose Properties, and note the total file count. Do the same on the external drive copy. A lower count on the drive means the transfer stopped early, often because a path exceeded the drive's file system limits or a file was locked. Next, enable hidden items in View and compare folder counts at the top level; if the source has folders the drive lacks, the copy was interrupted, not filtered. Also confirm the drive's format: right-click the drive, choose Properties, and check whether it is exFAT or FAT32. FAT32 cannot hold files larger than 4 GB, so a single oversized file can halt the whole copy. Run a verification test: create a small text file in the source folder, copy it to the drive, and confirm it appears. If it does, the connection and permissions are fine and the earlier copy simply did not complete. For recovery, do not delete the source. Re-run the copy with a tool that logs errors, such as robocopy in a Command Prompt, and review the log for skipped files. If the drive shows fewer files than expected and you cannot identify why, [Ask for help](/#consult) before formatting or overwriting anything. This is the classic **external drive files missing after transfer** pattern: the copy is incomplete, not erased.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")
