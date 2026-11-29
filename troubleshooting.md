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

A disk that **still holds a file system or partitions** is refused by the pool wizard and by extra pools.

- For the **main pool**, add it with **Add data disk** or **Add parity disk** instead. It is erased after you confirm.
- For an **extra pool**, the disk has to be wiped first. The dashboard has no button for this yet. You can do it in the web terminal
  (turn it on under *System → Settings → Access*) or on the console, with the Linux account from the first start.

> **Danger:** wiping the wrong disk destroys its data, including that of your pool. Check the size and serial number twice, and only
> continue when you are certain.

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL,FSTYPE,MOUNTPOINTS
sudo wipefs -a /dev/sdX      # replace sdX by the disk you identified, for example sdc or nvme1n1
```

The disk must not show a mount point. Reload the page afterwards.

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
