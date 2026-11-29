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

## NFS (Linux and Unix)

Turn on **NFS** and add an export with the folder and the addresses that may use it. NFS without Kerberos trusts the network address
only, so **export to trusted networks only**.

## Space and quotas

*Shares → Space & quota* shows how full the pool, the disks and the shares are, and warns before they fill up.

A quota is a **warning limit**, not a hard stop: Sharvara warns at 80% and 100% and shows Windows and macOS a disk of that size.
Nothing is blocked or deleted.

## Active Directory

For a Windows domain at the office; not needed at home. *Shares → Active Directory* joins the NAS to the domain, so domain users can
get permissions on folders. Set the DNS server of the NAS to the domain controller first, and make sure the clocks differ by less
than 5 minutes.
