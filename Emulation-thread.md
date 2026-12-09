# GoMvme147: emulation thread, turbo and performance (2026-11-24, updated 2026-11-27)

## Architecture
- Cpu30_RunFor() runs in a dedicated SDL thread (emu_main); the main thread only handles events, the UI and display (SDL_HINT_MAIN_CALLBACK_RATE = 60). The loop lives in cpu30_exec.c with the instruction inlined (doOp30).
- Slices of 1 ms nominal (N = System.freq / 1000 cycles).
- Normal mode: 1 ms deadlines (SDL_DelayNS, not SDL_DelayPrecise which busy-waits); more than 30 ms late -> resync without catch-up. Fixed time base cycles160k = freq / 160000 (deterministic).
- Turbo mode (F12, or TURBO 0/1): no waiting while the CPU works. The time base is servoed to real time: PCC ticks produced (via tcycles) are counted and cycles160k is chosen to produce the elapsed real time + 1/2 of the gap. A plain frequency measurement does not work, because STOP counts 1200 cycles per pass.
- Turbo idle rule: if more than 50 % of a slice is spent in STOP, pace at nominal speed (never below System.freq). Since s15 this rule is skipped while a SCSI command is active (`io_wait = io0 || System.Io.Scsi.active`), so disk I/O keeps turbo speed.
- Turbo is forced off while PC is in the 147Bug ROM (FF800000-FF83FFFF). This fixed the old turbo start-up problem (147Bug measured 0 MHz, stopped the MK48T02 oscillator, NetBSD then reported "oscillator is stopped").
- System_SetTimeBase(cycles160k): PCC, LANCE (derived from cycles160k), serial and pty through System.freq_eff (uint64, may exceed 4 GHz when idle in turbo).
- System_Pause/Resume (nestable, waits for the actual stop) around state changes from the main thread (config, disks, reset, debugger). The UI does not pause: normal speed while the UI is shown, turbo restored on exit.
- Terminals: one recursive SDL_Mutex per terminal protects the screen (Terminal_Send / Terminal_Draw, snapshot drawn without the lock since s10) and the input queue.
- System_StopEmu() first in SDL_AppQuit.

## Related fixes
- STOP during a SCSI command: `System.dcycles += System.Io.Scsi.active ? 8 : 1200;` (the WD33C93 advances one step per "instruction", DMA 1 byte per tick: otherwise ~27 KB/s while the CPU waits for the disk).
- SERIAL_BAUD in the config (default 19200, 0 = instantaneous); 115200 is enough for a responsive console.
- Title (once per second): MHz outside STOP, MIPS, load % (share of cycles outside STOP), (turbo).

## Guest console tty queue (2026-11-27)
- NetBSD's default tty queue is 1024 bytes and the output high-water mark is capped by the queue size: a line longer than ~1 KB (make depend command lines are ~1200 characters) blocks the writing process until the console drains at SERIAL_BAUD.
- `kern.tty.qsize=16384` in /etc/sysctl.conf, effective after a reboot, also for the console (`stty -a`: queue = 16384).
- `time make depend` (GENERIC, output on the console): 2663 s (first native build) -> 2026 s (queue 1024) -> **1199 s** (queue 16384: 865 user, 306 sys). With output redirected to a file: 1175 s. The remaining ~24 s is the real output time at 76800 baud; SERIAL_BAUD 0 would gain almost nothing.
- Conclusion: the smaller gain on make depend was not SCSI I/O, it was the console queue. CPU time is the same in both cases.
- Full guest configuration: see `configuration-guide.md`.

## Deterministic regression tests (2026-11-25)
- Automatic boot: AB in 147Bug (confidence test left active: tests CPU/MMU/FPU), GENERIC kernel with `config netbsd root on sd0a type ffs`; disks not saved between two runs (manual save from the UI only).
- RTC_FIXED (io.c, compile option): fixed date 1795608000 (2026-11-25 12:00 UTC), then clock at the pace of emulated time (System.cycles / freq_eff, monotonic); NET_OFF (net.c); TURBO 0; no input; config not saved between runs. RTC_FIXED must be off in normal use.
- TRACE_HASH (system.c + cpu30_int.h, compile option): 64-bit FNV-1a of PC, SR, D0-A7, cycles after each instruction; env variables MVME_TRACE_FILE, MVME_TRACE_SHIFT (default 24: one line per 16 M), MVME_TRACE_REF (line-by-line comparison, message + "TRACE_HASH: STOP" line for a breakpoint), MVME_TRACE_FROM/TO (detail window: one line per instruction with registers and disassembly). FILE == REF -> written to FILE.cur.
- Reference: ~2.05 G instructions up to `login:` (122 lines). Validated up to S7. The guest configuration changed on 2026-11-27 (new kernel, sysctl): the reference must be re-recorded if needed again.
- Cycles are part of the hash and fix the moment of interrupts: every fast function must count exactly the same cycles as the generic path.
- Pitfall: a terminal left in a moved folder (inode) compiled the reference copy; check with `pwd -P`.
- Sandbox side: table comparison before/after a reorganisation = field-by-field dump of __ops after Cpu30_InitOps; comparison of exported symbols; comment-only changes checked by comparing the sources with comments stripped (`gcc -fpreprocessed -dD -E -P`). main.c, system.c, bus.c, ui.c, net.c, terminal.c do not fully compile in the sandbox (SDL, Roms, slirp): -fsyntax-only with stubs.
- Turbo measurements: noise of about ±0.25 s between warm runs; compare over 3 to 5 runs.
- PROFILE_OPS (cpu30_exec.c): executions per opcode, file MVME_OPSTATS (default opstats.txt), used to choose the fused functions. PROFILE_POLL: most frequent (PC, address) of TST.B d16(An) wait loops, file MVME_POLLSTATS.

## Optimisation history (all validated with TRACE_HASH)
- Steps A-C: EA split into descriptor `EA` and value `EAV`; instruction state in MC680x0 (s, d, result, vector, wead) initialised at the start of each instruction; `cpu->ope/opf/opp` const pointers into the tables; PMMU working copy `cpu->opx`.
- Steps 1-2: inline instruction fetch with the `pc30_code` shortcut; Io_Interrupt() only if irq_dirty or source = SCC; mem30.h (exported page cache + inline fetch30/get30/put30, miss -> full function).
- _QOP_ for Bcc/BRA/BSR/MOVEQ; generated _QG_ functions (ea30.h ea30_do/ea30_write with a constant mode; 18 modes).
- H1-H5: OP reordered; hot/cold split (exception30, finish30, desass30); 2/4-byte memory copies in one access + bswap; targeted savedR (savedR[eas.reg & 15], savedR[ead.reg & 15], USP in savedR[16]); loop in the core with doOp30 always_inline; d.data = 0.
- Important: RTE format 11 reloads the USP (+$3E) and An (+$44/+$48) from the frame: savedR of the An and the pre-instruction USP must stay exact (frequent NetBSD page faults).
- Q1-Q6: everything fast (cpu->excPre for failed extension-word reads; _QOP_pmmu0 / _QOP_fpu0); 47 829 executable opcodes, all fast; dead code removed (bss -2.6 MB); OP reduced to 32 bytes (two entries per cache line, 2 MB table), decode descriptor OPD reduced by op_pack.
- R2-R3: fetch30op(); SR read once per instruction; fused functions _QF_ (operation inlined); R3 = 259 combinations generated from opstats (tools/gen_qf2.py -> cpu30_qf.inc), covering 99.9 % of _QG_ executions.
- Rejected: prefetch of the next __ops entry; code window cached in cpu (pc30_code entry may be rewritten by a data read of the same generation); single "slow" state byte.

## Measurements `make kern_tc.o` (warm caches, turbo)
- 48.91 s (start) -> 47.16 s (A-C) -> 41.82 s (1+2) -> 40.64 s (_QG_) -> 36.35 s (H1+H2) -> 30.31 s (H3) -> 30.2-30.6 s (Q6) -> 27.27-27.35 s (R2) -> 27.04-27.32 s (R3) -> 26.52-26.78 s (S6/S7, ~590 MHz peaks, 101 MIPS): -45 % in total.
- Normal mode, 200 MHz constant: 69 s, 33 MIPS. Turbo is therefore equivalent to ~500 MHz.
- Normal mode, 33 MHz: 468.52 s (5.3 to 6 MIPS, ~6 cycles per instruction).
- Native GENERIC kernel build: .o files identical to the cross-compiled kernel. make 11753 s -> 6772 s (first vs latest build, queue 1024).
- Idle: ~1 MHz, load ~1 % (normal or turbo); the host is released.
- powermetrics: the emulation thread runs on one P core at ~4 GHz, migrating between P0 cores (~19 % of the time on P1): fine.
- VME memory test of NetBSD with 3 GB: ~640 MHz, 130 MIPS, about ten seconds.

## Wait loop 4A28 / 6AFA (identified 2026-11-26)
- TST.B d16(A0) + BPL.S -6, ~8 % of the instructions in the kern_tc.o profile: it is the 147Bug delay routine FUN_ff81da10 (ROM), polling PCC timer 1 (preload FF60, 1 ms). Left as is; turbo is now off in the ROM anyway.

## Source layout (S1-S6, 2026-11-26; comments in English since s16, 2026-11-27)
- Flat layout with prefixes; moves without logic changes; each step checked with gcc + clang, identical __ops tables, exported symbols, user-side reference trace.
- Inlining constraints: ea30.h and mem30.h stay inline headers; _QG_/_QF_ in the same file as the _OP_; doOp30 in the same file as the loop.
- Core files:
  - cpu30.h: MC680x0, EA/EAV/OP, OPF0/OPP0, API Cpu30_* (InitOps, Reset, DoOp, RunFor, UpdateSSP, DumpRam, Disassemble).
  - cpu30_int.h: debug options, vectors V_*, stack macros, `#define cpu`, exception30/desass30/finish30 (cold).
  - cpu30_exec.c: Cpu30_Reset, doOp30 + Cpu30_RunFor, Cpu30_DoOp, PROFILE_OPS/POLL/DOOP.
  - cpu30_exc.c: exception30, frames, _OP_stop30/_OP_rte30/_OP_moves30.
  - cpu30_ops.c/.h + cpu30_qf.inc: operations, _QG_, _QF_, Cpu30_UpdateSSP, _OP_cmp2 (CMP2/CHK2, s7).
  - cpu30_decode.c: decodeOp, OPD/EAD, qg_bind, op_pack, Cpu30_InitOps.
  - cpu30_debug.c: svg, desass30, finish30, Cpu30_DumpRam; cpu30_disasm.c: Cpu30_Disassemble.
  - mem30.h/.c, ea30.h/.c; mmu30.h/.c (Mmu30_Translate, FindTranslate, Test, Load, AtcFlush, AtcFlushAll, ReadReg, WriteReg, DecodeFc); mmu30_ops.c (PMMU instructions, Mmu30_DecodeOp0, _QOP_pmmu0).
  - fpu881.c/.h: Fpu_Reset, Fpu_DecodeOp0, _QOP_fpu0, Fpu_SaveFormatWord; 68881/68882 frame sizes chosen at run time (System.is68882).
- s16 (2026-11-27): user clean-up (dead `#else` branches of NEW_LOGICAL, empty functions, unreachable lines, debug fprintf, hard-coded LoadDevice in main.c) + all comments translated to English + explicit `<string.h>` in scsi.c and `<ctype.h>` in scsi_disk.c. Code identical once comments are stripped. Remaining French text: a few fprintf messages (system.c TRACE_HASH and FPU, cpu30_decode.c InitOps, cpu30_exec.c PROFILE_POLL).

## Next leads
- H6 (on hold): single deadline counter in the loop (PCC, LANCE, serial); Io_Read/Io_Write must flush pending cycles before touching registers.
- Threaded dispatch (musttail at the end of each fast function): classic 10-30 % gain, but a loop rewrite.
- Per-instruction initialisations (s/d addr, data2, result): only after auditing each function.
- Fast-forward during STOP; 147Bug CPU frequency calibration (varies with host load).
- Debugger (see the review of 2026-11-27).
