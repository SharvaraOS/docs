# Apps

[← Contents](README.md)

![Running apps](images/apps.webp)

Apps are Docker containers. Docker runs when the storage pool is healthy.

## App store

![App store](images/app-store.webp)

*Apps → App store*: pick an app, check the folders and ports, and install. It starts right away. Missing folders are created, and
passwords the app needs are generated and stored in its `compose.yaml`.

Apps from the store are made by others and come from their publishers' container images.

## Your own apps with Dockge

**Dockge** lets you write and edit compose files. Only an administrator signed in with two-step verification can open it. Dockge asks
for its own account the first time.

## Updates

*Apps → Updates*: **Check** fetches new versions without restarting anything. **Update** takes a snapshot of your disks and restarts
only what changed. Apps pinned to a major version only update within that version.

## Where app data lives

By default app data is kept in a folder in the pool and stays on the cache. You can choose an extra pool for new apps, and you can
move Docker's own storage to a fast disk. Databases do not restore well from parity: protect them with snapshots, replication or a
dump.

## Graphics cards

A graphics card (Intel, AMD or NVIDIA) can be given to a container when installing or later. *System → GPU* shows what was found.
This has not been tested on real hardware for this version.

## Plugins

*System → Plugins → Catalog* adds extra services to Sharvara itself. Plugins are signed, and you see what permissions a plugin asks
for before you install it. A plugin with system permissions can do as much as an administrator.
