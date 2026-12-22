# GoMvme147: overall review and possible evolutions (2026-12-13, updated 2026-12-22 after s84)

A snapshot of what the emulator does today, what is known to be missing or approximate, and a ranked list of possible next steps. Sources: the project docs (configuration-guide, debugger, framebuffer, os9-on-mvme147, sysv68-on-mvme147, linux-on-mvme147, upstream-patches, emulateur-thread-turbo, cpu30-decodage-audit, fpu-68881-emulation, lance-7990-network, interface-utilisateur, netbsd-11.1-zsc-race) and the sources up to s83.

What changed since the first version (s69-s83, 2026-12-14 to 12-18): Linux/m68k runs (item C1 done), serial scheduler with exact character times (A3 done), trace reference regenerated after s76 (A1 done), guest clock and turbo fixes, progressive and rate-limited framebuffer paste, Linux settings and two new UI windows, four Linux kernel patches ready for upstream.

s84 (2026-12-22): scripted regression run and four trace references (D1 and D3 done, see configuration-guide.md section 2.1).

## 1. Current state

### Guests validated
| Guest | State |
|---|---|
| 147Bug 2.42, 2.43, 2.44, 2.50 | boot, confidence test, autoboot (2.43+ needs the s66 `BUG_FREQ_MAX` cap and the s66d WD33C93 interrupt fix) |
| NetBSD 11.1 mvme68k (O2S, O2SFB, GENERIC with the zs fix) | multi-user, native kernel builds (`make kern_tc.o` 26.0-26.9 s), network, X11 on the framebuffer, 3 GB of VME RAM with 8 KB pages; `.o` files identical to a cross build |
| NetBSD 9.5 | boots (bootst patched) |
| NetBSD 1.6.2 | stops during the SCSI probe (LUN 1 CHECK CONDITION, not investigated) |
| OS-9/68K V3.2 (RomBug in bank 2) | ROM and disk boot, RBF on two disks, SoftStax network, all four 147Bug versions |
| System V/68 R3V7 | installed from a tape built with a Python script; boots from disk to `login:` (sysv68-on-mvme147.md) |
| **Linux 7.4.0-rc7 + Debian sid m68k** (s74-s83) | direct boot without 147Bug (`LINUX_BOOT 1`), up to 3 GB, wd33c93 SCSI, LANCE (apt, ssh), m48t59 RTC, framebuffer console and X11 (twm, xterm), the four SCC ports as ttyS0-3 with serial console (kernel patch 4); CoreMark 382-388 it/s (NetBSD 402) |
| VxWorks boot ROM (vxbbe2) | present in bank 2; no full VxWorks image tested |

### Subsystems
| Area | Files | State |
|---|---|---|
| 68030 core | cpu30_*.c, ea30, mem30 | complete instruction set, all 47 829 executable opcodes on the fast path, fused functions; cycle counts approximate (cache hit timing, no DRAM wait states); trace on change of flow (T0) not implemented; instruction / data caches not modelled (CACR stored only). s76: format B bus error frame stacks the PC of the faulted instruction at +$02 (next PC kept at +$1C for an RTE without rerun), needed by Linux exception fixups |
| MMU | mmu30*.c | full table walks, ATC 22 entries, TT0 / TT1, PTEST / PLOAD / PFLUSH, debugger views |
| FPU 68881/68882 | fpu881.c | exact extended arithmetic for the basic operations, pre-instruction exceptions, FSAVE / FRESTORE frames per model; transcendental functions through host doubles; no 68882 timing table |
| Memory / bus | bus.c, mem30 | on-board + VME RAM up to 3 GB, two ROM banks from files, page cache (>99 % hits), VME rule from the VMEchip |
| PCC | pcc.c | timers, interrupts (vector supplied by the PCC for the SCCs, used by NetBSD and Linux), SCSI DMA (table walk), ABORT, PURESET; printer port only decoded (no output) |
| MK48T02 / BBRAM | io.c | host clock or emulated time (RTC_FIXED, start date per configuration with `RTC_FIXED_DATE`, s84); year base `RTC_BASE` any year 1900-2099 (s75: 1968 NetBSD, 1970 Linux, 1900 OS-9); READ bit latch |
| Z85C30 x2 + terminals | serial.c, terminal.c, term_core.c, pty.c | 4 ports, SDL VT100 / pty / both, RTS/CTS with DTR, console dump; one absolute deadline for the four channels, exact character times at SERIAL_BAUD (s72); s78: an unread receive FIFO keeps the I/O busy only with receive interrupts enabled |
| WD33C93A + devices | scsi*.c | Select-and-Transfer, polled and DMA, disk (RAM copy or mmap, any size up to 2 TB), CD-ROM, tape; behaves as a 33C93A; s77: MODE SENSE(10) / MODE SELECT(10), page 0Ah on request |
| LANCE Am7990 + slirp | lance.c, net.c | DHCP, DNS, host forwards from the config, FTP active mode, pcap; NAT only; 1.16 MiB/s (s73); s81: SIGPIPE ignored (libslirp writes to closed sockets) |
| VMEchip | vmechip.c | registers, SYSRESET, VME access rule; no VME interrupter / mailbox use by any guest |
| Framebuffer, keyboard, mouse | fb.c | EMFB / EMKM (Em68030 compatible), 8 / 16 / 32 bpp, wheel; host-layout paste fed progressively (s79) at `PASTE_RATE` characters per second of guest time (s83, default 100), progress in the window title; polled by the guest drivers (NetBSD drv59-62, Linux em68030fb / em68030input) |
| Linux loader | linux.c | kernel ELF + bootinfo + initrd + relay staged high in RAM; debugger command `linux [go]` at the 147Bug prompt, or direct boot at reset (PCC vector base and SCC A set as 147Bug would); config lines `LINUX_*` and "Linux" UI window (s82); s84: direct boot also in TRACE_MODE, fixed BI_RNG_SEED there |
| Debugger | debugger.c | breakpoints, watchpoints, vector stops, history, symbols, I/O / MMU / FPU views; cycle-exact with the fast loop |
| UI / config | ui.c, microui.c, system.c | every keyword except BRAM; windows Linux and Keyboard (closed by default, s82 / s83); layout not saved |
| Regression | tools/regress.sh, regress.list, system.c | s84: headless, unpaced TRACE_MODE runs per compiler, four references (NetBSD with 147Bug 2.42 and 2.50, OS-9 with scripted console input, Linux direct boot), about 1 min 40 in all; 4-lane trace hash (62-66 MIPS against 46); identical traces with Apple clang 21 and gcc 15. Not yet in the script: test68k (guest program) and the FPU unit tests |
| Hosts | | macOS arm64 (main), Linux arm64 / x86_64 (s56); no Windows build |

### Performance
Turbo: about 500-600 MHz equivalent, 100 MIPS on `make kern_tc.o` (26.0-26.9 s); normal mode at 200 MHz: 33 MIPS. In turbo the guest clock never runs more than 1 ms ahead of real time (s78). A NetBSD GENERIC `make` takes about 1 h 40; a large build (gdb) about 17 h 45, against 2 h 15 under QEMU virt68k (JIT). Linux: apt 135 MB in 3 min 16 s (1039 kB/s peak). Idle: about 1 % of a host core.

## 2. Known open points

Resolved since 2026-12-13: trace reference (regenerated after s76), serial timing (s72), guest clock running ahead at rest (s78), framebuffer paste truncated (s79) and X server memory exhaustion on large pastes (s83), Linux exception fixups (s76), SIGPIPE crash (s81).

1. **RTC vs emulated time**: the MK48T02 follows the host clock while CPU and timers follow emulated time (147Bug 2.43 RTC check, worked around by `BUG_FREQ_MAX`; kept by decision, see A2). s84: the check time-out is calibrated for a real CPU speed, so it also fails with RTC_FIXED above about 30 MHz; references running 147Bug 2.43+ use CPUFREQ ≤ 30 MHz.
2. **SDL VT100 terminal**: `ESC [ ? 2 l` switches it to VT52 mode and it stays there (sender not identified); characters >= 0x80 displayed as `?`. OSC sequences (Debian's `ESC ] 3008`) are already swallowed.
3. **OS-9 large pastes** through the pty lose characters: sc147 uses XON/XOFF and the emulator does not hold its input on XOFF.
4. **NetBSD 1.6.2** SCSI probe stops after LUN 1 CHECK CONDITION.
5. **CD-ROM**: an unhandled command was seen in a trace; eject prevention not supported.
6. **FPU**: transcendental functions in double precision only; no 68882 timing table; dead QUICK_FPU code.
7. **CPU**: trace on change of flow (T0) is a TODO; CMP2 / CHK2 never exercised by a guest test.
8. **EMKM**: no interrupt, the guest drivers poll at 100 Hz; X under Linux is slow (software rendering).
9. **Keyboard**: the paste and the key positions follow the host layout; the guest must use the same layout (fr Mac here). No layout table in the emulator.
10. **UI**: hot rebuild of the SCSI bus (type changes wait for the next start); window layout not saved.
11. **Network**: NAT only; two emulators (or QEMU) cannot share a segment.
12. **Linux guest**: BogoMIPS cosmetic (Linux assumes 8 cycles per delay loop, the emulator charges about 6.85; `lpj=48640`); kernel patches 1-4 tested only in the emulator.
13. Older docs (cpu30-decodage-audit, lance-7990-network) are still in French and partly outdated.

## 3. Possible evolutions

Effort: S = a session, M = a few sessions, L = a project in itself. "Trace" = changes the TRACE_MODE reference.

### A. Fidelity and robustness
| # | Item | Effort | Trace | Benefit |
|---|---|---|---|---|
| A1 | **Done (2026-12-17)**: reference regenerated after s76 (124 lines), re-checked at s77, s78, s80, s82 | — | — | done |
| A2 | ~~MK48T02 on CPU cycles while 147Bug runs~~ — **decided 2026-12-16: keep `BUG_FREQ_MAX`** (s70 version written, not adopted) | — | — | — |
| A3 | **Done (s71-s73)**: one absolute serial deadline, serial and LANCE activity keep turbo; console at full SERIAL_BAUD, FTP 1.16 MiB/s | — | — | done |
| A4 | pty / SDL input held on XOFF when the guest uses software flow control | S | no | OS-9 large pastes |
| A5 | Identify the DECANM sender (`fprintf` in csi_mode), and Latin-1 glyphs in the SDL terminal | S | no | cleaner SDL consoles |
| A6 | Trace on change of flow (T0) | S | no | completeness (debuggers that use it) |
| A7 | CD-ROM: log and implement the missing command(s); PREVENT/ALLOW | S | no | fewer surprises with other installers |
| A8 | NetBSD 1.6.2 SCSI probe (SCSI_DEBUG + map) | M | no | older guests; probably a SCSI-1 / sbic detail |
| A9 | Keyboard layout table in the Keyboard window (fr / us, pc / mac) instead of the host layout | S-M | no | paste and keys right whatever the host layout |

### B. Performance
| # | Item | Effort | Trace | Benefit |
|---|---|---|---|---|
| B1 | Single deadline counter for PCC, LANCE and serial in the loop (I/O flushes pending cycles first) | M | yes | fewer per-instruction checks (serial part done by A3) |
| B2 | Threaded dispatch (`musttail` at the end of each fast function) | M-L | must stay identical | classic 10-30 % on interpreters |
| B3 | Fast-forward during STOP (jump to the next deadline) | S-M | yes | lower idle cost, faster timer-bound waits |
| B4 | EMKM interrupt + guest drivers using it | M (guest kernels too) | no (FB off in trace) | idle guest with X stops polling at 100 Hz |
| B5 | Framebuffer: dirty rows instead of one global flag | S | no | less conversion work at high resolutions (1280x1024x32 under Linux) |
| B6 | A JIT / dynamic translation | L | n/a | the only way to approach QEMU speed; large and risky, at odds with the cycle-exact trace |

### C. Features
| # | Item | Effort | Benefit |
|---|---|---|---|
| C1 | **Done (s74-s83, 2026-12-18)**: Linux/m68k with Debian sid (see section 1 and linux-on-mvme147.md). It confirmed the device models (no WD33C93, PCC or SCC change needed; one CPU fix, s76, and two SCSI commands, s77) and found four guest kernel bugs or gaps (upstream-patches.md) | — | done |
| C2 | Machine state snapshot / restore (CPU, MMU, FPU, devices, RAM, disks) | L | instant boot to a known state, debugging from a saved point, faster regression runs |
| C3 | Shared Ethernet segment: UDP multicast engine compatible with QEMU `-netdev socket,mcast=`; or vmnet (macOS) / tap (Linux) bridge | M | several emulators (or QEMU guests) on one LAN; NFS root / netboot tests |
| C4 | Printer port to a file (PCC printer registers already decoded) | S | `lpr` from the guest, OS-9 printer driver |
| C5 | Hot SCSI bus rebuild from the UI; saved UI layout | S-M | convenience |
| C6 | Guest -> host clipboard (EMKM extension + small guest tool, or through the pty) | M | convenience in X |
| C7 | Windows host build (pty and net engine are the missing parts) | M | portability |
| C8 | Other guests: a full VxWorks image; SYSTEM V/68 beyond `login:` (network, X?) | M each | coverage of VMEchip and PCC paths no current guest uses |
| C9 | Second CPU board / VME devices (e.g. a VME serial or disk board model) | L | only if a guest needs it |

### D. Tests, tooling, documentation, upstream
| # | Item | Effort | Benefit |
|---|---|---|---|
| D1 | **Done (s84, 2026-12-22)**: tools/regress.sh (build per compiler, headless, unpaced, exit code, record mode, scripted console input). Left: test68k as a scripted NetBSD reference on a separate frozen disk, the FPU unit tests (in another session), a Linux CI | — | done (remainder S) |
| D2 | Device unit tests in the sandbox style (WD33C93 sequences polled / DMA, SCC timing, LANCE rings) | M | catches regressions without a full boot |
| D3 | **Done (s84)**: references 147Bug 2.50 (25 MHz), OS-9 (RomBug, `g` / `hs`), Linux direct boot (Debian, serial getty); ref5 replaced by ref6 (same execution, new hash) | — | done |
| D4 | Translate and refresh cpu30-decodage-audit.md and lance-7990-network.md; one index doc that links all docs | S | one coherent English documentation set |
| D5 | NetBSD: follow up PR port-mvme68k/61074 (bootst) and 57004 (boot device); 61075 (zs) superseded by the upstream SPL fix; document the NetBSD 3 GB / 8 KB-page / network kernel patch | S | unpatched releases boot as-is |
| D6 | Transcendental FPU functions in extended precision, checked against a reference | M | exact results for math-heavy guest code |
| D7 | Linux upstream (upstream-patches.md): send L1-L4, write L5 (defconfigs) and L6 (wd33c93 messages), ask linux-m68k for a real MVME147 test; Em68030 guest driver fixes to their author | S-M | Linux on MVME147 with more than 16 MB and with serial ports, for everyone |
| D8 | Linux vs NetBSD timing at fixed CPUFREQ (`make`, CoreMark) | S | compares the systems without the turbo variation |

## 3b. Long term: SMP (user plan, 2026-12-15)
Patches exist to add multiprocessor support for the 68030 and later to NetBSD 11.0 and to QEMU. Plan: one host thread per emulated CPU, SMP invisible when the guest does not use it.
- Step 1: restructure the 68030 / 68882 / interrupt emulation into one complete C structure per CPU, so that several can be instantiated (today `cpu` is a macro on a single global, and System mixes CPU and board state).
- Interrupts and devices stay on CPU 0 at first.
- Page caches: one per CPU (they cache that CPU's translations, like its ATC); write paths need at least a lock; CAS, CAS2 and TAS must be atomic between threads.
- Points to check before starting (Claude's notes, not decided):
  - which hardware the patches expect for the second CPU and for inter-processor interrupts: the MVME147 is a single-CPU board, so the patches probably target QEMU virt68k or a virtual device that would need emulating;
  - memory ordering: the 68030 is strongly ordered, the arm64 host is not; QEMU adds barriers for this;
  - CAS / TAS: guest memory is big-endian in System.ram, so an aligned long can use a host 32-bit atomic with byte-swapped values; CAS2 on two unrelated addresses needs a lock;
  - devices reached from another CPU need a global I/O lock (like the QEMU big lock);
  - TRACE_MODE: keep a deterministic mode that interleaves the CPUs in one thread (round robin per slice), so the trace reference stays usable.

## 4. Suggested order (2026-12-22, agreed with the user)
Linux upstream (D7) is followed in a separate session (upstream-patches.md). The repository is public and cited in the patches, so usability for outside users moved up.
1. ~~**D1 + D3**~~ done 2026-12-22 (s84). Remainder when convenient: test68k reference, FPU unit tests, Linux CI.
2. **D5**: NetBSD PR follow-up (61074, 57004; close 61075), document the 3 GB / 8 KB-page / network kernel patch.
3. **D4** + quick start: English docs, index doc, example config per guest.
4. Small visible fixes: **A9** keyboard layouts, **A5** DECANM sender / Latin-1, **A4** XOFF, **B5** dirty rows.
5. Performance, now that D1 is in place: **B3** STOP fast-forward, then **B1**, then **B2** (each checked with tools/regress.sh; B1 / B3 change the references: re-record them from code that passed the old ones, and check that only the expected fields move).
6. **C2** snapshots together with SMP step 1 (3b): both need CPU / MMU / FPU / IRQ state isolated in structures.
- **C3** shared network segment: set aside (2026-12-22), ssh / scp through the host forwards are enough for now.
- Later: A6, A7, A8, C4, D6, D8, C7, C8, B4; B6 (JIT) at odds with the cycle-exact trace.
