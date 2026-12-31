---
title: Classic Storage Sorter support
permalink: /classic-storage-sorter/
---
# Classic Storage Sorter support

_Last updated: December 31, 2026_

Classic Storage Sorter is published by Deck-Of-Jacks.

**Found a problem?** [Report an issue](https://github.com/IanD-Bot/support/issues/new?template=classic-storage-sorter.yml)

## About this app

Classic Storage Sorter is a Windows storage analyzer. It scans a folder, a local or removable drive, or a OneDrive folder, then shows a sortable size tree, the largest files, file-type totals, and a size map. It finds true duplicates ranked by wasted space and like-named folders, and it can send chosen copies to the Recycle Bin or merge folders after you confirm. Nothing is permanently deleted.

Online-only OneDrive files are counted by their cloud size and are never opened or downloaded. Everything stays on this PC. The app does not use the network, send telemetry, or create an account.

## Requirements

Windows 10 version 2004 (build 19041) or later, 64-bit.

## Install and launch

Install the app from the Microsoft Store, then open **Classic Storage Sorter** from the Start menu. The Store package runs as a standard user. It does not ask for administrator rights and uses the normal folder scan.

## Scan and review

- Choose a drive, a OneDrive folder, or **Browse...** for any folder, then click **Scan**. **Cancel** stops a scan that is still running.
- **Tree View** is a sortable size tree. **File View** lists the largest files. The file-type panel shows totals by type and extension. The size map shows folders as rectangles: click a tile to select it, or double-click to zoom in.
- Junctions and symbolic links are listed and not followed. Folders the app cannot open are marked access denied, and the scan continues.
- A later scan of the same location can reuse cached folder sizes. **Tools > Clear scan cache** deletes the scan cache.

## Duplicates

Open **Find duplicates** after a scan, or use the **Duplicates** tab.

- Groups are ranked by wasted space. Hard links are not treated as extra copies. Online-only files are not opened or hashed.
- By default, files smaller than 1 MB are skipped, and Windows, Program Files, Program Files (x86), and ProgramData\Microsoft are left out unless you turn on **Include system and program folders**.
- Mark extra copies, then **Recycle marked copies...**. At least one copy in each group is kept.

## Like-named folders

**Like-named folders...** groups folders and files whose names match after ignoring case, extra spaces, punctuation, copy suffixes such as `(1)` and `- Copy`, and word order. Distinct names such as Music and Musicals stay separate. Merge only after you confirm name conflicts and permission differences.

## Recycle Bin and Undo

Chosen copies go only to the Recycle Bin. There is never a permanent delete. Every action asks you to confirm; Cancel is the default.

Open **Undo log** to restore recycled or moved items when they are still available. Undo asks for confirmation and never overwrites. The undo log is kept after you close the app.

## Settings and appearance

Open **Settings**.

- **General:** largest files to list, reuse cached folder sizes on rescan, and **Clear scan cache**.
- **Scan:** ignore files smaller than a chosen size, and include system and program folders in duplicate search.
- **Appearance:** **Match Windows** (default), **Light**, or **Dark**. Windows High Contrast always takes priority.
- **About:** the version, publisher Deck-Of-Jacks, and that everything stays local.

Settings, scan caches, and the undo log stay under your Local AppData folder.

## Troubleshooting

- **A folder is missing or marked access denied.** The Store package can scan only folders and drives you can already open. The scan continues past folders it cannot read. The status bar shows the access-denied count.
- **A OneDrive file will not preview or open.** Online-only files are counted by size only. Preview and Open refuse to download them.
- **Send to Recycle Bin is refused.** Network paths, removable drives without a Recycle Bin, paths longer than 259 characters, and items under Windows, Program Files, or ProgramData\Microsoft are refused. The app never falls back to a permanent delete.
- **Undo did not restore an item.** If the Recycle Bin was emptied, or a moved file was changed at the destination, that item is left as it is and the problem is reported.
- **Duplicate results look incomplete.** Check **Ignore files smaller than** and whether system folders were included. The Duplicates summary lists the active filters and skipped counts.

## FAQ

- **Does Classic Storage Sorter send my files or scan results anywhere?** No. Scans, caches, settings, and the undo log stay on your PC. There is no network, telemetry, or account.
- **Does the Store build need administrator rights?** No. The Microsoft Store package runs as a standard user.
- **Are hard links counted as extra copies?** No. Extra names for the same file are not treated as wasted duplicates.
- **Can I recycle every copy in a duplicate group?** No. At least one copy is kept.
- **Does merging overwrite files?** No. Name conflicts are listed first. You can keep both, skip, or replace only when the files are true duplicates.

## Uninstall

To remove the app, uninstall **Classic Storage Sorter** from **Settings > Apps**. Files you kept on disk stay where they are. Items already in the Recycle Bin stay there until you restore or empty them.

## Report a problem

[Report an issue](https://github.com/IanD-Bot/support/issues/new?template=classic-storage-sorter.yml) on GitHub. Issues are public. Please don't include personal information in the issue.

## Privacy

See the [Classic Storage Sorter privacy policy](https://privacy.deckofjacks.com/classic-storage-sorter).
