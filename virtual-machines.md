# Virtual machines

[← Contents](README.md)

![Virtual machines](images/virtual-machines.webp)

Virtual machines run on the NAS with KVM. Your processor must support virtualisation, and it must be turned on in the firmware
(BIOS/UEFI) of the computer.

## Create one

1. *Virtual machines*: upload an installation ISO with the **ISO files** card at the bottom of the page. Keep the tab open until the
   upload is done; an interrupted upload can be resumed.
2. Add a VM and choose a template: **Windows 11** (with TPM), **Windows 10**, **Linux** or **Other (BIOS)**.
3. Set [CPUs and memory](#cpus-and-memory) and the size of the virtual disk. The disk only takes space as the VM writes.
4. Choose where the disk goes. An **extra pool** is better suited than the main pool: parity only protects a virtual disk after a
   sync, and a VM changes its disk all the time.
5. Start the VM and open the **console** in the browser. Allow pop-ups for the address of your NAS.

For Windows, select the **VirtIO drivers ISO** in the wizard; without it the Windows installer does not see the disk.

### Remove an ISO

Use the **Delete** button next to an ISO in the **ISO files** card. The confirmation tells you what will happen, including what the next
sync will see: a large ISO on a small pool can be more than the limit of the Safety Engine, and the sync then waits in
[quarantine](troubleshooting.md#the-sync-is-blocked-quarantine) until you approve it. An ISO that a VM has attached cannot be deleted;
the message names the VM. Remove the ISO from that VM first (edit the VM while it is switched off) or delete the VM.

The ISO folder can also be reached through a [share](shares.md), for example to copy ISOs in or to remove several at once. From version
2.3.19 an ISO uploaded on this page belongs to the group *users*, so people who log in to the share can rename, overwrite and delete it.

## CPUs and memory

| Setting | Meaning |
|---|---|
| **Virtual CPUs**, **Cores**, **Threads** | The VM gets the product of the three, at most what the NAS has. Windows Home uses only 1 virtual CPU and Windows Pro at most 2, so for Windows raise the cores instead |
| **CPU mode** | **Host Passthrough** (default): the VM sees the processor of the NAS with all its features, the fastest choice. **Host Model**: a standard processor model close to it, easier to move to other hardware |
| **CPU set** | Optional, for example `0-3,8-11`: keeps the VM off the other cores. The NAS and other VMs can still use the chosen cores |
| **Memory type** | **Fixed**: the VM always has all of its memory. **Balloon**: a minimum and a maximum |

With **Balloon** the VM starts with the minimum and takes more, up to the maximum, only when it is about to run out. It does not
give that memory back by itself. The system in the VM needs the balloon driver; Linux has it. With Windows this has not been
tested and the VM may stay at the minimum: choose **Fixed** if you are not sure.

A balloon VM made before version 2.3.15 stays at its minimum. Shut it down, open **Edit** and apply the change that is offered.

## Graphics card for a VM (GPU passthrough)

A VM can get a graphics card of the NAS for itself.

> **Tested with one real graphics card.** So far passthrough has been tested with a GeForce GTX 1060, and with an emulated card
> in a virtual machine. How other cards behave is not known yet.

**Before you start**

- Turn on virtualisation and **VT-d** (Intel) or **AMD-Vi** (AMD) in the firmware (BIOS/UEFI) of the computer.
- From version 2.3.16 on, the NAS recognises its network card by the MAC address, so the card keeps its name when you add, remove
  or move another card. Restart once after updating to 2.3.16 or later before you change hardware. A USB network card already has a
  name based on its MAC address; wireless cards are not covered. This has been tested in a virtual machine, not on real hardware:
  have a monitor and keyboard at hand.
- A card that is set aside is no longer available to the NAS itself and to its apps (containers).
- If it is the card that shows the screen of the NAS, the NAS has no picture on it any more, also not when something is wrong.
  With built-in graphics in the processor, make that the primary display in the firmware.

**Steps**

1. *System → GPU*, under **Graphics cards for virtual machines**: tick the card, view the preview and apply. All functions of the
   card, such as its sound output, are set aside together.
2. Wait until the progress shows that the operation is done (a minute or two: the boot files are rebuilt), then restart the NAS.
   The card then shows **Set aside for virtual machines**.
3. Add a VM, or shut one down and open **Edit**, and tick the card under **GPU**. A modern card works best with machine type q35
   and UEFI.

| Option under GPU | Meaning |
|---|---|
| **Hide from MSR** | The VM cannot see that it runs on KVM. Only needed for drivers that refuse to work in a virtual machine; current NVIDIA drivers do not need it |
| **Ensure Display Device** | On: the VM also has a virtual screen, shown by the browser console. Off: only a monitor on the graphics card shows a picture |

The driver for the card is installed **inside the VM**. The NAS does not need a driver of the maker for this.

**Limits**

- A VM with a graphics card has fixed memory, and can have at most 4 cards.
- One card can belong to several VMs, but only one of them can run at a time.
- Some cards cannot be set aside, for example graphics built into some processors, or a card that shares an IOMMU group with
  another device. The page says why; another slot on the motherboard can help in the second case.
- A VM does not start when its card is gone or no longer set aside.
- To use the card on the NAS again: remove it from every VM, untick it under *System → GPU*, apply and restart.
- Passthrough together with Secure Boot has not been tested.

## Network

| Choice | The VM |
|---|---|
| **NAT** | reaches the network but cannot be reached from it |
| **Bridge** | gets its own address from your router. First turn on the bridge for virtual machines under *System → Settings → Network*. One bridge serves any number of virtual machines. It can sit on a network card, on a [bond](system.md#network) or on a VLAN, so virtual machines can live in their own VLAN. A bridge that still has a virtual machine on it cannot be removed |

## Good to know

- Hardware can only be changed while the VM is off. Machine type, firmware and Secure Boot cannot be changed after creation.
- Turning off the TPM makes data protected by it, such as BitLocker, unreadable without a recovery key.
- A folder of the pool can be shared with a Linux VM without network (virtiofs). It is read-only unless you allow writing.
