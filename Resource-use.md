# Resource use

Measured on 2026-09-30 on the development machine (Hyprland, Ghostty, 6–9
terminals open). CPU is a share of one core. To repeat: `make bench` and
`bench/service.sh` in the repository.

| | |
|---|---|
| Memory of the process itself (PSS) | 0.46 MB |
| Memory as accounted by systemd (includes shared pages) | 1.3–2.6 MB |
| CPU, terminals quiet | ~0.006% |
| CPU, a terminal printing continuously | 0.04–0.05% |
| CPU, a password prompt pending (plain terminal or tmux pane) | ~0.1% |
| Wakeups per second: terminals quiet / printing | 0.7 / 5 |
| Delay before switching: terminals were quiet / printing | up to 50 / 200 ms |
| Binary | 100 KB |

For comparison, the first version polled every terminal every 200 ms:
0.05–0.07% of a core even while nothing happened, 5 wakeups a second. A
Python prototype before it used 9.9 MB.

## Why it is built this way

One polling pass over 7 terminals costs about 100 µs, almost all of it in the
first system calls after a sleep (listing `/dev/pts` ~47 µs, opening the
terminals ~27 µs); the same pass in a hot loop takes 9 µs. Hence: do not wake
while terminals are quiet, and check only those that printed. Reading the whole
process table takes about 1 ms, so it is read only when the focused window or
the set of pending prompts changes. tmux is asked again only when the prompts,
the focused window or a client's screen change, so a prompt in tmux costs no
more than one in a plain terminal.

## Method

- **CPU time and wakeups** — `bench/service.sh`: the change in the first field
  of `/proc/<pid>/schedstat` and in `voluntary_ctxt_switches` over 20–40 s.
- **Polling, for comparison** — `bench/loop.cpp`; **one pass broken down** —
  `bench/pass.cpp` (the ~3 µs cost of reading the clock subtracted).
- **Memory** — `MemoryCurrent` of the unit and `Pss` from
  `/proc/<pid>/smaps_rollup`.
- **Delay** — from the prompt text appearing on a real pseudo-terminal to the
  layout changing in `password-layout status` (overstates by a few ms).

The quiet-terminals figure was taken while some terminal still printed now and
then; on a fully quiet system no wakeups are expected, which has not been
measured. Wakeup costs vary with the CPU's state, so only figures measured
together compare.
