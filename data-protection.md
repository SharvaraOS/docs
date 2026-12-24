# Data protection

[← Contents](README.md)

![Data protection](images/protection.webp)

None of these replaces another. A good setup has **parity**, **snapshots** and **a copy outside the NAS**.

| What can go wrong | What protects you |
|---|---|
| A disk breaks | [Parity](storage.md), or the redundancy of an extra pool |
| A file is deleted, overwritten or encrypted | Snapshots |
| The whole NAS is lost (fire, theft, defect) | Replication, rsync or cloud sync |
| The system disk breaks | A backup of the settings |

## Snapshots

![Snapshots](images/snapshots.webp)

*Data protection → Snapshots*. A snapshot is a read-only picture of your files at one moment. It lives on the same disks, so it does
not protect against a broken disk.

- Taken every hour by default. From version 2.3.33 you choose how many are made per day (1, 2, 3, 4, 6, 8, 12 or every hour) under *Schedule and retention policy*; 3 per day is at 00:00, 08:00 and 16:00, 2 per day at 06:00 and 18:00. By default the newest snapshot of each of the last 24 hours, 14 days, 8 weeks and 6 months is kept; a snapshot stays as long as one of these rules keeps it. An optional maximum age deletes everything older, whatever the rules say.
- A disk with less than 5% free space is skipped.
- **Browse** a snapshot and restore files **as a copy** next to the original; nothing is overwritten.
- Manual snapshots stay until you remove them.
- A snapshot is also made before an app update. From version 2.3.53 it is marked **app update** in the list. With automatic snapshots
  switched off, these are removed after your maximum age, or after 30 days if none is set. This applies to snapshots made from 2.3.53
  on; remove older ones yourself on this page.
- From version 2.3.24, with one or more extra pools, the page has a tab for the main pool and one for each extra pool. Taking a snapshot also takes one
  of every extra pool. While it runs it shows in the task list in the header, like a sync or a scrub.
- To remove several at once, tick them in the list and choose **Remove selected**. **Select all automatic** leaves the manual ones alone.
  Removing is final: files that only exist in those snapshots cannot be recovered afterwards.

## Replication to a second Sharvara NAS

*Data protection → Replication* (until version 2.3.18 this sat at the bottom of the Snapshots page). Only what changed is sent, encrypted over SSH. The second NAS needs a Btrfs folder to receive the copy. The page
gives you the line to add on that NAS; the key can only manage that one folder.

## Rsync

*Data protection → Rsync* copies a folder to another folder, an external disk or another server over SSH, on a schedule or when you
ask. With **mirror** on, files that no longer exist in the source are **deleted** on the destination. An empty source is never
mirrored.

## Cloud sync

*Data protection → Cloud sync* synchronises folders with **S3-compatible storage, WebDAV or SFTP**.

You can encrypt files and file names before they leave the NAS. **Keep the password and the salt somewhere else** (for example in a
password manager). Without them the files in the cloud cannot be read, even if the NAS is gone.

## Backup of the settings

*System → Settings → System* exports users, shares, schedules and tasks to one file, encrypted with a password you choose. **Your
files are not in it.** Keep the file and the password outside the NAS. After a new installation you restore it from the same page;
some items need the same disks or the same hardware, and the page tells you which.
