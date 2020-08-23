# NTFS-3G

NTFS-3G is an open source cross-platform implementation of the Microsoft Windows NTFS file system with read-write support.

Please note that NTFS-3G and FUSE for macOS are independent projects. Should you run into NTFS-3G related issues please post the issues on the [Tuxera NTFS-3G support forum](http://tuxera.com/forum/viewforum.php?f=7) (inactive) or the [SourceForge mailing list](https://sourceforge.net/p/ntfs-3g/mailman/ntfs-3g-devel/).

  * [Installation](#installation)
    + [Auto-mount NTFS volumes in read-write mode](#auto-mount-ntfs-volumes-in-read-write-mode)
  * [Uninstallation](#uninstallation)
    + [Auto-mount NTFS volumes in read-write mode on macOS 10.15 Catalina](#auto-mount-ntfs-volumes-in-read-write-mode-on-macos-1015-catalina)
  * [Frequently Asked Questions](#frequently-asked-questions)
    + [1. Why is NTFS-3G's write performance so poor?](#1-why-is-ntfs-3gs-write-performance-so-poor)
    + [2. After installing NTFS-3G, my Boot Camp volume stopped showing up in the "Startup Disk" preference pane. Is reinstalling macOS, Boot Camp, and Windows the only recourse?](#2-after-installing-ntfs-3g-my-boot-camp-volume-stopped-showing-up-in-the-startup-disk-preference-pane-is-reinstalling-macos-boot-camp-and-windows-the-only-recourse)
    + [3. I don't like the AppleDouble `._` files on my NTFS drive. Can I turn that off?](3-i-dont-like-the-appledouble-_-files-on-my-ntfs-drive-can-i-turn-that-off)

## Installation

**The following instructions assume that you know how to use Terminal. Doing this the wrong way could damage your operating system.**

First, download and install the latest release of FUSE for macOS from [http://osxfuse.github.io](http://osxfuse.github.io). You will need at least version 3.0.

Then, if you don't have it yet, install the package manager "Homebrew" as described on https://brew.sh.

Install NTFS-3G from Homebrew by opening a Terminal and entering the following command.

```sh
brew install ntfs-3g
```

After installing NTFS-3G you can manually mount NTFS volumes in read-write mode by executing the following commands in Terminal. Replace `/dev/disk1s1` with the actual NTFS partition you want to mount. You can find the partition name using `diskutil list`.

```bash
# unmount if necessary
sudo diskutil unmount /dev/disk1
# mount with ntfs-3g
sudo mkdir /Volumes/NTFS
sudo /usr/local/bin/ntfs-3g /dev/disk1s1 /Volumes/NTFS -o local -o allow_other -o auto_xattr -o auto_cache
# alternatively...
sudo /usr/local/bin/mount_ntfs /dev/disk1s1 /Volumes/NTFS
```

### Auto-mount NTFS volumes in read-write mode

Even though you have installed NTFS-3G, newly connected NTFS volumes will still be auto-mounted in read-only mode. To change this you need to replace Apple's NTFS mount tool `/sbin/mount_ntfs` with the one provided by NTFS-3G.

**It is important that you understand the security implications of what you are about to do. The mount tool is executed with root permissions. This means that NTFS-3G's mount tool will be executed with root permissions, too. Due to the way Homebrew installs software packages, NTFS-3G's mount tool is not protected from being tampered with by unprivileged attackers, essentially giving those attackers root access to your Mac. This is a major security risk. You have been warned.**

[See the guide for macOS 10.15 - Catalina](#auto-mount-ntfs-volumes-in-read-write-mode-on-macos-1015-catalina)
<details>
 <summary>SIP notes</summary>

On OS X El Capitan files in the `/sbin` directory are protected from being tampered with by a new security feature called System Integrity Protection (SIP). SIP does not protect you against the security threat outlined above.

To replace `/sbin/mount_ntfs` with the version provided by NTFS-3G you will need to reboot your Mac in recovery mode before proceeding. See https://support.apple.com/en-us/HT201314 for details on how to start the recovery system.
</details>

Once in recovery mode open a new Terminal window from the Utilities menu.
If volume is APFS, then it will need to be unlocked to install `mount_ntfs`. Let's assume that `Macintosh HD` is identified as `disk1s1`.

```sh
diskutil list
diskutil apfs unlockVolume disk1s1
```

To replace Apple's NTFS mount tool with the one provided by NTFS-3G execute the following commands in Terminal. This will back up the original mount tool to `/Volumes/Macintosh HD/sbin/mount_ntfs.orig`.

```sh
sudo mv "/Volumes/Macintosh HD/sbin/mount_ntfs" "/Volumes/Macintosh HD/sbin/mount_ntfs.orig"
sudo ln -s /usr/local/sbin/mount_ntfs "/Volumes/Macintosh HD/sbin/mount_ntfs"
```

## Uninstallation

To uninstall NTFS-3G, open a Terminal prompt and enter the following:

```sh
brew uninstall ntfs-3g
```

If you have replaced Apple's NTFS mount tool `/sbin/mount_ntfs` with the one provided by NTFS-3G to auto-mount NTFS volumes in read-write mode you will need to restore the original mount tool. 

<details>
 <summary>SIP notes</summary>
On OS X El Capitan files in the `/sbin` directory are protected from being tampered with by a new security feature called System Integrity Protection (SIP). You will need to reboot your Mac in recovery mode before proceeding. See above for details.
</details>

To restore Apple's NTFS mount tool execute the following command in Terminal.

```sh
sudo mv "/Volumes/Macintosh HD/sbin/mount_ntfs.orig" "/Volumes/Macintosh HD/sbin/mount_ntfs"
```

### Auto-mount NTFS volumes in read-write mode on macOS 10.15 Catalina

**This is a advanced guide. If you can't use Terminal please STOPPPPPPP**

- Reboot macOS to Recovery Mode (Turn on your Mac and immediately press and hold Command (⌘)-R.)
- Disable `SIP` with command `csrutil disable`, you need to reboot mac device. Please note reboot to Recovery Mode
- Open Terminal in Recovery Mode from `Menu bar` -> Utilities -> Terminal
- Get list disk available with command `diskutil list`
- Please flow a label `(synthesized)` - this is disk installed macOS. See `NAME` column, a name as `Macintosh HD - Data` - this is a general name, it can unlike your mac device.
- See `IDENTIFIER` in this row. A identifier like `disk2s1`
- Unlock this volume with command `diskutil apfs unlockVolume disk2s1`
- Go to system folder `sbin` with command `cd "/Volumes/Macintosh HD/sbin"`
- Backup apple original mount_ntfs use command `mv mount_ntfs mount_ntfs.orig`
- Set NTFS 3G as default mount_ntfs with command:
  ```bash
  cat > mount_ntfs << 'EOF'
  #!/bin/sh
  # fall back to the system version if ntfs-3g is gone.
  if [ -x /usr/local/sbin/mount_ntfs ]; then
    exec /usr/local/sbin/mount_ntfs "$@"
  else
    exec /sbin/mount_ntfs.orig "$@"
  fi
  EOF
  chmod +x mount_ntfs
  ```
- You can re-enable SIP with command `csrutil enable`
- Reboot to normal mac

## Frequently Asked Questions

### 1. Why is NTFS-3G's write performance so poor?

The `ntfs-3g` program opens and does I/O to the block device `/dev/disk[number]` of the NTFS volume in question. macOS does not have a VM buffer cache for block devices when they are accessed in this way. That is the most overwhelming factor, because both metadata operations and file data I/O boil down to read-writes by NTFS-3G to the block device.

Suppose we somehow automagically provided unified buffer caching for block devices by essentially making a disk look like a giant file. Even then, macOS and its buffer cache is really happy only when you do I/O that is in units of page size (4KB) and aligned on a page boundary. To get the most out of the I/O subsystem in macOS, `ntfs-3g` (or any other program for that matter) would really want to do I/O in multiples of 4KB.

For comparison, you should try writing to an NTFS disk image. You will see that it is considerably faster because you do have some caching in that case.

### 2. After installing NTFS-3G, my Boot Camp volume stopped showing up in the "Startup Disk" preference pane. Is reinstalling macOS, Boot Camp, and Windows the only recourse?

Relax. The "Startup Disk" preference pane is simply filtering out (that is, not displaying) any mounted volumes that it does not consider bootable. Its definition of a Boot Camp volume includes that the mounted volume either be of type `msdos` or `ntfs` - this is hardcoded into the preference pane plugin. This does not mean your Boot Camp volume has become unbootable. It is merely not showing up in the graphical user interface. You can hold the "opt" key during startup and choose the Windows partition to boot from. You can also remount it (read-only) using the NTFS file system built into macOS and it should start showing up in "Startup Disk".

### 3. I don't like the AppleDouble `._` files on my NTFS drive. Can I turn that off?

Yes! There are actually two approaches to removing them:
* You can add `-o noappledouble` to forcibly turn off access to these files. This is preferable for removable drives, since permissions don't really matter.
* You can remove the `auto_xattr` part from the mount options and replace it with `streams_interface=openxattr`. This completely opens up the NTFS streams interface for storing extended attributes, so AppleDouble files are no longer required.
  * If your ntfs-3g is built with `--enable-extra`, you can actually [map Windows users onto Unix permissions](https://www.mankier.com/8/ntfsusermap) and use it like a normal drive. You might want to turn off `inherit` so you can properly use `chmod`.

The `mount_ntfs` script comes with its own bunch of default options that you can change.

**Note:** AppleDouble files are meant for storing extended attributes like advanced ACL permissions (-o extended_security`) when there is none. If you turn AppleDouble off without an adequate xattr mechanism, [stuff can fail](https://github.com/osxfuse/osxfuse/issues/519).

**Note 2:** NTFS-3G had [a bug](https://github.com/osxfuse/osxfuse/issues/704) that prevents macOS from understanding when an attribute is missing. A fix is available, but it is yet to be included in a release.