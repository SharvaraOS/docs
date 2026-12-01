# Installation

[← Contents](README.md)

## What you need

- A 64-bit Intel or AMD computer that starts in **UEFI** mode. Legacy BIOS does not work.
- One disk for the system. It is **erased completely** and is not used for your files.
- One or more other disks for your data.
- A USB stick, and a network cable.

The installation image (version 2.3.14 BETA) has been tested in a virtual machine with 4 processor cores, 4 GB of memory and a 40 GB system disk, and installed
completely on one real computer. Other hardware has not been tested.

## Secure Boot

The image is made to start with Secure Boot on. This worked on the real computer, and in the virtual machine.

- Some computers only accept it after you allow **Microsoft 3rd party UEFI CA** (the name differs per maker) in the firmware
  settings. If the stick still does not start, turn Secure Boot off.
- With Secure Boot on, the computer cannot hibernate.
- With an NVIDIA graphics card, turn Secure Boot off, or enroll the driver's key: see [NVIDIA and Secure Boot](apps.md#nvidia-and-secure-boot).

## Download and check

1. Download the ISO from <https://sharvaraos.com/>.
2. Check the download: its SHA-256 must equal the value on the download page.
3. Write the ISO to a USB stick as an exact copy, for example with balenaEtcher or Rufus in DD mode.

To get the SHA-256 of the file:

```text
Windows (PowerShell):  Get-FileHash .\<file>.iso
Linux:                 sha256sum <file>.iso
macOS:                 shasum -a 256 <file>.iso
```

## Run the installer

Start the computer from the USB stick. The installer is in English and uses a US keyboard layout.

1. The installer asks **which disk to use. That disk is erased.** The first disk in the list is preselected, so check the name and
   size. If you have disks with files you want to keep, it is safest to disconnect them during the installation.
2. Nothing is written until you answer **Yes** to *Write the changes to disks?*. The default answer is *No*.
3. When the installation is done, remove the USB stick and let the computer restart.

## First start

The first start takes a few minutes and asks a few questions on the screen of the NAS:

1. **Language:** English or Dutch.
2. **First administrator account** for the web dashboard. The password needs at least 12 characters.
3. **Console and SSH account** (optional, recommended): a Linux account with `sudo`. Without it nobody can sign in on the machine
   itself, because the `root` account is locked.
4. **Client certificate** (optional): only if you want administration to require a certificate as well. You get a PIN that is valid
   once and for 60 minutes. You can also turn this on later. Most people can skip it.

At the end the screen shows the address of the dashboard.

## First sign-in

1. Open `https://<address-of-your-nas>/` in a browser on the same network.
2. The browser warns about the certificate, because your NAS makes its own. Continue to the page. To get rid of the warning, import
   the certificate authority of your NAS: *System → Settings → Access*.
3. Sign in with the administrator account.
4. **Turn on two-step verification** under *System → Settings → Account*. Scan the code with an authenticator app. The pages for
   administration stay closed until you have done this.
5. Set your time zone under *System → Settings → System*. A new installation uses UTC.
6. Install the latest release under *System → Updates*.

Next: [create your storage pool](storage.md).
