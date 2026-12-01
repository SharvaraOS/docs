# Troubleshooting

[← Contents](README.md)

## The browser warns about the certificate

Normal on a new installation: your NAS makes its own certificate. Continue to the page, or import the certificate authority under
*System → Settings → Access*.

## Administration pages stay closed

Administrator pages need two-step verification. Turn it on under *System → Settings → Account*. If you required a client certificate,
administration only works on `https://<address-of-your-nas>:9787`.

## Shares or apps do not start

They only run when the storage pool is healthy. Check the *Storage* page.

## A disk cannot be selected

A disk that is in use cannot be chosen; *Storage → Disks & array* lists such disks with the reason.

A disk that **still holds a file system or partitions** is refused by the pool wizard and by extra pools. To keep its files,
[import it](storage.md#import-a-disk-with-files). To use it as an empty disk, wipe it first:

1. Open the pool wizard on *Storage → Disks & array* (shown while there is no main pool), or go to *Storage → Extra pools*. Disks
   with old data are listed there under the disks that cannot be selected.
2. Click **Wipe disk**. You see what is on the disk: each partition with its file system and name.
3. Check the size, model and serial number. Type the serial number (or the device name, such as `sdc`, if the disk has none) and
   confirm. The dashboard may ask for your password. After that the disk can be selected.

> **Danger:** treat everything on the disk as lost. Wiping removes the partitions and file system signatures; it does **not**
> overwrite the data, so it is not a secure erase before you give a disk away.

The button is not offered for a disk that is in use, nor for a disk that belonged to a software RAID, LVM, an encrypted volume or
swap. The dashboard leaves those alone on purpose.

For the **main pool** you can also add a disk with old data directly with **Add data disk** or **Add parity disk**. It is erased
after you confirm.

## The screen freezes in a virtual machine

Only when Sharvara itself runs in a virtual machine with a **QXL** graphics card (used for SPICE screens), as can happen on
TrueNAS, Proxmox or virt-manager. The screen of the VM freezes, a restart hangs and parts of the dashboard keep loading, while
shares keep working. The kernel log shows `[TTM] Buffer eviction failed`. This is a known problem in the Linux kernel
([Debian bug 1054514](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1054514)).

- If your virtualisation software lets you choose the graphics card of the VM, choose another one, such as VirtIO or VGA.
- Otherwise turn the QXL driver off on the NAS, with SSH or the terminal:

  ```text
  echo 'GRUB_CMDLINE_LINUX="$GRUB_CMDLINE_LINUX module_blacklist=qxl"' | sudo tee /etc/default/grub.d/zz-no-qxl.cfg && sudo update-grub && sudo reboot
  ```

  The screen of the VM keeps showing a picture; this was tried on a TrueNAS VM with a VNC screen.

  To undo it: `sudo rm /etc/default/grub.d/zz-no-qxl.cfg && sudo update-grub && sudo reboot`.
- If a restart already hangs and SSH still works, `sudo sh -c 'sync; echo b > /proc/sysrq-trigger'` restarts at once. Like a power
  cut, this can lose data that was not yet written. Otherwise stop and start the VM in your virtualisation software.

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
