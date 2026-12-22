---
name: drupal-upgrade
description: Use when upgrading a Drupal site or its modules with Composer, when a patch in composer.json no longer applies after composer update, or when a patch file is reported as corrupt.
---

# Upgrade a Drupal site and its patches

## Steps

1. Before the update, call `scan_composer` with the target core. It lists the packages and the constraints that block the upgrade.
2. After `composer update`, call `check_patches` with every patch in one call.
3. Act on each verdict:
   - `applies`: leave the patch as it is.
   - `merged`: remove its entry from `composer.json`, then delete the file.
   - `conflicts`: call `reroll_patch`, and send `resolutions` until `status` is `clean`.
4. Write each new patch file as described below.

## Write a patch file

A verdict from `reroll_patch` is about the text that the server returned. The file on disk can still be broken. File tools cut blank lines at the end, and a patch often ends with a context line that has only one space.

1. Write the file from the shell, with a quoted heredoc: `cat > patches/NAME.patch <<'PATCH'`.
2. Run `git apply --numstat patches/NAME.patch`. It needs no copy of the module.
3. When it prints `corrupt patch`, the last context line is missing. Add it with `sed -i '$a\' patches/NAME.patch && printf ' \n' >> patches/NAME.patch`, and run step 2 again.
4. Report a patch as repaired only after step 2 prints its line counts.
