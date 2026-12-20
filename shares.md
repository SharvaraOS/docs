# Sharing files

[← Contents](README.md)

![Shares](images/shares.webp)

Shares are folders on the main pool (`/mnt/storage`) or on an extra pool. They only work when the storage pool is healthy. The page
never changes or deletes the files themselves.

## SMB (Windows, macOS, Linux)

1. *Shares → SMB users*: create a user. This is separate from the dashboard accounts and cannot sign in anywhere else.
2. Optional: *SMB groups* to give several users the same access.
3. *Shares*: turn on **SMB** and add a share: a name and a folder.
4. Use **Permissions** at the share to choose who may read or write. These permissions also apply to NFS.

A share can allow **guests** (no password). A guest opens it by its full path, for example `\\<nas>\<share>`.

When automatic snapshots are on, Windows users find earlier versions of their files under *Properties → Previous Versions*.

From version 2.3.25 the NAS shows up under **Network** in Windows File Explorer by itself (WS-Discovery, the `wsdd2` service); you can
also type `\\<nas-name>` in the address bar. A new installation has it. An existing NAS gets it during the update to 2.3.25 when it
can reach the internet; if that did not work, install it with `apt install wsdd2`. The firewall service **Network discovery** has to
be open to the network the computer is on (see *System → Settings → Firewall*). In Windows the network profile must be *Private* and network
discovery must be on.

## Recycle bin (SMB)

A share can keep the files that are deleted over SMB, so they can be put back. It is **off by default** and is turned on per share.

- Deleted files go to a folder per user. After the retention time (30 days by default, adjustable) they are removed automatically.
- Together, the recycle bins of a pool stay below half of the pool's size.
- *Shares → Recycle bin* shows the files per share and user. You can restore a file to its original place, delete it for good or empty the bin.
  A restored file never replaces an existing one: it gets a different name. Restoring a whole user folder first shows where the files will
  go; a folder that no longer exists is made again with the owner and rights of the folder above it (from version 2.3.51).
- Deleting for good and emptying a bin show what will be removed first and ask for your password again when your session is not recent
  (from version 2.3.51).
- Temporary files, thumbnails and similar leftovers are not kept.
- Windows may ask "Do you want to permanently delete this file?" when you delete over the network. That is normal for a network
  share. The file does end up in the recycle bin of Sharvara.
- The recycle bin only applies to SMB. NFS, iSCSI and NVMe-oF do not use it, and rsync and cloud tasks leave it out.
- Files in the recycle bin still take up space on the pool.

## NFS (Linux and Unix)

Turn on **NFS** and add an export with the folder and the addresses that may use it. NFS without Kerberos trusts the network address
only, so **export to trusted networks only**.

## iSCSI (a disk for another computer)

![iSCSI](images/iscsi.webp)

From version 2.3.24, *Shares → iSCSI* gives another computer a disk from the NAS, over the network. The computer sees an empty disk that it formats and
uses as if it were its own (Linux, Windows and VMware can do this). Use it when a program needs a real disk; for ordinary files an
SMB or NFS share is simpler.

- A **volume** is a file on an **extra pool**; a **target** is what the other computer connects to. You need an extra pool first
  (*Storage → Extra pools*); without one, the iSCSI page says so and has a button that takes you there.
- Choose **New iSCSI volume**. The wizard makes the volume and the target in one go: a name, the extra pool, the size (1 GiB to
  64 TiB, and 5% of the pool always stays free), what the computer is (VMware ESXi, Windows / Linux / other, an older system with
  512-byte blocks, or Xen), the address to listen on and the clients that may connect.
- A target is **never open to everyone**. You name each client that may connect, by its initiator name (it looks like
  `iqn.1991-05.com.microsoft:pc-name`; the client shows its own name).
- **CHAP** (a user name and password) is on by default. The password is shown **once**, when it is made: write it down or enter it
  in the client at once. You can make a new password later. Turning CHAP off is only for a network you fully control.
- **Safe writes** is a switch per volume. It is off by default: the NAS then keeps recent writes in memory for speed. With it on,
  every write goes to the disk first, which is safer but clearly slower.
- The firewall has its own iSCSI service (port 3260). By default it only answers your home networks; see
  [Firewall](system.md#firewall).
- The wizard shows how to connect from Linux (open-iscsi), Windows (iSCSI Initiator) and VMware. A Linux computer waits 120 seconds
  for a NAS that restarts by default; set `node.session.timeo.replacement_timeout` to 300 so it waits longer.
- A target with a connected client cannot be changed or deleted: log the client out first. Deleting a target can keep its volumes
  or remove them as well.
- An extra pool that holds iSCSI volumes cannot be wiped. The volume files are in a hidden folder on the pool, which cannot be
  shared by SMB or NFS.

Do not connect the same volume to two computers at once, unless they use a file system made for that.

## NVMe-oF (a fast disk for another computer)

![NVMe-oF](images/nvme-of.webp)

From version 2.3.39, *Shares → NVMe-oF* gives another computer a disk from the NAS, over the network, like iSCSI but with less overhead and
several queues at once (NVMe over TCP). The computer sees an empty disk that it formats and uses as its own. It pays off from 10 GbE
and with many requests at once; on 1 GbE the network is the limit and iSCSI is just as fast. Linux is the client that has been tried;
for Windows and VMware use iSCSI.

- A **volume** is a file on an **extra pool**; a **subsystem** is what the other computer connects to. You need an extra pool first
  (*Storage → Extra pools*) and NVMe-oF turned on at the top of the page.
- Choose **New NVMe-oF volume**. The wizard makes the volume and the subsystem in one go: a name, the extra pool, the size (1 GiB to
  64 TiB, and 5% of the pool always stays free), the address to listen on and the clients that may connect. The file only takes space
  when the client writes, and it cannot be made smaller later.
- A subsystem is **never open to everyone**. You name each client that may connect, by its host name (it looks like
  `nqn.2014-08.org.nvmexpress:uuid:…`; on a Linux client it is in `/etc/nvme/hostnqn`).
- **Authentication** (a key per client) is on by default and cannot be turned off for an address outside your home networks. The key is
  shown **once**, when it is made: write it down or give it to the client at once. You can make a new key later.
- The result screen shows the commands to connect from Linux (`nvme-cli`): `nvme discover`, then `nvme connect` with the key. The new disk
  shows up as `/dev/nvmeXnY`; put a file system on it the first time.
- The firewall has its own NVMe-oF service (port 4420). By default it only answers your home networks; see [Firewall](system.md#firewall).
- **Removing a client** from a subsystem, or renewing its key and choosing to disconnect, ends the connections of that subsystem for a
  moment: the clients that are still allowed connect again by themselves. The NAS cannot see which client uses which subsystem, so when any client
  is connected to the address, you have to tick the box to go on anyway, **before** you choose the action. A client that has the disk mounted
  loses it.
- Turning NVMe-oF off, changing the addresses or deleting a subsystem with clients connected asks for the same box.
- If the NAS restarts while the disk is mounted on the client, the client normally waits and connects again by itself, within about ten
  minutes. The safest way is to unmount it before restarting the NAS.
- An extra pool that holds NVMe-oF volumes cannot be wiped, and a volume cannot be deleted while its pool is not mounted.

Do not connect the same volume to two computers at once, unless they use a file system made for that.

## Space and quotas

*Shares → Space & quota* shows how full the pool, the disks and the shares are, and warns before they fill up.

A quota is a **warning limit**, not a hard stop: Sharvara warns at 80% and 100% and shows Windows and macOS a disk of that size.
Nothing is blocked or deleted.

## Active Directory

For a Windows domain at the office; not needed at home. *Shares → Active Directory* joins the NAS to the domain, so domain users can
get permissions on folders. Set the DNS server of the NAS to the domain controller first, and make sure the clocks differ by less
than 5 minutes.
