# Storage

[← Contents](README.md)

![Storage overview](images/storage.webp)

## How it works

| Part | What it does |
|---|---|
| **Data disks** | Formatted as Btrfs and combined into one folder, `/mnt/storage`. Disks of different sizes are fine. |
| **Parity disks** (1 to 4) | Let SnapRAID rebuild the files of a broken disk. Each one covers one more simultaneous failure. |
| **Write cache** (optional) | One or more SSDs. New files land here first; two or more disks form a mirror. |
| **Extra pools** (optional) | Separate Btrfs pools with their own redundancy, for example for virtual machines. |

Rules for parity:

- A parity disk must be **at least as big as the biggest data disk**.
- You need at least as many data disks as parity disks.
- Parity is **not real-time**. New and changed files are covered only after a **sync**.

## Create the main pool

![Disks and array](images/disks.webp)

Go to *Storage → Disks & array*. **All disks you choose are erased.**

**With empty disks:** use the wizard that appears while there is no pool. Give every disk a role and start the pool. The wizard needs
at least one parity disk.

**With disks that already hold data:** the wizard does not offer them straight away. Use **Wipe disk** below the list of disks,
after which you can give them a role. See [a disk cannot be selected](troubleshooting.md#a-disk-cannot-be-selected) for what is
and is not offered.

Afterwards, start a sync on the *Overview* tab of the Storage page to calculate the parity.

## Write cache and Mover

![Cache and Mover](images/cache.webp)

Add a cache disk on *Storage → Cache & Mover*, after you have at least one data disk. With one cache disk there is **no
redundancy**: files that have not been copied yet are lost if it fails. Use two or more disks for a mirror.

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
  longer.
- **Extra sync:** a new pool also syncs every 2 hours when files have changed. Choose *Standard* to sync only at night.
- **Btrfs scrub:** once a month all disks are checked for damaged blocks.

Before every sync the **Safety Engine** looks at what changed. Many deleted or changed files can mean a mistake, a missing disk or
ransomware. By default it asks for confirmation from 50 deleted or 200 changed files, and **blocks** the sync (quarantine) from 500
deleted or 2000 changed files. There are also limits as a percentage of the pool, which you can adjust.

When a sync is blocked, check first that all disks are connected.

- **You made the changes yourself:** approve the sync once.
- **You did not:** do **not** sync. The parity is still unchanged, so deleted and changed files can be restored from it.

## Replace a disk

Choose the disk on *Storage → Disks & array* and start the replacement.

| Situation | What happens |
|---|---|
| The old disk **still works** | Everything is copied while the pool stays in use. The old disk is not erased. |
| The disk is **gone or broken** | The files are rebuilt from parity. Only what was in the parity at the last sync comes back. During the rebuild (hours) the pool is read-only and apps and shares are off. |

The new disk must be at least as big as the old one, and not bigger than the parity disk.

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

All chosen disks are erased. An extra pool only accepts **empty disks**. A disk with old data can be emptied first with
**Wipe disk** on the same page; see [a disk cannot be selected](troubleshooting.md#a-disk-cannot-be-selected).
