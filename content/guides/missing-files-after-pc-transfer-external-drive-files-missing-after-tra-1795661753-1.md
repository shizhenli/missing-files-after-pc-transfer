---
title: "External Drive Copy Incomplete: Recovering Files That Never Arrived"
description: "External drive shows fewer files than the source after a PC-to-PC transfer? Diagnose the incomplete copy, verify what actually transferred, and recover the missing files safely."
seo_title: "External Drive Files Missing After Transfer: Fix an Incomplete Copy"
seo_description: "External drive shows fewer files than the source after a PC-to-PC transfer? Diagnose the incomplete copy, verify what actually transferred, and recover the missing files safely."
keywords:
  - "external drive files missing after transfer"
date: 2026-11-28T22:08:58+08:00
lastmod: 2026-11-29T21:23:13+08:00
publishDate: 2026-11-28T22:08:58+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to an external drive during a PC-to-PC migration, and now the drive shows fewer files than the source.

This is the classic incomplete-copy step: the transfer stopped or skipped items before you could diagnose it. Stay calm and work through it in order.

## Confirm what actually copied

Open the external drive and the source folder side by side. Check the item count and total size of each top-level folder (Desktop, Documents, Downloads, Pictures). If the drive shows fewer items or a smaller size, the copy genuinely did not finish. If counts match but files look absent, you may be viewing a hidden-files issue instead.

## Check for a partial or interrupted copy

Look for folders with the same name but a suffix, or files ending in .tmp or .partial. These indicate the copy was cut off. Also confirm the drive has free space at least equal to the source size; a full drive silently stops mid-transfer.

## Build a verification manifest

Do not judge the copy from three files. Build a file list with relative path, size, and last-modified time for every source folder, then compare it with the destination. For important data, generate checksums (for example `Get-FileHash` on Windows) and compare matching files. A complete copy has the same relative paths, counts, sizes, and checksums. Three sample files can only spot-check; they cannot prove the migration complete.

## Roll back and recopy

Do not delete the source. Do not delete the partial destination either: the target may contain the only copy of a file that was removed or changed on the source. Preserve both sides, create a new empty destination folder, reconnect the drive directly to a rear USB port, and recopy one top-level folder at a time. Verify each folder against the manifest before moving to the next. Keep the source and the old partial destination intact until the new copy passes.

If the drive still drops files, stop and include the source manifest, destination manifest, drive model, and connection method in your request. [Ask for help](/#consult) before repeating the copy or deleting either side.
