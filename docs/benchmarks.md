# samvada — Benchmarks

> Perf history for samvada's CPU bench harness
> (`tests/samvada.bcyr`). One column per release.
>
> The live-bus rows the v1.0 gate called for are in § Live-bus
> rows: handshake latency and the idle signal-pump drain cost,
> measured at 0.11.0 / 1.0.0. Still unmeasured: the `TakeDevice`
> round-trip, which needs a seated session (mabda has run one, and
> timed nothing), and signal-pump throughput under a flood (no flood
> generator exists). The HW-gated harness scaffold,
> `tests/samvada_live.bcyr` (added 0.4.0), SKIPs on any build
> without a libsystemd-backed table + a running dbus/logind.

## What's measured today

Four CPU-only paths exercised via `cyrius bench`:

| Bench | What it pins | Why it matters |
|---|---|---|
| `ffi_alloc` | `samvada_ffi_alloc` — `alloc(88)` + 11 zero-fill `store64`s | Hot at consumer init; once-per-process but on the cold path |
| `ffi_get_slot` | `samvada_ffi_get_slot(table, off)` — null-guard + `load64` | Hot path — every public API call dispatches through it before `fncallN` |
| `init_reject_null` | `samvada_init(0)` — `-EINVAL` early return | Misconfigured-FFI guard; pinned so a regression in early-exit ordering (e.g. doing alloc before validating table) shows up as an order-of-magnitude drift |
| `release_idempotent` | `samvada_release()` on uninit'd state | Cheapest public fn; consumers hit it on every clean shutdown |

These are **structural baselines**, not throughput numbers.
None of them touch a real dbus socket. The live-bus handshake and
idle pump were measured at 0.11.0 / 1.0.0 (§ Live-bus rows); the
`TakeDevice` round-trip needs a seated session and is still
unmeasured.

## Method

```sh
cyrius bench tests/samvada.bcyr
```

Each bench is `bench_run_batch(..., 1000, 1000)` — 1,000,000
total iterations with 1000 inner iterations per outer pass to
amortize `clock_gettime` overhead. Numbers are wall-clock per
iteration.

The harness is the cyrius stdlib's `bench` module
(`include "lib/bench.cyr"`), resolved from the toolchain: `bench`
is not in `[deps].stdlib`, so `cyrius deps` does not vendor it into
`lib/`; see `tests/samvada.bcyr` for the four call sites.

## Variance & reproducibility

- **Hardware-bound.** Numbers are developer-machine baseline,
  not pinned-runner numbers. CI runs `cyrius bench` as a
  smoke-of-the-harness only — it does not gate on the
  measurements.
- **Frequency scaling.** AMD Ryzen mobile parts move ~10–15%
  on these sub-nanosecond paths depending on whether the
  governor's parked the cores. Anything ±20% across runs on
  the same box is noise.
- **Append-only.** Each release adds one column. Older columns
  stay frozen — this file is the audit trail across releases
  since 0.2.1.

## Run history

| | Run 1 | Run 2 | Run 3 | Run 4 | Run 5 | Run 6 | Run 7 | Run 8 | Run 9 | Run 10 | Run 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Date (UTC)** | `2026-05-01T21:47:19Z` | `2026-05-01T21:58:21Z` | `2026-06-02T22:52:43Z` | `2026-09-09T15:42:03Z` | `2026-09-09T17:58:00Z` | `2026-09-09T19:40:00Z` | `2026-10-29T00:54:07Z` | `2026-10-29T06:02:55Z` | `2026-10-29T07:42:00Z` | `2026-10-29T17:55:14Z` | `2026-12-25T14:58:29Z` |
| **Commit** | `4c7ada9` | (`0.2.2` release commit) | (`0.3.0` release commit) | (`0.5.0` release commit) | (`0.5.1` release commit) | (`0.5.2` release commit) | (`1.0.2` release commit) | (`1.1.0` release commit) | (`1.1.1` release commit) | (`1.1.2` release commit) | (`1.1.3` release commit) |
| **samvada** | `0.2.1` | `0.2.2` | `0.3.0` | `0.5.0` | `0.5.1` | `0.5.2` | `1.0.2` | `1.1.0` | `1.1.1` | `1.1.2` | `1.1.3` |
| **Toolchain** | `cyrius 5.7.48` | `cyrius 5.7.48` | `cyrius 6.0.40` | `cyrius 6.6.1` | `cyrius 6.6.1` | `cyrius 6.6.2` | `cyrius 6.6.20` | `cyrius 6.7.18` | `cyrius 6.7.18` | `cyrius 6.7.18` | `cyrius 6.7.24` |
| **Host** | `Linux 7.0.2-arch1-1 x86_64`, AMD Ryzen 7 5800H (16T) | same | `Linux 7.0.10-arch1-1 x86_64`, same CPU | `Linux 7.2.3-arch1-3 x86_64`, same CPU | same as Run 4 | same as Run 4 | `Linux 7.2.11-arch1-1 x86_64`, same CPU | same as Run 7 | same as Run 7 | same as Run 7 | `Linux 7.3.9-arch1-1 x86_64`, same CPU, **heavily loaded** (see note) |

> **Gap, stated rather than papered over.** `0.4.0` and `0.4.1`
> shipped without appending a row, so there is no Run between
> `0.3.0` and `0.5.0`. Run 4's deltas are therefore measured
> against Run 3 and span two releases plus a `6.0.40 → 6.6.1`
> toolchain move. The missing numbers were never captured and
> are **not** backfilled — this file is an audit trail, not a
> reconstruction.
>
> **Second gap.** `0.6.0` through `1.0.1` — the whole native-dbus
> line — shipped without a column either, so Run 7 follows Run 6
> directly. Its Δ column is therefore **not** measured against
> Run 6: the 1.0.1 tree was re-built under its own pin (6.6.2) and
> re-benched on the same host minutes before Run 7, and the Δ is
> against that. Those 1.0.1 numbers are a comparator, not a
> backfilled column.

### Results

| Benchmark | `0.2.1` | `0.2.2` | `0.3.0` | `0.5.0` | `0.5.1` | `0.5.2` | `1.0.2` | `1.1.0` | `1.1.1` | `1.1.2` | `1.1.3` | Δ (0.3.0→0.5.0) | Δ (0.5.0→0.5.1) | Δ (0.5.1→0.5.2) | Δ (1.0.1→1.0.2, same day) | Δ (1.0.2→1.1.0, same day) | Δ (1.1.0→1.1.1, same day) | Δ (1.1.1→1.1.2, same day) | Δ (1.1.2→1.1.3, same hour) |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `ffi_alloc` | 56 ns | 59 ns | 63 ns | 28 ns | 32 ns | 30 ns | 31 ns | 29 ns | 31 ns | 29 ns | 51 ns (loaded) | **−55.6%** | **+14.3%** (expected — see note) | −2 ns (noise) | −1 ns (noise) | −1 ns (noise) | −1 ns (noise) | 0 ns | 66 → 51 ns, the compiler's (see note) |
| `ffi_get_slot` | 9 ns | 11 ns | 11 ns | 9 ns | 9 ns | 8 ns | 9 ns | 8 ns | 9 ns | 8 ns | 10 ns (loaded) | −18.2% | 0% | −1 ns (noise) | 0 ns | 0 ns | 0 ns | 0 ns | 15 → 10 ns, the compiler's |
| `init_reject_null` | 6 ns | 7 ns | 7 ns | 6 ns | 6 ns | 5 ns | 5 ns | 5 ns | 5 ns | 5 ns | 8 ns (loaded) | −14.3% | 0% | −1 ns (noise) | −1 ns (noise) | 0 ns | 0 ns | 0 ns | 11 → 8 ns, the compiler's |
| `release_idempotent` | 6 ns | 6 ns | 7 ns | 6 ns | 6 ns | 7 ns | 6 ns | 6 ns | 7 ns | 6 ns | 8 ns (loaded) | −14.3% | 0% | +1 ns (noise) | −1 ns (noise) | 0 ns | +1 ns (noise) | 0 ns | 13 → 8 ns, the compiler's |

Notes:

- Run 2's deltas are within the documented per-iteration
  jitter floor on this host (single-laptop, governor not
  pinned). The HIGH-1 fix added a single `_samvada_table != 0`
  comparison + branch to `samvada_init`, which on the
  `init_reject_null` path is one extra load and one extra
  conditional jump — fits the +1 ns delta.
- `ffi_get_slot` was untouched in 0.2.2; the +2 ns is governor
  noise on a hot laptop. CI smoke does not gate on absolute
  numbers; multi-host pinned baselines are the v1.0 gate.
- `release_idempotent` is unchanged (0 ns delta) because the
  fix only touches `samvada_init`; the release path is
  identical in 0.2.2.
- Run 3 (`0.3.0`) is a **toolchain-only** release — cyrius
  `5.7.48` → `6.0.40`, no source-logic change to any benched
  path. The `ffi_alloc` +6.8% and `release_idempotent` +1 ns
  are within the documented per-iteration jitter floor on this
  host; the 6.0.x codegen produces no measurable regression on
  the dispatch hot path (`ffi_get_slot` flat at 11 ns).
- Run 4 (`0.5.0`) is likewise **toolchain-only** — cyrius
  `6.0.40` → `6.6.1`, no source-logic change to any benched
  path (the only source edits in 0.5.0 are the version triple
  and `cyrfmt` continuation-indent whitespace). Three runs
  minutes apart: `ffi_get_slot`, `init_reject_null` and
  `release_idempotent` were identical to the nanosecond on all
  three; `ffi_alloc` read 28 / 28 / 29 ns, and the table records
  28.
  The three small negative rows (`ffi_get_slot` −2 ns,
  `init_reject_null` and `release_idempotent` −1 ns) sit at or
  inside this host's documented jitter floor and should be read as
  *flat*, not as wins.
  `ffi_alloc` at **−55.6% (63 → 28 ns)** is outside it by a
  wide margin and is the one real result: it is the only benched
  path that does work beyond a load-and-branch (an `alloc(72)`
  plus a 9-iteration `store64` zero-fill loop), so it is the
  only one with enough body for the 6.6.x codegen to improve.
- Run 5 (`0.5.1`) is the P(-1) audit release, and it carries the
  only **deliberate regression** in this table. `ffi_alloc` goes
  **28 → 32 ns (+14.3%)** because the FFI table grew from 72 to
  88 bytes: `samvada_ffi_alloc` zero-fills **11** slots instead of
  9, so the loop does two more `store64`s. 4 ns for 16 bytes is
  ~2 ns per 8-byte store, which is the right order for this host
  and confirms the cost is the fill loop rather than anything
  else. The table grew because `TakeControl` / `ReleaseControl`
  were appended (audit CRIT-1 — without them `TakeDevice` could
  never succeed), so this is a correctness fix bought with 4 ns on
  a once-per-process cold path. Accepted without hesitation.
  The other three benches are unchanged to the nanosecond, which
  is the useful signal: the dispatch hot path (`ffi_get_slot`) did
  **not** regress despite the table growing, confirming the cost
  is confined to allocation.
- Run 6 (`0.5.2`) is a **toolchain patch** — cyrius `6.6.1` →
  `6.6.2`, no source-logic change. Three runs minutes apart:
  `ffi_alloc` 29/31/30 ns, the other three identical across all
  three. Every delta is ±1–2 ns, i.e. **inside this host's
  documented jitter floor**, and should be read as flat, not as
  four small wins. That is the expected and desired result: 6.6.2
  changes symbol *visibility* in `object;` output, which is a
  linking property and touches no code on any benched path.
  Binary sizes are byte-identical to 0.5.1 (80,904 B default,
  15,368 B under `CYRIUS_DCE=1`), which corroborates it.
- **Binary size, first recorded here.** `CYRIUS_DCE=1` did not
  eliminate before cyrius 6.5.72 — it NOP-ed and padded. Under
  6.6.1 the standalone smoke binary goes **80,904 B → 15,368 B
  (−81.0%)** with DCE on (362 unreachable fns, 63,814 B
  removed); the default build is unchanged at 80,904 B. Not a
  per-iteration number, so it gets no column above, but it is
  the largest measured change in this release.
  **0.5.1 re-measured**: default **80,904 B** and DCE **15,368 B**
  — both byte-identical to 0.5.0 despite two new C wrappers, two
  new slots and 76 new test asserts. The C shim is not linked into
  this binary and the tests are a separate target, so neither
  moves it.
- Run 7 (`1.0.2`) is a **toolchain patch** — cyrius `6.6.2` →
  `6.6.20`, no source-logic change. Same-day comparator, three
  runs each: 1.0.1 on 6.6.2 read `ffi_alloc` 32/32/32,
  `ffi_get_slot` 8/9/9, `init_reject_null` 5/6/6,
  `release_idempotent` 7/7/8 ns; 1.0.2 on 6.6.20 read 31/31/31,
  9/8/9, 5/5/5 and 6/6/7 ns. Every delta is ≤1 ns — flat. 6.6.20's
  bench harness subtracts a measured timer floor and reports the
  mean when it cannot resolve the minimum, so its `min`/`max` are
  not comparable with earlier runs; the table uses means
  throughout.
  **Binary size grows, and it is the stdlib, not samvada.** On the
  same 1.0.1 sources, 6.6.2 builds **80,920 B** (DCE **15,384 B**)
  and 6.6.20 builds **106,904 B** (DCE **20,888 B**) — +32% and
  +36%. samvada's own source is unchanged; the re-vendored `lib/`
  grew from 626 to 917 fns, and the DCE note goes from 370
  unreachable fns (65,598 B) to 436 (87,308 B). What survives DCE
  grows by ~4.3 KB (15,322 → 19,596 B of reachable code); whether
  that is reachable stdlib or 6.6.20's codegen of the same
  source was not separated. Not chased further: no benched path
  moved, and this is a smoke binary no consumer ships.
  The live-bus rows below were **not** re-run: the handshake row
  includes `TakeControl`, which takes session control on the host
  session.
- Run 8 (`1.1.0`) is a **toolchain minor** — cyrius `6.6.20` →
  `6.7.18`. Its one source change (the aarch64 syscall spellings
  moved to the stdlib's) touches no benched path, and re-measured
  after it the smoke binary sizes below are unchanged. Same-day comparator, three
  rounds alternating the two trees: 1.0.2 on 6.6.20 read
  `ffi_alloc` 31/29/30, `ffi_get_slot` 9/8/8, `init_reject_null`
  5/5/5, `release_idempotent` 6/6/6 ns; 1.1.0 on 6.7.18 read
  29/29/30, 8/8/8, 5/5/5 and 6/6/6 ns. The column is the median of
  the three; the Δ is median against median. Flat. The Δ column
  compares against that same-day comparator, not against Run 7,
  so a host drift since Run 7 cannot read as a toolchain effect.
  **Binary size**, same-day, same source: 6.6.20 builds
  **106,904 B** (DCE **20,888 B**), 6.7.18 builds **111,032 B**
  (DCE **20,920 B**). The default build grows 4,128 B and the
  bytes DCE removes grow 4,234 B (87,308 → 91,542), so the growth
  is stdlib code the smoke binary never reaches; what survives DCE
  moves by 32 B. The live-bus rows were not re-run, for the same
  reason as Run 7.
- Run 9 (`1.1.1`) is the **A-lane close-out**: same toolchain, and
  source changes in the session layer, the framer, the socket and the
  fd receive path — none on a benched path. Same-day comparator, three
  rounds alternating: 1.1.0 read `ffi_alloc` 31/32/32,
  `ffi_get_slot` 9/9/9, `init_reject_null` 5/5/6, `release_idempotent`
  6/7/6 ns; 1.1.1 read 31/31/31, 9/9/9, 5/5/5 and 7/7/7 ns. Medians
  as in Run 8; flat. The smoke binary is byte-identical in size
  (111,032 B, DCE 20,920 B): it never reaches the session code.
  **What 1.1.1 does change is memory, not time.** Measured live, an
  init/release cycle against the system bus allocated **600 B** on
  1.1.0 and **0 B** on 1.1.1; each logind call 192–336 B before, 0 after
  (tests/dbus_session.tcyr pins it). The live-bus rows were not re-run.
- Run 10 (`1.1.2`) is the **P(-1) pass**: same toolchain. Same-day
  comparator, three rounds alternating with the 1.1.1 tree (exported
  from its commit): 1.1.1 read `ffi_alloc` 29/30/28, `ffi_get_slot`
  8/8/8, `init_reject_null` 5/5/5, `release_idempotent` 7/6/6 ns; 1.1.2
  read 29/29/29, 8/8/8, 5/5/4 and 6/5/6 ns. Medians; flat — no benched
  path changed. The smoke binary: default **115,136 B** (was 111,032),
  DCE **20,928 B** (was 20,920); the default build grows with code DCE
  removes (the smoke binary never reaches the session layer).
  **The receive path did change**, and the four CPU baselines do not
  touch it, so it was measured separately with `tools/rxbench.cyr`, a
  microbench over a socketpair (the same internal API in both trees;
  three rounds alternating, median and range):

  | | 1.1.1 | 1.1.2 |
  |---|---|---|
  | idle `pump_signals` (one `recvmsg`, `EAGAIN`) | 652 ns (649–656) | 649 ns (638–653) |
  | draining small signals, per message | 486 ns (479–501) | 2133 ns (2113–2138) |
  | a call whose reply is already waiting | 6.5 µs (6.46–6.64) | 14.2 µs (13.94–14.43) |

  Run it with `cyrius build tools/rxbench.cyr build/rxbench &&
  ./build/rxbench` from the repo root; build the same file against
  another tree's `src/` to compare.

  The cost is bounded reads: every read stops at the end of one
  message (1.1.2's H1 fix), so a message takes two `recvmsg` calls —
  the header, then the rest, as sd-bus reads — and a call adds a
  `poll` per wait for its deadline. 1.1.1 read up to 8 KiB at a time.
  The idle pump is flat only because a first cut, which cleared all
  1032 bytes of the new control buffer on every receive, cost ~150 ns
  (807 ns) and was trimmed before release. Against a logind round trip
  of well over 100 µs, and the handful of signals logind sends per VT
  switch, the trade is the point of the release. The live-bus rows
  were not re-run: the handshake row includes `TakeControl`.
- Run 11 (`1.1.3`) is a **toolchain move** (6.7.18 → 6.7.24) with
  samvada's scratch moved from the heap to static arrays. The machine
  was busy (load average about 60 on 16 threads), so these are not
  comparable with the columns before them. What holds is the Δ: each
  build under its own toolchain, run in turn for minutes, best run
  against best run. To tell the compiler's share from samvada's, the
  1.1.2 sources were also built with 6.7.24. (The first four rows are
  391 and 194 rounds, the last three 488 and 227; a round is one run of
  each build, and the two sittings are not comparable with each other.)

  | | 1.1.2 on 6.7.18 | 1.1.3 on 6.7.24 | | 1.1.2 on 6.7.24 | 1.1.3 on 6.7.24 |
  |---|---|---|---|---|---|
  | `ffi_alloc` | 65.8 ns | 50.5 ns | | 55.3 ns | 54.0 ns |
  | `ffi_get_slot` | 15.2 ns | 9.6 ns | | 10.4 ns | 9.8 ns |
  | `init_reject_null` | 10.6 ns | 7.8 ns | | 7.5 ns | 7.7 ns |
  | `release_idempotent` | 12.9 ns | 7.9 ns | | 9.0 ns | 8.0 ns |
  | idle `pump_signals` | 1230 ns | 1068 ns | | 1177 ns | 1176 ns |
  | draining small signals, per message | 3821 ns | 3200 ns | | 3579 ns | 3606 ns |
  | a call whose reply is already waiting | 11.2 µs | 10.1 µs | | 11.0 µs | 11.0 µs |

  Nothing got slower. The gain over 1.1.2 is the compiler's: with the
  same compiler the receive path is level to within 1 %, and only
  `release_idempotent` moves by more than a tenth (1 ns). The smoke
  binary: default **104,688 B** (was 115,136), DCE **12,920 B** (was
  20,928), the compiler's too — 1.1.2's sources on 6.7.24 come to
  104,696 and 12,920 B.

## Live-bus rows — the v1.0 gate, FILLED (0.11.0 / 1.0.0)

These are the rows this document was waiting for. They became
measurable at the N5/N6 cutover: a **native** backend can be driven
from samvada's own binary against any running system bus, where the
C-shim era needed a consumer build plus libsystemd.

Host `Linux 7.2.3-arch1-3 x86_64`, AMD Ryzen 7 5800H, systemd 261.2,
dbus-broker 37, seatless session, 2026-09-09.

### Handshake latency

Full connect sequence: socket + connect, SASL, `Hello`,
`GetSessionByPID`, `TakeControl`. 20 fresh connections each.

| Backend | avg | min | max |
|---|---|---|---|
| **native Cyrius** | **167 µs** | 122 µs | 509 µs |
| libsystemd (C shim) | 494 µs | 417 µs | 1125 µs |

**Read this carefully before quoting it.** The native path is ~3×
faster *on this specific sequence*, and that comparison is not as
flattering as it looks: samvada implements exactly six method calls
against one well-known service, while libsystemd is a general dbus
client doing connection caching, credential negotiation, match-rule
bookkeeping and a full type system. The honest claim is "a
purpose-built client for six calls is cheaper than a general one",
not "samvada is faster than libsystemd".

The measurement also forces a fresh connection per round, which is
the path libsystemd optimises *least* — `sd_bus_default_system`
caches, and a long-lived consumer pays the handshake once.

### Signal-pump drain cost

`samvada_pump_signals()` on an idle connection, 1000 calls:

| | ns/call |
|---|---|
| native, idle connection | **2138** |

That figure includes a non-blocking `recvmsg` syscall — the pump
reads before it drains, which is the 0.11.0 fix. It is the cost a
consumer pays per frame if it pumps every frame, so ~2.1 µs at
60 Hz is ~0.013 % of a frame budget.

### `TakeDevice` round-trip — STILL NOT MEASURED

The third row this document has always named remains empty. Off a
seat, `TakeDevice` returns `-13` (`AccessDenied`) from both backends
without ever transferring a descriptor, so there is nothing to time.
On a seat it works (roadmap § The seated run), but mabda's test does
not time the call.

## When this doc graduates

The v1.0 gate named three items. The handshake (1) and the pump's
drain-call cost are measured (§ Live-bus rows, 0.11.0 / 1.0.0); the
`TakeDevice` round-trip (2) and a true throughput figure (3) are not:

1. **Live-bus handshake latency** — first `samvada_init`
   round-trip against a real `dbus-broker` /
   `systemd-logind` (open bus + `GetSessionByPID`).
2. **`TakeDevice` round-trip** — measured against a real DRM
   card node, from a seated session. mabda's logind test takes a
   card there; nothing has timed it.
3. **Signal-pump throughput** — events drained per second
   under a synthetic `PauseDevice` / `ResumeDevice` flood.

The harness for all three is wired in `tests/samvada_live.bcyr`
(0.4.0). It is HW-gated by design: `samvada_live_bench_run`
checks the FFI table's `kind` and probes the bus, then SKIPs
(exit 0) on anything but a `kind=LIBSYSTEMD` table with a reachable
bus, native tables included — so CI runs it as a compile +
skip-path smoke. To capture real numbers, build the file's logic
with the libsystemd C shim (`deps/samvada_main.c`) and have the
shim entry call `samvada_live_bench_run(table)` with the live,
`kind=LIBSYSTEMD` table — but not from a seated session until the
file is reworked: its take-device bench takes and drops session
control on each of its 200 iterations (`TakeControl` mutes a seated
VT), and the file's own WARNING says not to. The signal-pump row
additionally needs a synthetic `PauseDevice` / `ResumeDevice` flood
generator for a true throughput figure; the scaffold measures the
drain-call cost in the meantime.

The runs that have landed are in § Live-bus rows, with their run
shape; the two still open join that section. The CPU-baseline
columns stay in their current place — they are the lower bound,
not the headline.
