---
title: "Copy User Profile to New PC: When Migration Misses Desktop, Documents, and AppData"
description: "Migration missed your user profile folders? Follow these checks to diagnose why Desktop, Documents, or AppData didn't copy and restore them safely."
seo_title: "Copy User Profile to New PC: Fix Missing User Folders After Migration"
seo_description: "Migration missed your user profile folders? Follow these checks to diagnose why Desktop, Documents, or AppData didn't copy and restore them safely."
keywords:
  - "copy user profile to new pc"
date: 2026-12-07T11:00:11+08:00
publishDate: 2026-12-07T11:00:11+08:00
draft: false
categories:
  - "File Migration"
category_slug: "file-migration"
---

You copied your user profile to a new PC, but Desktop, Documents, or AppData folders are missing—so the migration clearly skipped key profile data.

## Check the source profile path and folder visibility

On the old PC, open File Explorer and navigate to C:\Users. Confirm the exact profile folder name (not just your display name). Then enable hidden items via View > Show > Hidden items. If AppData is still invisible, open Command Prompt and run `dir C:\Users\<YourName> /a`. A normal result lists Desktop, Documents, and AppData. If AppData is absent even with hidden files shown, the profile may be a temporary or corrupted one—stop and recover from a backup before continuing.

## Verify what actually copied to the new PC

On the new PC, open C:\Users and compare folder names. If your old profile folder exists but is empty, the copy likely failed due to permissions or a skipped hidden folder. Right-click the destination folder, choose Properties > Security, and confirm your new account has Full control. Also check that you copied from the profile root, not from a library view that hides AppData.

## Run a verification test

Create a test file on the old PC's Desktop, then manually copy the entire C:\Users\<YourName> folder to an external drive and back to the new PC. If the test file appears, the original transfer method was the problem. If it does not, the source profile is incomplete.

## Rollback and recovery

Before retrying, rename the incomplete destination profile folder (for example, to <YourName>_old) so Windows does not merge conflicting data. Keep the original source untouched until verification passes. If folders remain missing, [ask for help](/#consult) before overwriting anything.

![A file comparison list on a laptop during a Windows migration](/images/service-detail-960.webp "Windows file migration comparison")

A controlled diagnosis of your **copy user profile to new pc** step prevents permanent data loss.
