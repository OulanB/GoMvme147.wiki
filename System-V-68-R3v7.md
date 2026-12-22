# Motorola System V/68 R3V7

System V/68 R3V7 installs from its tape and boots from disk to the console login. Its disk and tape drivers call the 147Bug SCSI firmware, so the emulated disk answers as the drive chosen at install. Reference: [Docs/sysv68-on-mvme147.md](https://github.com/OulanB/GoMvme147/blob/main/Docs/sysv68-on-mvme147.md).

## 1. What you need
- The R3V7 tape as a SIMH .tap image with 512-byte records (`Docs/mktape.py` writes one from the tape files).
- A disk image of 342614016 bytes (`truncate -s 342614016 sysv68.hpi`): the 330 MB of a CDC WREN IV 94171 formatted with 512-byte sectors; it answers INQUIRY as that drive.
- [Docs/configs/sysv68.config](https://github.com/OulanB/GoMvme147/blob/main/Docs/configs/sysv68.config): disk on target 0, tape on target 5, 147Bug 2.50.

## 2. Install
1. At `147-Bug>`: `bo 5,0` boots the tape (run `iot;t` first if the LUNs are not aligned on the SCSI addresses yet).
2. BOS installation: choose the disk type **m147cdcIV**, format the disk, create the root and usr file systems, install from the tape.
3. Boot from the disk: `bo 0`. Output ends with `Console Login:`; the first login is `setup`.

## 3. Console and shutdown
- The R3 defaults are teletype ones (erase `#`, kill `@`, intr DEL). In /.profile: `CERASE="^?"`, `CKILL="^U"`, `CINTR="^C"`; for the current session `stty intr '^C'` then `stty erase '^?' kill '^U'`.
- Stop: as root `shutdown -y -g0 -i0`, then reset or quit when the system says it can be powered off.
- Network: not tried yet.
