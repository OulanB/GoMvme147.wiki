# OS-9/68K V3.2

OS-9 comes from the OS-9 68K SDK v12 (`PORTS/MVME147`). Its RomBug and ROM bootfile go in the secondary ROM bank; 147Bug stays in the first bank. Reference: [Docs/os9-on-mvme147.md](https://github.com/OulanB/GoMvme147/blob/main/Docs/os9-on-mvme147.md).

## 1. Configuration
[Docs/configs/os9.config](https://github.com/OulanB/GoMvme147/blob/main/Docs/configs/os9.config):
- `ROM_BANK2 …/PORTS/MVME147/CMDS/BOOTOBJS/ROMBUG/rombugger` (1 MB),
- `RTC_BASE 1900`, `CTRLH 1` (Backspace sends DEL, which RomBug and the patched term descriptor expect),
- a disk image of its own on target 0. Keep a configuration file for OS-9 only: its NVRAM lives in the BRAM.

## 2. First start
1. At `147-Bug>`, start RomBug: `G FFA00416` (or set ROMboot in 147Bug: it then prints "Searching for ROM Boot" and starts it itself).
2. RomBug resets the board once, then reports the NVRAM as corrupted: answer yes to the reconfiguration, board memory 0x02000000, board ID 15, Enter for the VME interrupt levels, booter priority list (e.g. 53: lr, then hs).
3. At `RomBug:` type `g`, then `lr` (boot from the ROM bootfile) or, once the disk is prepared, `hs` (boot from the disk).

## 3. Bootable disk
- `format /h0fmt` (512-byte sectors), copy the SDK CMDS and SYS by FTP from the host (active FTP works through slirp; convert CR LF to CR first).
- `os9gen -e -b=512 /h0fmt <modules>` (or `-z=bootlist` for a custom bootfile with the network modules), then `hs` boots from h0 and runs SYS/startup.
- Network: the SYS/startup of os9-on-mvme147.md (ndbmod database built at each boot, `ipstart`, DNS 10.0.2.3, telnetd and ftpd); telnet from the host with the 2323 -> 23 forward.

## 4. Notes
- Large pastes through the pty lose characters (sc147 uses XON/XOFF): let screen handle XON/XOFF (`defflow on`).
- Disk images in RAM copy are only written when you save them from the UI.
