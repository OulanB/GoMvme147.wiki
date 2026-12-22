# NetBSD 11.1 installation

The full console session of a minimal install, with every answer, is in [Docs/Netbsd11.1/Install.txt](https://github.com/OulanB/GoMvme147/blob/main/Docs/Netbsd11.1/Install.txt). This page gives the steps around it.

## 1. What you need
- A 147Bug image (2.42 to 2.50) in `~/MVME/Roms/`.
- The NetBSD 11.1 mvme68k CD image (`NetBSD-11.1-mvme68k.iso`), for the sets.
- A boot tape: the ready-made one linked in the README (`netbsd11.1boot8192.tap`), or your own:
  - patch BOOTST in the tape image (byte 0x30 at offset 0x19C -> 0x38) so that the whole install kernel is loaded (PR port-mvme68k/61074);
  - write the tape files in the order given by the NetBSD/mvme68k install notes with `Docs/mktape.py -b 8192 boot.tap <files>`.
- An empty disk image: `truncate -s 300M ~/MVME/Images/NetBSD_inst.hpi` (300 MB is enough for a minimal install; a size with a known geometry, such as 1992294400 bytes, is fine for a larger system).

## 2. Configuration
Start from [Docs/Netbsd11.1/mvme147_netbsd_install.config](https://github.com/OulanB/GoMvme147/blob/main/Docs/Netbsd11.1/mvme147_netbsd_install.config): disk on target 0 (mapped on its file, `SCSIMODE 1000000`), tape on target 5, CD-ROM on target 6 (`SCSIBUS 1000032`), and **`SERIAL_BAUD 1200`**: the 11.1 RAMDISK and GENERIC kernels have a serial driver race at boot (fixed upstream for the next release, see Docs/netbsd-11.1-zsc-race.md), and 1200 baud avoids it. Raise SERIAL_BAUD (115200) once you boot a patched kernel.

```sh
MVME_CONFIG=~/MVME/mvme147_netbsd_install.config ./GoMvme147
```

## 3. 147Bug
1. `env;d`, answer Y to update the NVRAM, give 33 for the CPU clock, Y to reset.
2. `iot;t`, answer Y to align the LUNs on the SCSI addresses and Y to save the map.
3. `bo 5,0` boots the install kernel from the tape.

## 4. Miniroot and sysinst
1. In the RAMDISK shell: `disklabel -i -I /dev/rsd0c` (a: 4.2BSD, b: swap), then copy the miniroot from the tape to the swap partition and make it bootable:
   ```
   mt -f /dev/nrst0 rewind
   mt -f /dev/nrst0 fsf 3
   dd if=/dev/nrst0 of=/dev/rsd0b bs=8k
   mount /dev/sd0b /mnt
   installboot /mnt/usr/mdec/bootsd /bootxx /dev/rsd0b
   umount /dev/sd0b
   halt
   ```
2. `147-Bug>reset` (Y to reset the SCSI bus), then `bo 0,,b:`; root device `sd0b`.
3. In sysinst: Install, keep the disklabel, minimal installation, sets from the CD-ROM. F12 switches the turbo on: extraction goes much faster.
4. `halt`, `reset`, `bo 0,,a:`, root device `sd0a`, then finish the configuration with `sysinst` (or by hand) as in Install.txt.

## 5. After the install
- Autoboot from the disk: set it in 147Bug (`ab`), then Save Config in the UI so that the BRAM is kept in the configuration file.
- Console comfort (Docs/configuration-guide.md section 3): `rtscts` on the console line of /etc/ttys, `kern.tty.qsize=16384` in /etc/sysctl.conf, `TERM=vt100`.
- Network: DHCP gives 10.0.2.15; `ssh -p 2222 user@localhost` from the host with `NET_HOSTFWD_TCP 2323:23,2222:22`. Remote X11: configuration-guide.md section 5.
- More RAM: up to 768 MB with the stock kernel; more with 8 KB pages and the patch of Docs/netbsd-3gb-8k-patch.md.
- Framebuffer console and X11: Docs/framebuffer.md (kernel with the drivers of Docs/Netbsd11.1/FrameBufferPatches).
- Boot disk not at target 0: `boot device: <unknown>` (PR port-mvme68k/57004), keep the system disk at target 0.
