---
title: "External Drive Copy Incomplete: When the Drive Shows Fewer Files Than the Source"
description: "External drive shows fewer files than the source after a PC-to-PC transfer? Diagnose an incomplete copy with size comparisons, hidden-file checks, and a safe re-copy."
seo_title: "External Drive Copy Incomplete: When the Drive Shows Fewer Files Than the Source"
seo_description: "External drive shows fewer files than the source after a PC-to-PC transfer? Diagnose an incomplete copy with size comparisons, hidden-file checks, and a safe re-copy."
keywords:
  - "external drive files missing after transfer"
date: 2026-11-30T11:00:16+08:00
publishDate: 2026-11-30T11:00:16+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

## Troubleshooting

You copied your user folders to an external drive during a PC-to-PC migration, but the drive now shows fewer files than the source. Before you re-copy anything, confirm whether the copy stopped early or whether files are present but hidden. Right-click the external drive, choose Properties, and compare the total size and file count against the source folder. If the drive is significantly smaller, the copy was interrupted. If the sizes are close but the count differs, hidden or system files are likely being filtered from view. In File Explorer, open View options and enable hidden items and protected operating system files, then recheck the count. Also confirm the drive is formatted with enough free space; a full drive silently drops the remaining files. Next, run a verification test: create a small test folder with five files on the source, copy it to the drive, and confirm all five appear. If they do, the original copy was incomplete rather than the drive failing. For recovery, do not delete the source folders until the drive matches. Re-run the copy with a tool that logs errors, such as robocopy in a command prompt, and review the log for skipped files. If the drive still shows fewer files after a clean re-copy, stop and

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult) before formatting or overwriting anything. This is the controlled diagnosis that resolves **external drive files missing after transfer** without risking the only remaining copy of your data.

Repeat the same check after a restart and confirm the result twice.
