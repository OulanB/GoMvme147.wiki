# GoMvme147 wiki

GoMvme147 emulates a Motorola MVME147 board and runs its firmware (147Bug), NetBSD, Linux, OS-9 and System V/68. Start with the [quick start](https://github.com/OulanB/GoMvme147/blob/main/Docs/quickstart.md); the reference documentation is in [Docs/](https://github.com/OulanB/GoMvme147/blob/main/Docs/index.md).

Step-by-step guest pages:
- [[NetBSD installation]]: from the boot tape to a multi-user NetBSD 11.1
- [[Linux]]: Linux 7.4 + Debian sid, started directly without 147Bug
- [[OS 9]]: OS-9/68K V3.2 with RomBug in the secondary ROM bank
- [[System V68]]: Motorola System V/68 R3V7 from tape

Conventions on these pages: `147-Bug>` is the firmware prompt, `#` a guest root shell, `$` a host shell. Paths such as `~/MVME/Images` are examples: use your own, the same in the configuration file.
