# System

[← Contents](README.md)

## Updates

![Updates](images/updates.webp)

*System → Updates* starts with **Everything at a glance**: one card that shows whether Sharvara, Debian, Docker and Caddy are up to date.
**Check for updates** on the card checks all of them in one go (from version 2.3.22; in 2.3.21 each part had its own button). When something is
waiting, **Update everything** appears. Sharvara goes first, because a new release can change which Docker and Caddy versions are offered.
When Sharvara has restarted, the other updates follow. Every step keeps its own confirmation. If only Sharvara has an update, the button says
**Update Sharvara**. One press on that button downloads the update and opens the confirmation for installing it (from version 2.3.43).
When everything is up to date the card only says **Everything is up to date.** (from version 2.3.23); the lines about Sharvara and about Debian,
Docker and Caddy appear when something can be updated or has not been checked yet. The list of Debian packages is folded away under
**Package list**, and **Update history** opens the history on its own page (from version 2.3.42).

*System → Updates* handles two things.

**Sharvara itself** comes as a signed release; a release that is not signed is never accepted. If an update fails, the previous
version is put back. Choose an update profile:

| Profile | Offers |
|---|---|
| **General** | Stable releases. The default. |
| **Early adopter** | New features sooner, including release candidates. |
| **Developer** | Versions still being built. Only for testing. |

Version 2.3.52 is the first stable release. A NAS on **Early adopter** moves to **General** once when it updates to it; to keep receiving
release candidates, select **Early adopter** again. An installation from the 2.3.48 release candidate ISO starts on Early adopter and
moves with that same update.

**Debian packages:** security updates can be installed automatically, without an automatic restart. Install other updates here. From
version 2.3.47, **Update everything** also installs new kernels and other new packages that an update needs; it never removes packages.
**Full upgrade** may remove packages when an update requires that. The page tells you when a restart is needed; a new kernel is used
after that restart.

**Docker and Caddy** (with containerd, buildx and compose) come from their own repositories. From version 2.3.20 this page only offers the
versions that Sharvara has tested; every Sharvara release carries that list. A newer version appears after a later Sharvara update. If a
machine already has a newer version than the tested one, nothing is changed or downgraded. The other Debian packages are not limited.

**Put back:** before an update the versions of these packages are written down. If one of them changed, the page shows what changed and a
**Put back** button (with a confirmation) that installs the earlier version again. The offer disappears by itself once the versions match.
Putting Docker back restarts its containers.

## Network

*System → Settings → Network* shows every network card with its address, speed and driver, and lets you change them. Each card (and each
bond or VLAN) is set to **DHCP**, to a **fixed address**, or to **no address** (for a card that only carries a VLAN or a bridge). You can
also set the default gateway, DNS servers and MTU.

**Bond.** *Add a bond* combines two to eight cards into one connection:

| Mode | Use |
|---|---|
| **Failover** (active-backup) | One card carries the traffic, the other takes over when its cable or switch port fails. The switch needs nothing. |
| **LACP** (802.3ad) | Cards share the traffic. The switch ports must be set up for LACP. **Not tested yet** (it needs a switch that supports it). |
| **Adaptive load balancing** (balance-alb) | Spreads traffic over the cards without help from the switch. |
| **Balance-xor** | Spreads traffic by address; the switch ports usually need a static link group. |

The cards give up their own address; the bond gets one instead (DHCP or fixed). A card is in one bond at most.

**VLAN.** *Add a VLAN* makes a separate network (number 1 to 4094) on the same cable, on a card or on a bond. The port of the switch
has to pass that VLAN (tagged). The VLAN gets its own address, or none.

**Bridge for virtual machines.** Tick *Bridge for virtual machines* on a card, bond or VLAN. The address of the NAS moves to the bridge.
Not possible on wireless cards. 
**Safety net.** Changes to the network are undone if you do not confirm them: within 60 seconds, and within **180 seconds** when you
change a bond, a VLAN or the cards in them (the connection drops briefly while the router hands out an address). That also holds when
the NAS restarts in the meantime. At most one device can have a default gateway.

Bonds and VLANs have been tested in a virtual machine (failover and the other modes, tagged traffic, a bridge on a VLAN, restart and
automatic undo), not on a real switch.

## Secure access

*System → Settings → Access*, in four tabs (Sign-in, Remote access, Network, Domain & certificates):

- **Certificates:** import the certificate authority of your NAS to remove the browser warning.
- **Your own domain:** with a free Let's Encrypt certificate, proven through your DNS provider, so the NAS does not have to be
  reachable from the internet.
- **Client certificate:** optionally require it for administration, on port 9787.
- **SSH** and the **web terminal** are off by default. Both sign in with the Linux account from the first start.
- **Allowed networks:** by default only private (home) networks can reach the NAS.
- **Dashboard port:** the dashboard answers on port 443, with a redirect from port 80. You can move both, or turn the redirect off, for
  example to leave ports 80 and 443 to a reverse proxy. After the change you open the dashboard on the new address
  (`https://<address>:<port>/`) and confirm there; if you do not, the change is undone. The administration port (9787) and Dockge
  (9788) do not move. With your own domain, the address also gets the port.

Changes that could lock you out must be confirmed within a short time, otherwise they are undone. From version 2.3.52 **Confirm** becomes
available once the new settings are active, for network, firewall, access and domain changes.

## Firewall

![Firewall](images/firewall.webp)

*System → Settings → Firewall*. The firewall is **on** by default: only the allowed networks can connect. You can open or close single
services and add your own rules. The page has tabs: **Services**, **Plugins** (only when a plugin adds its own interface), **Your own rules** and
**Listening**, which shows what accepts connections now and who can reach it (from version 2.3.43). The switch on top, the state and the **Apply** and
**Cancel** buttons stay visible on every tab. A rule of your own also ends connections that are open at that moment, and it applies to ports
that containers publish; containers and virtual machines on this machine are not affected by your rules, and neither is traffic that the NAS
starts itself (from version 2.3.51). If the saved firewall settings are damaged, the default firewall is loaded after a restart. Opening a service to everybody exposes it to the internet if your router lets it through. From version 2.3.52, switching the
firewall off, opening a service to everybody or letting in an address from outside your home network asks for your password again if you
have not entered it recently. **Do not
expose the dashboard to the internet** unless you know what you are doing; use a VPN instead.

## Notifications

*System → Settings → Notifications*: ntfy, Discord, Telegram, a webhook or e-mail, with quiet hours. Critical messages always come
through. Turn on at least one channel, so you hear about disk, sync and update problems. Every channel has its own minimum severity and
a button that sends a test message (save first).

New versions of apps (from version 2.3.45) are announced as *info*: by default a channel only sends *warning* and higher, so lower the
minimum severity of a channel to receive them there. They always appear in the notification list in the dashboard.

- **Telegram:** create a bot with @BotFather and copy its token. Send your bot a message first (or add it to your group), otherwise
  Telegram refuses to deliver. Enter the token and the chat ID (a number; a group starts with `-`; a public channel is `@name`).
- **Webhook:** Sharvara sends one JSON message by POST to an address you choose, for Home Assistant, Gotify, n8n or your own scripts.
  The message has `title`, `message`, `priority` (2, 5 or 8), `severity`, `class` (the kind of event), `host` and `time`. That is
  also the format Gotify expects (put the token in the address: `…/message?token=…`). An optional Authorization header, for example
  `Bearer …`, is sent along. Use an IP address in the address, not a name that ends in `.local`: the NAS cannot resolve those.

The bot token, the webhook address and the Authorization header are secrets: they are not shown again after saving, and they never
appear in an error message.

## UPS

*System → UPS*: connect a UPS with a USB cable and turn support on. By default the NAS shuts down cleanly at 20% battery or 5 minutes
remaining.

## Users

*Users* manages accounts for the dashboard. SMB users for file sharing are separate (see [Sharing files](shares.md)).

| Role | Can |
|---|---|
| **Viewer** | look only |
| **Operator** | also operate SnapRAID and Docker |
| **Admin** | everything; needs two-step verification |

## Restart and shut down

From version 2.3.24 the power button at the top right of the header (for admins) has **Restart** and **Shut down**. Both ask for confirmation, and for
your password again, and first tell you what is running and will be interrupted: running tasks, virtual machines (they get a clean
shutdown first, and are stopped after 90 seconds if they do not react), connected iSCSI clients and a disk replacement. Open
connections (SMB, NFS, SSH and this dashboard) are cut and Docker containers are stopped.

From version 2.3.46 the console shows the services that are being stopped instead of a splash screen, so you can see what the NAS is
still waiting for. The boot option `plymouth.shutdown=1` brings the splash screen at shutdown back. The NAS no longer waits half a
minute for a lock held by virtual machines before it starts shutting down. Docker stops its containers itself, together; a container
that does not react is stopped after its own stop timeout (10 seconds unless the app sets another one). Restarting Docker itself
restarts the containers too.

After **Restart** the page waits for the NAS and reloads itself when it is back, usually within one or two minutes. The dashboard is
reachable before Docker has finished starting; the Docker page says *starting…* until then. After
**Shut down** the NAS stays off until somebody starts it: the power button, IPMI or Wake-on-LAN.

## Logs

*System → Log* shows who changed what (a tamper-evident audit log) and the messages of the system services.
