# Virtual machines

[← Contents](README.md)

![Virtual machines](images/virtual-machines.webp)

Virtual machines run on the NAS with KVM. Your processor must support virtualisation, and it must be turned on in the firmware
(BIOS/UEFI) of the computer.

## Create one

1. *Virtual machines*: upload an installation ISO with the **ISO files** card at the bottom of the page. Keep the tab open until the
   upload is done; an interrupted upload can be resumed.
2. Add a VM and choose a template: **Windows 11** (with TPM), **Windows 10**, **Linux** or **Other (BIOS)**.
3. Set processors, memory and the size of the virtual disk. The disk only takes space as the VM writes.
4. Choose where the disk goes. An **extra pool** is better suited than the main pool: parity only protects a virtual disk after a
   sync, and a VM changes its disk all the time.
5. Start the VM and open the **console** in the browser. Allow pop-ups for the address of your NAS.

For Windows, select the **VirtIO drivers ISO** in the wizard; without it the Windows installer does not see the disk.

## Network

| Choice | The VM |
|---|---|
| **NAT** | reaches the network but cannot be reached from it |
| **Bridge** | gets its own address from your router. First turn on the bridge for virtual machines under *System → Settings → Network* |

## Good to know

- Hardware can only be changed while the VM is off. Machine type, firmware and Secure Boot cannot be changed after creation.
- Turning off the TPM makes data protected by it, such as BitLocker, unreadable without a recovery key.
- A folder of the pool can be shared with a Linux VM without network (virtiofs). It is read-only unless you allow writing.
