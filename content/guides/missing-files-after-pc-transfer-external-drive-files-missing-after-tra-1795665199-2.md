---
title: "External Drive Copy Incomplete: Why Files Are Missing After a PC Transfer"
description: "External drive shows fewer files than the source after a PC-to-PC transfer? Learn how to diagnose and fix an incomplete copy, verify the result, and recover missing files."
seo_title: "External Drive Files Missing After Transfer: Fix an Incomplete Copy"
seo_description: "External drive shows fewer files than the source after a PC-to-PC transfer? Learn how to diagnose and fix an incomplete copy, verify the result, and recover missing files."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-09T11:00:14+08:00
publishDate: 2026-12-09T11:00:14+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

## Troubleshooting

You copied your user folders to an external drive during a PC-to-PC migration, but now the drive shows fewer files than the source. Start by confirming the copy is truly incomplete, not just hidden. Open File Explorer, enable hidden items, and compare the total file count and size of the source user folders against the external drive. If the drive shows fewer files or a smaller total size, the copy stopped early. Next, check for a partial folder structure: open the destination and look for empty subfolders like Desktop, Documents, or AppData. An empty folder with the correct name means the copy created the container but failed to write the contents. Also check the drive's free space and file system; a FAT32 drive cannot hold files larger than 4 GB, which causes silent skips. Run a verification test: copy one small folder from the source to a new folder on the drive, then compare file counts. If that works, the issue is likely a single large file or a permissions error during the original transfer. For recovery, do not overwrite the existing copy. Instead, reconnect the source PC or original drive and re-copy only the missing folders to a new destination folder on the external drive. If the source is unavailable, use file recovery software on the external drive before writing anything new. If **external drive files missing after transfer** persists after these checks, the copy log or event viewer may show the exact failure point. For a guided diagnosis, [ask for help](/#consult).

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")
