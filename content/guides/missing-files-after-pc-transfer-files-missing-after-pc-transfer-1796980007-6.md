---
title: "Files Missing After PC Transfer: Checking the Copy Log and Folder Paths"
description: "First copy finished but user folders are absent on the new PC? Check the copy log, verify folder paths, and run a simple file count test to confirm what transferred."
seo_title: "Files Missing After PC Transfer: Fix the Incomplete First Copy"
seo_description: "First copy finished but user folders are absent on the new PC? Check the copy log, verify folder paths, and run a simple file count test to confirm what transferred."
keywords:
  - "files missing after pc transfer"
date: 2026-12-15T09:00:17+08:00
publishDate: 2026-12-15T09:00:17+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user folders to the new PC, the progress bar finished, but Desktop, Documents, or Downloads are empty or incomplete.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the copy log for skipped items
Open the migration or copy tool's log file (often in the tool's folder or %TEMP%). Look for lines containing "skipped", "access denied", or "error". If you see paths like C:\Users\OldName\Documents, note the exact source path. A log that lists skipped files means the first copy did not include them. If the log shows no errors, the files may have copied to a different destination path.

## Verify the destination folder path
On the new PC, open File Explorer and navigate to C:\Users\NewName. Confirm that the expected folders (Desktop, Documents, Downloads, Pictures) exist. If they are missing, check whether the copy tool created a subfolder such as C:\Users\NewName\OldPC\Documents. In that case, the files are present but nested one level deeper than expected. Move them to the correct location or re-run the copy with the destination set to C:\Users\NewName.

## Run a file count verification test
On the old PC, right-click the source user folder, choose Properties, and note the number of files. On the new PC, do the same for the destination folder. If the counts differ significantly, the copy is incomplete. A matching count confirms the files are present, and the issue is likely a path or permissions problem. This is a common cause of **files missing after pc transfer** when the first copy appears to finish.

## Rollback and recovery note
Before making changes, create a restore point on the new PC. If you move folders and something breaks, you can revert. Keep the old PC unchanged until you confirm the new PC has all files.

If the log shows access denied errors or the file counts still do not match, [Ask for help](/#consult) with the log excerpt and folder paths.
