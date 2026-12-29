# Storage

[← Contents](README.md)

![Storage overview](images/storage.webp)

## How it works

| Part | What it does |
|---|---|
| **Data disks** | Formatted as Btrfs, or [imported with their files](#import-a-disk-with-files), and combined into one folder, `/mnt/storage`. Disks of different sizes are fine. |
| **Parity disks** (1 to 4) | Let SnapRAID rebuild the files of a broken disk. Each one covers one more simultaneous failure. |
| **Write cache** (optional) | One or more SSDs. New files land here first; two or more disks form a mirror. |
| **Extra pools** (optional) | Separate Btrfs pools with their own redundancy, for example for virtual machines. |

Rules for parity:

- A parity disk must be **at least as big as the biggest data disk**.
- You need at least as many data disks as parity disks.
- Parity is **not real-time**. New and changed files are covered only after a **sync**.

## Create the main pool

![Disks and array](images/disks.webp)

Go to *Storage → Disks & array*. **All disks you choose in the wizard are erased.** To keep the files on a disk,
[import it](#import-a-disk-with-files) instead.

**With empty disks:** use the wizard that appears while there is no pool. Give every disk a role and start the pool. The wizard needs
at least one parity disk.

**With disks that already hold data:** the wizard does not offer them straight away. Use **Wipe disk** below the list of disks,
after which you can give them a role. See [a disk cannot be selected](troubleshooting.md#a-disk-cannot-be-selected) for what is
and is not offered.

Afterwards, start a sync on the *Overview* tab of the Storage page to calculate the parity.

## Import a disk with files

For a disk that already holds files, for example from Unraid or another Linux NAS. The disk becomes a data disk **without being
formatted**.

> **Importing needs version 2.3.16 or later.** On an older version, first install the update under *System → Updates*: until
> then, adding a disk **erases** it.

> **Keep a copy of anything you cannot lose.** Importing has been tested in a virtual machine, not with disks from a real Unraid
> system.

1. Go to *Storage → Disks & array*, find **Import a disk with files**, choose the disk and click **Show preview**. The preview
   changes nothing and shows what was found.
2. Confirm with **Import without formatting**. Mounting a large disk can take a minute or two; do not restart the NAS meanwhile.
3. Add your parity disks (a parity disk is **always formatted**) and start a sync. Until a sync has succeeded, the imported files
   have no parity.

A disk can be imported when it holds exactly one **XFS** or **Btrfs** file system, on the whole disk or on its only partition.
These are refused:

- more than one partition or file system;
- ext4, ZFS, encrypted (LUKS) and RAID disks;
- a Btrfs file system spread over more than one disk, such as an Unraid cache pool;
- a Btrfs disk with its own subvolumes (apart from `.snapshots`): parity would skip the files in them;
- a disk that already belonged to a Sharvara pool;
- a disk with less than 2 GiB free, or bigger than the parity disk.

Good to know:

- An older Btrfs disk may first need a conversion. The preview then shows **step 1 of 2**. This can take long on a large disk; do
  not restart the NAS. Afterwards, show the preview again and import the disk.
- An **XFS** disk has parity only: no snapshots, Previous Versions, Btrfs check or replication. If you replace it, the new disk
  becomes Btrfs.
- Files keep their owner. The preview shows owners that have no account on this NAS (Unraid uses 99:100). Changing the rights on
  imported folders under *Shares → Permissions* has not been tested.
- Folders named `appdata` or `domains` at the top of the disk stay outside the parity.

## Write cache and Mover

![Cache and Mover](images/cache.webp)

Add a cache disk on *Storage → Cache & Mover*, after you have at least one data disk. With one cache disk there is **no
redundancy**: files that have not been copied yet are lost if it fails. Use two or more disks for a mirror. The cache card lists every disk of a mirror (from version 2.3.42).

The **Mover** copies files from the cache to the data disks:

- every night at 01:00 (you can change this), for files that have not changed for 60 minutes and are not open;
- the copy on the cache stays until a sync that started *after* the copy has succeeded;
- if the cache gets more than 70% full during the day, the system makes room by itself, down to about 40%; at 80% it warns.

App data (`appdata`) and virtual disks (`domains`) normally stay on the cache. SnapRAID cannot protect files that change all the
time, so keep them on a mirrored cache or an extra pool. You can also mark your own folders as **Cache only**; those are not covered
by parity.

## Maintenance and the Safety Engine

![Integrity and maintenance](images/maintenance-running.webp)

*Storage → Integrity & maintenance*:

- **Nightly maintenance** (02:00): a SnapRAID sync, then a check (scrub) of 8% of the data that has not been checked for 10 days or
  longer. If the NAS was off at 02:00, it runs once after the next start.
- **Extra sync:** a new pool also syncs every 2 hours when files have changed. Choose *Standard* to sync only at night.
- From version 2.3.54 the nightly maintenance shows in the task list in the header while it runs, and so does an extra sync that
  has something to synchronise. A scheduled run that starts while another SnapRAID task is busy (for example a sync you started
  yourself) is skipped, not reported as failed.
- **Btrfs scrub:** once a month all disks are checked for damaged blocks: those of the main pool and (from version 2.3.24) of every mounted extra pool. A pool
  that is busy with something else (for example a disk replacement) is skipped, without an error.

Before every sync the **Safety Engine** looks at what changed. Many deleted or changed files can mean a mistake, a missing disk or
ransomware. By default it asks for confirmation from 50 deleted or 200 changed files, and **blocks** the sync (quarantine) from 500
deleted or 2000 changed files. There are also limits as a percentage of the pool, which you can adjust.
From version 2.3.27 new files count as well (for example renamed, encrypted copies of your files), and the check no longer
spends its samples on videos and archives.

When a sync is blocked, check first that all disks are connected.

- **You made the changes yourself:** approve the sync once.
- **You did not:** do **not** sync. The parity is still unchanged, so deleted and changed files can be restored from it.

## One disk in a window

*From version 2.3.56.*

Click a disk, anywhere its name shows, to open its window. It shows the model, serial number, size, health and temperature of the
disk and holds its self-test. Administrators also set its spindown there. A sleeping disk shows as **asleep**; its temperature
is then the last one measured, with the time.

*Storage → Disk settings* (administrators) lists all disks in one table, with a **Settings** button for each.

For a **SAS** disk the window also has **Connection (SAS)**: the speed of the link and its error counters. Counters that keep
rising can point to a bad cable or drive bay. A number that stays the same is from earlier.

## Disk self-tests

A self-test is a check that a disk runs on itself. It does not change your files.

- **Schedule** (from version 2.3.48): a short test every night at 02:00, and a long test once a month, each disk on its own day.
- **Results:** open the window of the disk. It shows the last test and the last long test, and the progress while a test is
  running.
- **By hand:** **Short test** takes a few minutes, **Long test** takes hours. **Stop test** ends a running test; some disks do not
  accept it. Accounts with the viewer role cannot start or stop tests.
- **Messages:** you are told when a test finds errors and when a disk has had no successful test for a week. A passed long test is
  noted as information.
- **Stuck tests:** a test that was cut off, for example by a power cut, can stay listed as busy. The disk then skips its scheduled
  tests. Sharvara notices this and clears it after a few hours.

A long test can take much longer than the disk says, especially while the NAS is in use. A restart or power cut ends it. Some
disks, among them many NVMe drives, keep no self-test log.

## Disk spindown

*From version 2.3.55.*

In the window of a disk you can let a spinning SATA disk stop after 15, 30, 60 or 120 minutes without use. The default is
never. **Sleep now** stops it at once and does not change the setting. The first access afterwards takes a few seconds.
*Storage → Disk settings* shows the setting of every disk.

- SAS disks, disks behind a SAS controller, SSDs, NVMe and USB disks and the system disk are not included.
- Disks of an extra pool that running apps or virtual machines use are not included either. Once they are stopped, the
  choice is available again.
- A disk that apps or the write cache use all the time does not come to rest. If you download or move a lot of files, leave
  the cache disks on never.
- Around the nightly self-test the disks are woken, so that the tests keep running.
- The window shows how often a disk woke up in the last 24 hours. Waking very often wears a disk; choose a longer time then.
- *From version 2.3.57:* the window also shows how many of those wake-ups came without any read or write. After five of them in
  24 hours the disk is left running for the time being.

## Replace a disk

Choose the disk on *Storage → Disks & array* and start the replacement.

| Situation | What happens |
|---|---|
| The old disk **still works** | Everything is copied while the pool stays in use. The old disk is not erased. |
| The disk is **gone or broken** | The files are rebuilt from parity. Only what was in the parity at the last sync comes back. During the rebuild (hours) the pool is read-only and apps and shares are off. |

The new disk must be at least as big as the old one, and not bigger than the parity disk. It must have no partitions; the page
offers to wipe it. After a replacement by copying, run a sync before you replace another working disk. Rebuilding a broken disk is
always possible.

## Extra pools

![Extra pools](images/extra-pools.webp)

*Storage → Extra pools*. An extra pool is **not covered by SnapRAID**; only its own profile protects it.

| Profile | Disks | Survives |
|---|---|---|
| RAID1 | 2 or more | 1 failed disk |
| RAID1C3 | 3 or more | 2 failed disks |
| RAID10 | 4 or more | 1 failed disk, faster |
| RAID1C4 | 4 or more | 3 failed disks |
| single | 1 or more | nothing: a failed disk loses its files |

Each extra pool has its own snapshots, under *Data protection → Snapshots*. It also holds the volumes of [iSCSI](shares.md#iscsi-a-disk-for-another-computer).

All chosen disks are erased. An extra pool only accepts **empty disks**. A disk with old data can be emptied first with
**Wipe disk** on the same page; see [a disk cannot be selected](troubleshooting.md#a-disk-cannot-be-selected).
