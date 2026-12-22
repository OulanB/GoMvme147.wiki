# Linux 7.4 + Debian sid

Linux runs with a mainline kernel and four patches (memory above 16 MB with the 24-bit LANCE, 7990 TX fix, serial ports) plus the Em68030 framebuffer / input drivers. The emulator loads the kernel itself at reset (`LINUX_BOOT 1`): 147Bug does not run. Reference: [Docs/linux-on-mvme147.md](https://github.com/OulanB/GoMvme147/blob/main/Docs/linux-on-mvme147.md).

## 1. Kernel
- Prebuilt patched kernels are linked in the README; or build one on a Debian 13 VM (arm64 or amd64) with `gcc-m68k-linux-gnu`: linux-on-mvme147.md section "Building everything from scratch", step 1 (patches in Docs/Linux7.4rc7, `make mvme147_defconfig`, the `scripts/config` line, `make vmlinux`).
- The file for the emulator is the uncompressed ELF `vmlinux` (gzipped kernels are refused).

## 2. Root disk
On the same VM, step 3 of linux-on-mvme147.md: a 3800 MB image (`truncate -s 3984588800 debian.hpi`), ext4 on the whole disk, `debootstrap --arch=m68k --foreign` from debian-ports, second stage under qemu-m68k, then the basic configuration: root password, hostname, static 10.0.2.15 in /etc/network/interfaces, resolv.conf 10.0.2.3, fstab, and gettys on ttyS0-3 in /etc/inittab (`T0:23:respawn:/sbin/getty -L ttyS0 38400 vt100`).

## 3. Configuration and boot
Copy `vmlinux` and `debian.hpi` to `~/MVME/Linux/` and use [Docs/configs/linux.config](https://github.com/OulanB/GoMvme147/blob/main/Docs/configs/linux.config):
```
RTC_BASE 1970
LINUX_BOOT 1
LINUX_KERNEL ~/MVME/Linux/vmlinux
LINUX_CMDLINE earlyprintk console=tty0 console=ttyS0,38400 lpj=48640 root=/dev/sda rw
```
- Login on Serial 0, on the F11 framebuffer window (getty on tty1), or `ssh -p 2222 root@localhost`.
- `lpj=48640` fixes the delay loop (a calibration made while the turbo boosts would make `udelay()` far too long at nominal speed).
- Stop with `halt` in the guest; save the disk image if it is a RAM copy (`SCSIMODE 0`).

## 4. Framebuffer, keyboard, X11
- `FRAMEBUFFER 1024x768x16` (or x32; 8 bpp is refused by the driver).
- Keyboard layout: `console-setup keyboard-configuration`, the same layout as the host (the paste types the host layout).
- X11: `apt install xorg twm xterm`, XkbLayout in /etc/X11/xorg.conf.d; keep `PASTE_RATE 100` for pastes into X. Details in linux-on-mvme147.md.
