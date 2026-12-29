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

## Apps with several containers

From version 2.3.46 an app that consists of several containers, such as Immich (server, machine learning, cache and database), is
one card. It shows how many of its containers are running and has the app's **Open** buttons, **Update available** and **Remove** for
the whole app. Click the card to see the containers inside, each with its own buttons for start, stop, restart, logs and graphics
card. An app with one container, and a container that does not belong to a stack, keeps its own card.

## App store

![App store](images/app-store.webp)

*Apps → App store*: pick an app, check the folders and ports, and install. It starts right away. Missing folders are created, and
passwords the app needs are generated and stored in its `compose.yaml`.

Ports 80 and 443 belong to the dashboard by default. An app that wants them, such as a reverse proxy, can have them after you move the
dashboard (*System → Settings → Access → Dashboard port*). Until then, give such an app other ports when you install it.

Apps from the store are made by others and come from their publishers' container images.

### Settings of an app

From version 2.3.47 some apps have a **Settings** button on their card, so you can change values after installing without editing
files. For now that is ngrok. The button appears for apps installed from 2.3.47 on, and only for administrators. A secret such as a
token is not shown again after saving. Saving restarts the app. From version 2.3.52, giving an app a public address or token asks for your
password again if you have not entered it recently, and replaced secret values are not kept.

**ngrok** gives an app on your NAS a public web address, without opening a port in your router. Install it from the app store, open
**Settings**, fill in your authtoken (from [dashboard.ngrok.com](https://dashboard.ngrok.com)), add a row with a name and the port of
the app (your own address is optional), confirm and save. Anyone who knows the address can reach the app, from anywhere, so only do
this for an app with its own login. The dashboard and other system ports are refused. Remove the row to close the address again.
An ngrok installed before 2.3.47 has no button: remove it and install it again, or edit its files by hand.

### Good to know about some apps

- **Ollama and Open WebUI** (category AI, from version 2.3.43): run AI language models on your own NAS. The first account you create in Open WebUI
  becomes the administrator. Pick and download models in Open WebUI under *Admin → Settings → Models*. A model is
  several GB. A graphics card makes answers much faster ([Graphics cards](#graphics-cards)); without one the processor does the work, slowly. Ollama
  itself has no login, so it is not opened to the network.
- **Stirling PDF** (from version 2.3.43): log in as `admin`. The password is in the app's `compose.yaml`, and you must change it at your first login.
- **Actual Budget** (from version 2.3.43): it wants HTTPS. Without it Actual shows an error about SharedArrayBuffer; open *Advanced options* and accept
  that HTTPS is not used, or put a reverse proxy with a certificate in front of it.
- **Linkwarden** (from version 2.3.43): open it with the address of the NAS and port 3005. The address in `NEXTAUTH_URL` in `compose.yaml` must match
  the address you use, otherwise logging in fails.
- **BentoPDF** (from version 2.3.43): your files are handled in your own browser and nothing is stored on the NAS.
- **PhotoPrism** (category photos, from version 2.3.45): browse and search your photos and videos, with face and object recognition. Log in as `admin`;
  the password is in the app's `compose.yaml`. Your photos stay in the library folder as they are; PhotoPrism keeps its own index, thumbnails and
  database (MariaDB, not opened to the network) in the configuration folder. The first indexing of a big library can take hours, so give the NAS enough
  memory and swap (4 GB in total at least). Use *Library → Index* in PhotoPrism to start it. Use either PhotoPrism or Immich for the same photos, not both on one folder.

## Your own apps with Dockge

**Dockge** lets you write and edit compose files. Only an administrator signed in with two-step verification can open it. Dockge asks
for its own account the first time.

## Updates

*Apps → Updates*: **Download updates** (called **Check for updates** before version 2.3.54) fetches new versions without restarting anything. **Update** takes a snapshot of your disks and restarts
only what changed. Apps pinned to a major version only update within that version.

**Daily look (from version 2.3.45):** once a day (early in the morning) the NAS asks the registries whether an app has a newer
version. It only asks which version a tag points to now; nothing is downloaded, restarted or updated. An app with a newer version
shows **Update available** on its card and under *Updates*, and you get one notification per new version (it is not repeated every
day). You then press **Download updates** and **Update** yourself. **Check now** does the same right away. The switch at the top of *Updates*
turns the daily look off; **Check now** keeps working.

- The look is anonymous and only covers apps from a public registry. An image that needs a sign-in, an image built on the NAS and
  an image pinned to a digest (`name@sha256:…`) cannot be compared; the page says how many images could not be looked at.
- The look compares with the image a container is **running**, not with what is stored on the NAS. An update you fetched with
  **Download updates** but have not installed yet keeps showing **Update available**.
- The notification is of type *info*. The channels in *Notifications* send from *warning* upward by default, so lower the minimum
  severity of a channel if you want to hear about app updates there. Without that you find them in the notification list in the
  dashboard.

## Cleaning up Docker

*Apps → Manage → Maintenance* first shows what can be cleaned up: stopped containers and unused images. From version 2.3.46 it also
shows the size of Docker's **build cache**, temporary data from building images, and a tick box to clear it as well. Only the
cache goes: images, containers, volumes and your data stay. An app that is built on the NAS is built again on its next update, which
then takes longer. On one NAS a build cache of 14 GB added about 45 seconds to the start of Docker.

## Where app data lives

By default app data is kept in a folder in the pool and stays on the cache. You can choose an extra pool for new apps, and you can
move Docker's own storage to a fast disk. Databases do not restore well from parity: protect them with snapshots, replication or a
dump.

## Graphics cards

A graphics card (Intel, AMD or NVIDIA) can be given to a container when installing or later. *System → GPU* shows what was found.
This has not been tested on real hardware for this version.

The GPU choice on an app card (and in the install dialog) only appears for apps that can use a card, and only offers the makes that
app works with. Which apps those are is decided by Sharvara; an app it does not know can still be given a card from its compose file.

| App | NVIDIA | Intel | AMD | What Sharvara changes |
|---|---|---|---|---|
| Jellyfin, Plex, Emby, Tdarr node, Unmanic, HandBrake, ErsatzTV, Stash, Frigate | yes | yes | yes | Hands over the card. You still switch hardware acceleration on in the app itself. |
| Immich (machine learning) (from version 2.3.45) | yes | yes | yes | Hands over the card **and** uses the build of the image for that make (`-cuda`, `-openvino`, `-rocm`). |
| Ollama (from version 2.3.45) | yes | no | yes | NVIDIA uses the normal image. AMD uses the `rocm` image and also hands over `/dev/kfd`. Intel is not supported by Ollama. |

Taking the card away puts the app's own image back. Switching the make can mean a download of several GB: the card then shows
the progress and the app restarts when the new image is there. The compose file you or the store wrote is never changed; the
card and the other image are in a separate override file next to it.

Only the NVIDIA route of these has been tried on real hardware. The Intel (OpenVINO) and AMD (ROCm) builds follow the
documentation of the projects and have not been tested on a real card.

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

*From version 2.3.57.* A plugin can also ask for **all rights** on the system. You confirm that by typing its name, at install and
at an update. Such a plugin does not see the data of Sharvara or of other plugins. That guards against mistakes, not against a
plugin that means harm: with all rights it can get around it.

### Controllers plugin

*From version 2.3.57.* Shows your RAID and HBA controllers and the disks behind them. It changes nothing on a controller, and it
asks for all rights, because the programs of the vendors need them.

1. Install **Controllers** from the catalog and type its name to confirm.
2. Press **Refresh** on its page. Without further programs you see the controllers and disks.
3. For temperatures and status you need the program of the vendor. These are closed software of HPE and Broadcom with their own
   licence; Sharvara does not supply them. Switch on *I accept the licence of the vendor* and press **Save**.
   - HPE: press **Install ssacli**.
   - Broadcom/LSI: download storcli from Broadcom, upload the zip (or the `.deb` and `.sig` file from its Ubuntu folder) and
     press **Install storcli**. storcli has not been tried on a real controller yet.
4. To follow temperatures, switch on **Measure temperatures every five minutes** and press **Save**. This is off by default.

With measuring on, *Reporting* gets graphs and the *Overview* gets a panel **RAID/HBA controllers**. You get a notification when
a controller is warmer than the limit you set (85 °C unless you change it), once, and again only after it has cooled down. You
are also told once when ssacli reports another status than OK. SATA hard disks are not read out one by one, because they can be
asleep.
