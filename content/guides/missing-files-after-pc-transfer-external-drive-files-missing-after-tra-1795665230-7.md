---
title: "External Drive Files Missing After Transfer: Why the First Copy Completes but User Folders Are Absent"
description: "First copy finished but user folders are missing on the new PC? Diagnose the incomplete transfer from your external drive with these step-by-step checks and a verification test."
seo_title: "External Drive Files Missing After Transfer: Why the First Copy Completes but User Folders Are Absent"
seo_description: "First copy finished but user folders are missing on the new PC? Diagnose the incomplete transfer from your external drive with these step-by-step checks and a verification test."
keywords:
  - "external drive files missing after transfer"
date: 2026-12-11T09:00:19+08:00
publishDate: 2026-12-11T09:00:19+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

## Troubleshooting

You copied your user folders to an external drive, the transfer bar reached 100%, but on the new PC the expected Desktop, Documents, or Downloads folders are absent. Before assuming data loss, confirm what actually landed on the drive. Open File Explorer, navigate to the drive root, and enable View > Show > Hidden items. If you see folders like Desktop or Documents but they appear empty, the copy likely skipped contents due to permission prompts or path-length limits. If the folders themselves are absent, the source selection was incomplete. Check the drive's free space against the total size of your user profile; a mismatch means files were never written. Next, inspect the transfer log if your copy tool produced one, or compare file counts between source and destination using PowerShell: run `Get-ChildItem -Recurse | Measure-Object` on both paths. A lower count on the drive confirms an incomplete copy, not a deletion. For a verification test, create a small test folder on the old PC, copy it to the drive, then to the new PC. If it appears, the drive and cable are fine and the issue is the original selection or permissions. Rollback note: do not delete anything from the old PC until the new PC shows the same file count. If the drive shows folders but they are inaccessible, take ownership via Properties > Security > Advanced. For persistent cases where **external drive files missing after transfer**, stop repeated copy attempts and

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

[Ask for help](/#consult) before overwriting anything.
