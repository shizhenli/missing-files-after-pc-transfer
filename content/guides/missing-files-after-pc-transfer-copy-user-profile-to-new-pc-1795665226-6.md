---
title: "Copy User Profile to New PC: When Profile Folders Are Missing After Migration"
description: "Troubleshoot missing Desktop, Documents, or AppData folders after copying a user profile to a new PC. Step-by-step checks, verification, and recovery."
seo_title: "Copy User Profile to New PC: Fix Missing Profile Folders"
seo_description: "Troubleshoot missing Desktop, Documents, or AppData folders after copying a user profile to a new PC. Step-by-step checks, verification, and recovery."
keywords:
  - "copy user profile to new pc"
date: 2026-12-10T11:00:13+08:00
publishDate: 2026-12-10T11:00:13+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your profile to a new PC, but Desktop, Documents, or AppData folders are missing—so the migration missed the user profile folders before you could diagnose why.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

## Check the source profile path and hidden items

On the old PC, open File Explorer and navigate to C:\Users. Confirm your profile folder exists and is not named something like "Default" or "TEMP." Then enable hidden items: View > Show > Hidden items. If AppData appears only after enabling hidden items, the copy tool likely skipped hidden folders. That result means the transfer was incomplete, not that the files are gone.

## Compare folder counts and sizes

Right-click your old profile folder, choose Properties, and note the size and item count. Do the same on the new PC. A large gap—especially if AppData is absent—confirms the copy stopped early. Also check whether the new profile was created as a new account instead of overwriting the target; a fresh account often lacks the old Desktop and Documents contents.

## Verify with a test file

Create a test file on the old PC's Desktop, then copy the profile again using a method that includes hidden and system files. After the copy, open the new PC's Desktop. If the test file appears, the profile path is correct. If it does not, the copy is still missing folders and you should not delete the old profile.

## Rollback and recovery

Do not remove the old PC's profile until the new one is verified. If folders are still missing, keep the old drive untouched and use it as the source for a second, controlled copy. For a guided diagnosis of why your **copy user profile to new pc** step skipped folders, [ask for help](/#consult).
