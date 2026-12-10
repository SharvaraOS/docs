# Apps

[← Contents](README.md)

![Running apps](images/apps.webp)

Apps are Docker containers. Docker runs when the storage pool is healthy.

## Opening an app

The card of a running app has an **Open** button with the port number. It opens the app's web page in a new tab, also for apps
that run on the network of the NAS itself, such as Home Assistant or Plex. Some details:

- Apps that use HTTPS may have their own certificate, so your browser can show a warning.
- AdGuard Home also has a **Setup page** link, for its first installation.
- Some apps get no button: those without a web page, and Vaultwarden, whose web vault only works over HTTPS.
- An app that Sharvara does not know gets plain links to its published ports. If it runs on the network of the NAS, it gets no
  link unless you add the label below.

For your own stacks you can name the web page with a label in the compose file:

```yaml
services:
  myapp:
    image: example/myapp
    labels:
      sharvara.webui: "8123"
```

The value is the port you type in the browser. You can add `https://` and a path (`"https://8443"`, `"32400/web"`), or use
`"none"` to show no link.

## App store

![App store](images/app-store.webp)

*Apps → App store*: pick an app, check the folders and ports, and install. It starts right away. Missing folders are created, and
passwords the app needs are generated and stored in its `compose.yaml`.

Ports 80 and 443 belong to the dashboard by default. An app that wants them, such as a reverse proxy, can have them after you move the
dashboard (*System → Settings → Access → Dashboard port*). Until then, give such an app other ports when you install it.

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

A card can also be given to a virtual machine instead; it is then no longer available to containers. See
[GPU passthrough](virtual-machines.md#graphics-card-for-a-vm-gpu-passthrough).

### Older NVIDIA cards

For older NVIDIA cards that are too old for the current driver, such as Maxwell, Pascal and Volta cards (for example the GTX 1060),
choose the profile **Legacy** under *System → GPU → Change driver profile*. This is also what AI tools like Ollama need to use such a
card. Sharvara picks a driver that still supports the card. If a card is too old for any available driver, the change stops
with a message and the current driver stays. Restart the NAS afterwards. Automatic never chooses Legacy, and newer cards should keep
using the current driver.

### NVIDIA and Secure Boot

With an NVIDIA card, turn Secure Boot off in the firmware (BIOS/UEFI) settings of the computer. If you want to keep Secure Boot
on, enroll the key that signs the driver. The NVIDIA driver is built on your NAS and signed with a key that your computer does not
know yet. These steps have not been tested on a real NVIDIA card. They are about using the card on the NAS and in containers;
giving it to a virtual machine needs no NVIDIA driver on the NAS.

1. Open the web terminal (turn it on under *Settings → Access*) or connect with SSH, and sign in with the Linux account from the
   first start.
2. Check that Secure Boot is on: `mokutil --sb-state`
3. Offer the key to the computer: `sudo mokutil --import /var/lib/dkms/mok.pub`. After your own password it asks for a new one-time
   password, twice. Use only letters and digits: the next screen may use a US keyboard layout. If the file does not exist, the driver
   has not been built yet: install it first under *System → GPU → Change driver profile*.
4. Restart the NAS with a monitor and keyboard connected; this step cannot be done remotely. A blue screen appears for about
   10 seconds: press a key.
5. Choose *Enroll MOK → Continue → Yes*, type the one-time password and restart.
6. Check that the driver works: `sudo nvidia-smi`

You do this once: kernel updates keep using the same key. After reinstalling Sharvara, do it again. If you missed the blue screen,
start again at step 3.

## Plugins

*System → Plugins → Catalog* adds extra services to Sharvara itself. Plugins are signed, and you see what permissions a plugin asks
for before you install it. A plugin with system permissions can do as much as an administrator.
