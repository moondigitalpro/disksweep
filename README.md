<img src="icon.png" width="96" height="96" alt="">

# DiskSweep

Finds deleted files on drives and memory cards and brings them back. It does the opposite too: overwrites files and free space.

**[Download DiskSweep.dmg](https://github.com/moondigitalpro/disksweep/releases/latest/download/DiskSweep.dmg)**
<br>macOS 13 or later, Apple silicon and Intel

[На русском](README.ru.md)

![DiskSweep: found files and a preview of a photo](screenshot.webp)

## Recovering files

- **Deep scan** reads a USB stick, memory card, external drive or disk image block by block and recognises files by their structure: photos, documents, video, audio, archives and databases.
- On FAT and exFAT, the usual formats of memory cards and USB sticks, the scan lists only deleted files and marks those that are partly overwritten. On other formats it cannot tell deleted files from existing ones, and says so.
- **APFS snapshots** often keep files deleted from the Mac itself. DiskSweep compares a snapshot with your files as they are now and shows what was deleted or changed.
- **Mac audit** looks through the Trash, caches, thumbnails and backups for traces of deleted files.
- You can preview a file before you recover it. When you recover from a card or an external drive, DiskSweep asks for a folder on a different drive.

If you have lost files on a card or a drive, stop using it until the scan is done. New data can overwrite the old.

## Erasing files

- Overwrites single files and folders, or all the free space on a drive.
- Deletes APFS snapshots and thumbnails that can still show old files.

**What is erased cannot be recovered.** On an SSD overwriting is not a full guarantee, because the drive decides by itself where data is written. Keep FileVault on.

## What it cannot do

The built‑in disk of a modern Mac is encrypted and cannot be read block by block. For that disk DiskSweep works with snapshots, the Trash and caches.

## Installing

1. Open the DMG and drag DiskSweep to Applications.
2. Open DiskSweep. macOS will block it the first time, because the app is not signed with an Apple developer certificate.
3. Close that message, open **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to DiskSweep. This is needed once per version.
4. In the same place, under **Full Disk Access**, add DiskSweep with the **+** button and open it again. Without this it cannot see the Trash and most caches.

macOS asks for an administrator password when DiskSweep reads an external drive block by block or works with snapshots.

## Questions

[hello@moondigital.pro](mailto:hello@moondigital.pro)

[Moon Digital Limited, Hong Kong](https://moondigital.pro/work/disksweep/)
