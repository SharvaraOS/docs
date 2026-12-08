# Troubleshooting

[← Contents](README.md)

## The browser warns about the certificate

Normal on a new installation: your NAS makes its own certificate. Continue to the page, or import the certificate authority under
*System → Settings → Access*.

## Administration pages stay closed

Administrator pages need two-step verification. Turn it on under *System → Settings → Account*. If you required a client certificate,
administration only works on `https://<address-of-your-nas>:9787`.

## A share on the ISO folder is read-only

Before version 2.3.19, uploading an ISO on the Virtual machines page could leave the ISO folder with rights that only the system itself
could write to. Update to 2.3.19 or later: the rights are repaired by themselves when the system starts, on every disk (also on the
cache), and nothing that you set earlier is taken away. ISOs uploaded earlier become manageable through the share as well.

## Shares or apps do not start

They only run when the storage pool is healthy. Check the *Storage* page.

## The NAS shows under Network in Windows but does not open by its name

Update to 2.3.35 or later. Then run `ipconfig /flushdns` on the Windows computer, or restart it. In the meantime you can open the NAS
by its address, for example `\\192.168.1.10`.

## A disk cannot be selected

A disk that is in use cannot be chosen; *Storage → Disks & array* lists such disks with the reason.

A disk that **still holds a file system or partitions** is refused by the pool wizard and by extra pools. To keep its files,
[import it](storage.md#import-a-disk-with-files). To use it as an empty disk, wipe it first:

1. Open the pool wizard on *Storage → Disks & array* (shown while there is no main pool), or go to *Storage → Extra pools*. Disks
   with old data are listed there under the disks that cannot be selected. With a main pool already in place, the same list is
   on the *Disks & array* tab.
2. Click **Wipe disk**. You see what is on the disk: each partition with its file system and name.
3. Check the size, model and serial number. Type the serial number (or the device name, such as `sdc`, if the disk has none) and
   confirm. The dashboard may ask for your password. After that the disk can be selected.

> **Danger:** treat everything on the disk as lost. Wiping removes the partitions and file system signatures; it does **not**
> overwrite the data, so it is not a secure erase before you give a disk away.

The button is not offered for a disk that is in use. A disk of an old **software RAID, an LVM volume group or swap** can be wiped
too, as long as nothing of it is mounted or open. An LVM volume group that is switched on is switched off first, and only when
none of its volumes is in use. **Encrypted (LUKS) disks are always refused**; remove their encryption on the machine that made
them, or wipe them from the command line if you are sure.

For the **main pool** you can also add a disk with old data directly with **Add data disk** or **Add parity disk**. It is erased
after you confirm.

## The screen freezes in a virtual machine

When Sharvara itself runs in a virtual machine with a **QXL** graphics card (used for SPICE screens), as can happen on
TrueNAS, Proxmox or virt-manager. With the QXL driver of Linux the screen could freeze, after which a restart hung and parts of
the dashboard kept loading, while shares kept working. The kernel log then shows `[TTM] Buffer eviction failed`. This is a known
problem in the Linux kernel ([Debian bug 1054514](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1054514)).

**From version 2.3.17 on, Sharvara turns the QXL driver off.** The screen keeps showing a picture; this was tried on a TrueNAS
virtual machine with a VNC screen.

- On an older version: install the update under *System → Updates* and restart once. If the screen is already frozen, that restart
  can hang; stop and start the VM in your virtualisation software.
- On such a virtual machine, system messages can appear between the questions of the first start. Typing your answers still works.
- To turn the driver on again: `sudo rm /etc/default/grub.d/sharvara-no-qxl.cfg && sudo update-grub && sudo reboot`. If you turned
  the driver off by hand before, also remove your own file, for example `/etc/default/grub.d/zz-no-qxl.cfg`.

## The sync is blocked (quarantine)

The Safety Engine saw unusually many changes. First check that all disks are connected, then see
[Maintenance and the Safety Engine](storage.md#maintenance-and-the-safety-engine).

## The cache keeps filling up

The cache copy is only erased after a successful sync. Check that maintenance is on and that no sync is blocked. Then start the Mover
and a sync.

## Report a bug

Open an issue at <https://github.com/SharvaraOS/sharvara-nas-os/issues>, in English or Dutch. Include the version (*System →
Updates*), your hardware, what you did and what happened.

**Everything there is public.** Remove passwords, verification codes, keys, e-mail addresses and your public IP address from text,
logs and screenshots. Report security problems privately through the
[Security tab](https://github.com/SharvaraOS/sharvara-nas-os/security), not in an issue.
