# Public API surface (v1.1.3)

This page is the canonical map of samvada's public contract: what
each fn returns, what it requires, and which test pins it.

The surface is intentionally small — **eight functions**: six
consumer-facing (including the native entry point), plus two
C-shim entries a native consumer should never call.

**Since 1.0.1 this contract is enforced mechanically.**
`tools/surface_check.py` diffs `dist/samvada.cyr` against
`tools/public_surface.txt` on every CI run and fails on a new
export, a removed one, a re-signature, or a `clean` fn that gains
a fn-table parameter. Changing any of the eight requires editing
the manifest *and* this page. Before 1.0.1 both the freeze and the
no-FFI-types-in-signatures rule were enforced by review, and the
A-6 audit walked a fn-table-returning public export past every
gate that existed.

> **What the bundle actually contains, and what a consumer can
> reach.** `dist/samvada.cyr` defines 242 functions — the native dbus
> implementation (`dbus_*`) and the FFI plumbing are in there too —
> but since 1.1.1 it is **private-by-default** (`src/visibility.cyr`),
> so a consumer can name only the eight `public fn`s below; naming any
> of the other 234 is a compile error, `'…' is private to its file`.
> `tools/boundary_check.py` proves that in CI for every one of them.
> The boundary is Cyrius-level: an `object;` build still exports every
> fn as a global symbol, so C code linked against it can reach them.

## Stability contract

**Signatures** in §[Public, consumer-facing](#public-consumer-facing)
are frozen across the v0.x line and across the v1.0 pivot: the
names, the arity, and the sign convention (`>= 0` success,
negative `-errno` failure) do not change. The C shim's retirement
(ADR-0001; deferred past 1.0, now scheduled for 1.2.0 —
`roadmap.md`) does not touch them. A consumer that
branches on `rc < 0` and never on a magnitude compiles and runs
unchanged from `0.2.0` through `1.0.0`.

**Return-code semantics are not equally frozen.** Earlier
revisions of this page promised "consumer code written against
`0.2.0` continues to compile and run against `1.0.0`" and then,
two sections later, documented a 0.2.2 behaviour change that
contradicted it. The honest version is the one above: signatures
and the sign convention are frozen; specific rc *values* have
been corrected twice inside 0.x, in both cases moving the
implementation *toward* what this page already specified.

- `0.2.2` — a second `samvada_init` without an intervening
  `samvada_release` began returning `-16` (`-EBUSY`) instead of
  silently overwriting the live bus and leaking it (HIGH-1). The
  old behaviour was never documented as legal; the change made
  an undefined path defined.
- `0.5.1` — `samvada_session_release_device` began returning `0`
  on success. It had returned `1` since 0.2.0, because
  `sd_bus_call_method`'s positive success value was passed
  straight through, contradicting the `0 | -err` contract
  documented in four places across the project, this page
  included (MED-4). A
  consumer that worked around it by accepting `rc == 1` still
  works — `0` and `1` are both non-negative — and can now drop
  the workaround.

Since 1.0, two releases have moved the values under the CHANGELOG's
`### Breaking` (1.1.2's `samvada_session_take_device` codes are
under its `### Fixed`):

- `1.1.1` — the native backend maps error names as sd-bus does
  (A-4): `ServiceUnknown` is `-113`, where it was `-2`, and most other
  names are no longer `-5`. A dropped connection is `-104` from the
  call that sees it and from every pump after (the pump had returned
  `0`), and `-107` from later calls; a message declaring ≥ 128 MiB is
  `-105`.
- `1.1.2` — native `samvada_init` says why SASL failed (`-104`, the
  errno, `-110`, `-71`) where it answered `-13`, and the native pump
  returns receive errors instead of `0`. `samvada_session_take_device`
  answers `-22` for a device it already holds and `-24` when 256 are
  held, both without a round trip, and `-9` when a backend reports
  success with no descriptor.

`1.1.3` takes one away: samvada no longer allocates, so `samvada_init`
and `samvada_native_init` have no `-12` of their own.

`0.5.1`'s **breaking** change is at the C/link surface, not the
Cyrius API: `deps/samvada_main.c` no longer defines `main()`
unconditionally (see [`samvada_main`](#samvada_main)). No Cyrius
signature moved, and no Cyrius call site needs editing.

Everything in §[Internal — FFI plumbing](#internal--ffi-plumbing)
is `@internal` and may change between minor versions. Consumers
cannot name these: since 1.1.1 the bundle is private-by-default,
and naming one from Cyrius is a compile error. Their callers are
the public fns, the native backend (`samvada_native_init` /
`dbus_native_populate`), `src/main.cyr` and the tests; the C shim
mirrors the offsets in its own `#define SLOT_*` and calls none of
them.

## Threading contract

**samvada is single-threaded and has no locking whatsoever.**

Every public fn reads and writes the module-scope state in
§[Module-scope state](#module-scope-state) — `_samvada_table`,
`_samvada_bus`, `_samvada_sess`, `_samvada_outs`, `_samvada_control`,
`_samvada_held` / `_samvada_heldn` — with plain
`load64` / `store64` and no synchronisation of any kind (see
`src/samvada.cyr`; there is not a single atomic or lock in the
file). `_samvada_outs` in particular is a *shared 16-byte
scratch*: `samvada_init` transiently uses its first word as the
`bus_out` cell and `samvada_session_take_device` reuses both
words for `(fd_out, inactive_out)` on every call, so two
concurrent calls do not merely race on a flag — they hand each
other's out-parameters back as return values.

**Consumers must serialize all samvada calls onto one thread**,
or guard them with their own mutex. The underlying `sd_bus`
handle is likewise driven from a single thread; samvada owns no
event loop and does no dispatch of its own.

This contract previously existed only inside
`docs/audit/2026-05-01-hardening-review.md` §"Multi-process /
multi-thread", where no consumer would ever find it. Thread
safety is a v1.0+ design conversation, not a v0.x property.

## Public, consumer-facing

| Fn | In | Out | Error path |
|---|---|---|---|
| [`samvada_version`](#samvada_version) | (none) | packed u32 | — |
| [`samvada_init`](#samvada_init) | `table` | `0 \| -err` | -22 / -16 / -38 / -107 / sd-bus negatives |
| [`samvada_session_take_device`](#samvada_session_take_device) | `major`, `minor` | `fd \| -err` | -22 / -38 / -107 / -9 / -24 / sd-bus negatives |
| [`samvada_session_release_device`](#samvada_session_release_device) | `major`, `minor` | `0 \| -err` | -22 / -38 / -107 / sd-bus negatives |
| [`samvada_pump_signals`](#samvada_pump_signals) | (none) | `events \| -err` | -22 / -38 / -107 / sd-bus negatives |
| [`samvada_release`](#samvada_release) | (none) | `0` | (none — idempotent) |
| [`samvada_main`](#samvada_main) | `table` | `0 \| -err` | (delegates to `samvada_init`) |
| `samvada_native_init` | (none) | `0 \| -err` | -22 / (delegates to `samvada_init`) |

**`samvada_native_init()`** is the entry point for the **native
backend, which is 1.0's default** — it builds an FFI table populated
with the pure-Cyrius dbus implementation (`kind = PURE_CYRIUS`) and
hands it to `samvada_init`. It takes no arguments precisely because
CLAUDE.md forbids exposing an FFI table in a public signature, so a
native consumer never sees one. A consumer wanting zero libsystemd
calls this and **not** `samvada_init` / `samvada_main`, which are the
C-shim entry points. The table is one static block, reused across
init/release cycles.

> **The eight above are the only fns a consumer can call** (1.1.1).
> Through 1.1.0 every internal was reachable — including
> `dbus_session_set_timeout_ms`, `dbus_frame_close_fds` and the whole
> `dbus_unmarshal_*` surface — because samvada never used Cyrius's
> visibility, and this page could only say they were unstable. The
> bundle is now private-by-default and the eight are `public fn`; see
> the box at the top of this page for how it is enforced and where it
> stops.
>
> **The eight above ARE enforced.** `tools/surface_check.py` diffs
> this surface out of `dist/samvada.cyr` against
> `tools/public_surface.txt` on every CI run, and fails on a new
> export, a removed one, a re-signature, or a `clean` fn that gains a
> fn-table parameter. Changing any of them requires editing the
> manifest and this document. Before 1.0.1 both invariants were
> enforced by review, and the A-6 audit walked a fn-table-returning
> public export past every existing gate.


Seven of the eight live in `src/samvada.cyr`; `samvada_native_init`
is in `src/dbus_session.cyr`.

### `samvada_version`

```cyr
fn samvada_version() -> u32_packed
```

Returns the version triple packed `(major << 16) | (minor << 8) | patch`.
No state, no allocations, always succeeds. Bumps lock-step with
`VERSION`.

- **Pre**: none.
- **Post**: caller can branch on a numeric comparison —
  `if (samvada_version() < ((0<<16)|(5<<8)|1)) { ... }` —
  to detect feature availability. That particular gate is the
  one worth writing: below `0.5.1` samvada never issued
  `TakeControl`, so `samvada_session_take_device` could not
  succeed in any environment (see [`samvada_init`](#samvada_init)).
- **Test**: `test_samvada_version` (`tests/samvada.tcyr`) —
  pins both the packed value and each component lane. CI's
  smoke-run step additionally decodes the triple printed by
  `src/main.cyr` and fails the build unless it equals the
  `VERSION` file, so the literal in `samvada_version()` cannot
  drift from the release number (added 0.5.1).

### `samvada_init`

```cyr
fn samvada_init(table) -> 0 | -err
```

Stash the FFI fn-table, open the system bus, look up the caller's
session object path via `GetSessionByPID`, and validate that the
`take_control` slot is wired.

**It does not take session control.** 0.6.0 moved acquisition to
the first successful `samvada_session_take_device`, because
`TakeControl` runs logind's `session_prepare_vt()` — it sets
`KDSKBMODE=K_OFF` and `KDSETMODE=KD_GRAPHICS`, i.e. it blanks the
console and disables the keyboard. 0.5.1 did take it here, and so
muted the user's console before any device had been asked for. See
[ADR-0004](../adr/0004-session-control-lifecycle-and-signal-visibility.md)
and §[Session-control lifecycle](#session-control-lifecycle-060-adr-0004),
which this entry used to contradict. Calling
`samvada_init` again **without** an intervening
`samvada_release` returns `-16` (`-EBUSY`) rather than
overwriting (and leaking) the live bus + scratch — the 0.2.2
HIGH-1 fix. The legitimate re-init-after-release path reuses the
same static scratch buffers.

The `TakeControl` step landed in **0.5.1** and is not optional
window dressing. logind rejects `TakeDevice` with
`org.freedesktop.login1.NotInControl` unless the *same bus
connection* already holds session control (systemd's
`logind-session-dbus.c`, `method_take_device`). samvada
`0.2.0`–`0.5.0` never sent it, so
[`samvada_session_take_device`](#samvada_session_take_device)
could not succeed in **any** environment. Consequences for this
page: logind's control-side errors surface out of
`samvada_session_take_device`, from a take made with nothing held
(since 0.6.0, ADR-0004; in 0.5.1 they surfaced out of
`samvada_init`), and a table whose `take_control` slot is null —
i.e. a backend built against a pre-0.5.1 `samvada_ffi.cyr` — is
rejected with `-38` rather than allowed to proceed into a
guaranteed failure.

- **Pre**: `table` points at an **88-byte** fn-table — eleven
  slots, `samvada_ffi_size()`; it was 72 bytes / nine slots
  through 0.5.0 — populated by the C shim's
  `samvada_shim_init()` or, natively, by `samvada_native_init`
  (`dbus_native_populate`; since 1.1.1 a consumer cannot name
  `samvada_ffi_set_slot`). The `kind` word at `+64` must be
  `1` (`LIBSYSTEMD`) or `2` (`PURE_CYRIUS`) — since 0.5.1
  `samvada_init` **whitelists** kinds instead of accepting any
  non-zero value, so an uninitialised table whose `+64` word
  happens to be garbage is rejected rather than dispatched as
  function pointers (MED-6).
- **Pre — lifetime**: samvada **borrows** the table. It stores
  the pointer and re-reads `load64(table + off)` on *every*
  subsequent dispatch (`_samvada_slot` in `src/samvada.cyr`); it
  never copies the slots. **The table must remain valid, mapped
  and unmodified from `samvada_init` until `samvada_release`.**
  A stack-local table dangles the moment its frame pops, and
  mutating a slot mid-session changes where the next call
  dispatches. `deps/samvada_main.c` satisfies this with a
  file-scope `static int64_t samvada_fn_table[FFI_SIZE / 8]`;
  `samvada_native_init` satisfies it with one static table,
  `_dbs_table` (a block from `alloc()` until 1.1.3, which a consumer's
  allocation scope could take back). This contract was
  undocumented before 0.5.1 and is the reason the shim's table
  moved off the C stack.
- **Post on success**: `_samvada_table` / `_samvada_bus` /
  `_samvada_sess` are set and subsequent
  `samvada_session_take_device` calls can dispatch. Session control
  is **not** held: it is taken by the first successful take
  (ADR-0004, since 0.6.0).
- **Post on err**: returns negative, in one of three shapes.
  (a) *Rejected before any state was written* — `-22` on a null
  table or an unrecognised kind, `-16` on double-init: module
  state is untouched. (b) *Failed late, after the bus opened* —
  a `get_session_path` dispatch error, or a null `get_session_path`
  or `take_control` slot (init sends no `TakeControl` since 0.6.0),
  calls `samvada_release()` itself, so the bus is
  closed, the public API is disarmed, and the next
  `samvada_init` starts clean instead of returning `-16` (MED-8;
  before 0.5.1 these paths leaked the `sd_bus` *and* left the
  API armed on a half-initialised samvada). (c) *Failed after the table was
  stashed* — **every** such path calls `samvada_release()` itself
  before returning, so the bus is closed if it was opened, the
  scratch is wiped, the public API is disarmed, and the next
  `samvada_init` starts clean rather than returning `-16`. This
  covers a null `open_system_bus` / `get_session_path` /
  `take_control` slot (`-38`), an `open_system_bus` error, `-107`,
  and a `get_session_path` dispatch error — six paths in
  `src/samvada.cyr`, all self-cleaning (nine until 1.1.3, with three
  allocation failures that can no longer happen). Pinned by
  `test_failed_init_does_not_latch_ebusy`. Note that the `-38` from a null
  `get_session_path` slot is reached with the bus already open.

  **The rule a consumer should encode: always call
  `samvada_release()` after a failed `samvada_init`.** It is
  idempotent and correct in all three shapes, it is what closes
  the bus in case (c), and it is what clears the `-16` guard.

| rc | Meaning | When |
|---|---|---|
| `0` | success | bus opened, session resolved; the `take_control` slot validated, no control taken (ADR-0004) |
| `-22` (`-EINVAL`) | bad table | `table == 0`, OR the kind word at `+64` is not `1` / `2` (includes `0`, the NULL backend, and any unknown value) |
| `-16` (`-EBUSY`) | already initialized | called again without an intervening `samvada_release` (`_samvada_table != 0`); guards the double-init bus+scratch leak fixed in 0.2.2 (HIGH-1) |
| `-38` (`-ENOSYS`) | slot unwired | the `open_system_bus`, `get_session_path` **or `take_control`** slot is null. The `take_control` case (new in 0.5.1) means the backend table predates 0.5.1 — rebuild the shim against the current `deps/samvada_main.c` |
| `-107` (`-ENOTCONN`) | bus open returned NULL | C wrapper succeeded but didn't write a bus handle |
| any other `< 0` | sd-bus errno pass-through | from `GetSessionByPID`: `-113` (`ServiceUnknown` — logind is not on the bus), `-6` (`NoSessionForPID` — this process is in no session), `-13` (perm denied); from connecting, `-2` (no system-bus socket). **Both backends agree on every named error** since 1.1.1: the native mapper is sd-bus's own table (`tests/fixtures/sdbus_errno_map.tsv`, from libsystemd), including `System.Error.<ERRNO>`; before 1.1.1 it returned `-2` for `ServiceUnknown` and `-5` for most other names. The native transport can add `-110` (`-ETIMEDOUT`, the 25 s deadline or an expired receive timeout), `-104` (`-ECONNRESET`, the connection dropped during the call), `-107` (`-ENOTCONN`, a call after it dropped), `-71` (`-EPROTO`, a malformed reply or corrupt stream) and `-105` (`-ENOBUFS`, a message declaring ≥ 128 MiB). From the handshake (native, 1.1.2): `-13` only when the bus refuses authentication, `-110` / `-104` / `-71` / the errno otherwise — see the error catalog. (`TakeControl`'s `-13` comes from `samvada_session_take_device`, which takes control, not from init.) |

**`-16` has two sources, from two calls.** `samvada_init` returns it
for its own double-init guard. Since 0.6.0 (ADR-0004) the
`TakeControl(false)` that `samvada_session_take_device` sends is
what can meet a session another controller already holds, and
logind answers it with `System.Error.EBUSY`, which sd-bus maps to
the same `-16`. samvada passes `force = 0` and does not steal
(`force = true` is root-only and deliberately not exposed —
adding the parameter would be an ABI change). Which call returned
it tells "I called init twice" from "another compositor owns this
session". See `dbus-marshalling.md` §Session control for the
live verification.

- **Test**: `test_init_rejects_null_table`,
  `test_init_rejects_null_kind`,
  `test_init_rejects_unknown_kind` — the `-22` rejects;
  `test_init_rejects_double_init` — the `-16` guard and its
  release-clears-it half; `test_init_does_not_take_control` —
  the ADR-0004 pin, asserting `TakeControl` is **not** dispatched
  at init, and that a release which never took a device does not
  dispatch `ReleaseControl` either;
  `test_init_rejects_table_without_take_control` — the new
  `-38`; `test_init_self_cleans_on_late_failure` — shape (b),
  including that a re-init after a self-clean is not `-16`. All
  run against the pure-Cyrius mock backend, no bus required.

### Session-control lifecycle (0.6.0, ADR-0004)

samvada holds logind *session control* only while it holds a
device. This is not an implementation detail — logind's
`TakeControl` runs `session_prepare_vt()`, which on any session
with `vtnr >= 1` sets `KDSKBMODE=K_OFF` and `KDSETMODE=KD_GRAPHICS`:
**the keyboard goes dead and the console blanks.**

| Call | Effect on control |
|---|---|
| `samvada_init` | **none** — validates the slot is wired, takes nothing |
| `samvada_session_take_device` (first, succeeds) | acquires control |
| `samvada_session_take_device` (fails, nothing else held) | acquires, then hands it straight back — logind releases anything it granted with it |
| `samvada_session_take_device` (fails, other devices held) | control kept; that one device is released at logind, best effort, unless the bus itself failed (1.1.2) |
| `samvada_session_take_device` (times out, `-110`) | the **first** take hands control straight back, as any failed first take does — the console must not stay muted (1.1.2); with other devices held, nothing more is sent to a logind that is not answering, and control is recorded as *may be held* |
| `samvada_session_take_device` (its `TakeControl` times out, `-110`) | no `TakeDevice`, and nothing handed back; control is recorded as *may be held*, so a `ReleaseControl` is owed — sent by a `samvada_session_release_device` that leaves nothing held, while `samvada_release` leaves it to the connection's close (1.1.2) |
| `samvada_session_take_device` (subsequent) | no-op — held once, not per device |
| `samvada_session_take_device` (a device already held) | `-22` with no round trip (logind's `DeviceIsTaken`); nothing changes (1.1.2) |
| `samvada_session_take_device` (bad `major`/`minor`) | `-22` **before** control is taken (1.1.2) |
| `samvada_session_release_device` (last device) | drops control; logind restores the VT. The device leaves samvada's table **whatever logind answers** (1.1.2) |
| `samvada_release` | drops control if held; if logind did not answer the last control call, leaves it to the connection's close (1.1.2) |

So a consumer that initializes samvada and never takes a device
never touches the user's VT. 0.5.1 took control at init and did.

**Devices are held by number (1.1.2).** samvada keeps the
`(major, minor)` of every device it handed out, and "the last device"
means its table is empty — not that a counter reached zero. Through
1.1.1 it was a count, and a release of a device it never handed out
(say, one a failed take left granted at logind) could bring the count
to zero and drop control, which revokes every device — the live one
included. A `ReleaseControl` that fails is retried at the next
last-device release or at `samvada_release` (one answered
`NotInControl` is not: control is not ours), and `TakeControl` is
re-sent whenever nothing is held: logind answers it as success for
the connection that already holds control.

**What this table cannot see.** It is samvada's copy of logind's
state, and nothing re-syncs it: `PauseDevice` / `ResumeDevice` are not
delivered (ADR-0004), and logind drops devices on its own — on
hot-unplug, or when another controller forces a takeover. So a release
forgets the device whatever logind answers (a device logind already
dropped answers `DeviceNotTaken`, `-22`, and through the 1.1.2 repairs
it stayed in the table for ever, pinning control); and a take of a
device logind still holds after a take that timed out gets
`DeviceIsTaken` once, which the failure path then releases, so the
next take succeeds. Worst-case latency, with logind not answering
(one budget is 25 s): `take_device` two when it is the first take
(`TakeDevice`, then the `ReleaseControl` that un-mutes the console),
one otherwise; `release_device` two (the release, then
`ReleaseControl`); `samvada_release` one (`ReleaseControl`), or none
if the last control call already went unanswered.

### `samvada_session_take_device`

```cyr
fn samvada_session_take_device(major, minor) -> fd | -err
```

Ask logind for DRM-master delegation on a device node. Returns
a unix_fd the consumer owns (close it on teardown): the C shim's
duplicate, or, natively, the descriptor the reply carried (moved
above stdio if it arrived on 0..2). The fd's lifetime is
independent of the dbus message that delivered it (see
`dbus-marshalling.md` §SCM_RIGHTS).

- **Pre**: `samvada_init` returned `0`. Session control is taken
  here, on the first take (ADR-0004) — logind answers
  `NotInControl` without it.
  `major` / `minor` are the caller's intended device node —
  typically `(226, N)` for `/dev/dri/cardN`. Both are
  range-checked first in the public layer (`_samvada_devnum_ok` in
  `src/samvada.cyr`, 1.1.2 — before control is taken or anything is
  sent), then **in whichever backend is active**, all against
  the same bound. Native: `dbus_session_devnum_ok` in
  `src/dbus_session.cyr` (added 1.0.1 — the native backend lost
  this check at the N6 cutover, so a value above `UINT32_MAX` was
  silently truncated to its low 32 bits and a request for a
  *different, valid device* went on the wire). C shim: `devnum_ok`
  in `deps/samvada_main.c` rejects anything outside
  `[0, UINT32_MAX]` with `-EINVAL` (MED-2, 0.5.1). Before that
  they were cast `int64 -> uint32` with no check anywhere, so a
  negative or oversized value was silently truncated into a
  different device.
- **Post**: caller owns the *descriptor*. To return the device
  to logind, call `samvada_session_release_device(major, minor)`.
  To drop it unilaterally, `sys_close(fd)`. (Mabda's
  `gpu_surface_configure_native_logind` does both — release +
  close — on every error path.)
- **Post — the delegation dies with `samvada_release`.** Earlier
  revisions of this page said flatly that "the fd's lifetime is
  the caller's". That is true of the *descriptor* and misleading
  about the *rights*. `samvada_release()` issues `ReleaseControl`,
  and per `org.freedesktop.login1(5)` that "also releases all
  devices for which the controller requested ownership via
  `TakeDevice()`" — so every fd taken through this session is
  revoked server-side the moment samvada releases, and closing
  the bus does the same implicitly. The descriptor stays open and
  still needs `sys_close`, but it is no longer a DRM-master fd.
  Consumers must therefore order teardown as *stop drawing →
  `samvada_release()` → `sys_close(fd)`*, never the reverse, and
  must not treat a surviving fd as a surviving capability.
- **Post — the fd is close-on-exec, and never on 0..2.** The
  **native** backend receives the descriptor with
  `MSG_CMSG_CLOEXEC` on the `recvmsg` itself, so it is never
  briefly cloexec-less, and moves one that lands on 0..2 above stdio
  with `F_DUPFD_CLOEXEC` (1.1.2). The **C shim** re-opens it with
  `fcntl(fd, F_DUPFD_CLOEXEC, 3)` (never onto 0..2, since 1.1.2), not `dup()`. `dup()` clears
  `FD_CLOEXEC` on the new descriptor, so before 0.5.1 the
  DRM-master fd survived any `execve` the consumer performed and
  leaked master rights into an unrelated child (MED-3). A
  consumer that *intends* to hand the fd to a child must now
  clear `FD_CLOEXEC` itself.

| rc | Meaning | When |
|---|---|---|
| `>= 0` | fd | `TakeDevice` succeeded and the descriptor arrived — natively via `SCM_RIGHTS` with `MSG_CMSG_CLOEXEC`, or via the shim's `F_DUPFD_CLOEXEC` |
| `-22` (`-EINVAL`) | not initialized, **or** bad devnum, **or** `NotInControl`, **or** a device already held | five unrelated causes squash to this one value — see the [error catalog](#error-code-catalog) |
| `-38` (`-ENOSYS`) | slot unwired | `take_device` slot is null |
| `-107` (`-ENOTCONN`) | the connection has dropped | native (1.1.1): a call after the connection dropped. The public layer's own `_samvada_bus == 0` guard is defensive only: since 0.5.1 a failed `samvada_init` self-cleans, so the API answers `-22` instead |
| `-9` (`-EBADF`) | the reply carried no usable descriptor | a peer-bus contract violation: the `TakeDevice` reply read back `fd < 0` (shim), or (native, 1.1.2) it was not `(hb)`, its `UNIX_FDS` disagreed with the descriptors that arrived, its `h` index pointed past them (or past the first 8, which are all samvada keeps), the set was truncated, `inactive` was not 0 or 1, or **the descriptor is not the device asked for** — not a character device whose rdev is `(major, minor)`, by `statx`. Nothing is handed out. **Not**, in practice, a duplication failure: a failed shim dup returns its own errno (`-23` / `-24`), and only one failing with `EBADF` itself or with no errno reads back as `-9`, which a descriptor sd-bus has just handed over cannot produce. See the parity note below |
| `-24` (`-EMFILE`) | 256 devices already held | samvada's held table is full (1.1.2); refused before any call. Also the shim's `F_DUPFD_CLOEXEC` failing on `RLIMIT_NOFILE` |
| any other `< 0` | sd-bus errno pass-through, or a failed duplication | typically `-13` (no DRM master / access denied), `-19` / `-2` (device not found — logind's `System.Error.ENODEV` / `ENOENT`), `-22` (`DeviceIsTaken`, or a device samvada already holds — answered without a round trip since 1.1.2); `-104` / `-107` once the connection has dropped (native, 1.1.1); or `-errno` from `fcntl(F_DUPFD_CLOEXEC)`, which is `-23` (`-ENFILE`, system-wide file-table exhaustion) |

**Parity with libsystemd on a malformed `TakeDevice` reply** — measured
against libsystemd 262 by the 1.1.2 re-verification, where the native
backend answers `-9` for all of these:

| Malformed reply | libsystemd (`sd_bus_message_read("hb")`) |
|---|---|
| signature `ub` | `-6` (`-ENXIO`) |
| `h` index past the descriptors | `-74` (`-EBADMSG`) |
| `UNIX_FDS` disagreeing with what arrived | the message is dropped as invalid; the call times out, `-110` |
| `inactive` = 2 | success, `inactive` read as 1 |
| signature `hbu` (trailing values) | success |

The native backend is stricter, deliberately: a `TakeDevice` reply that
breaks its contract hands out nothing. All of these come only from
logind itself (the broker routes a `METHOD_RETURN` only from the callee).

logind's reply is `(h fd, b inactive)` — the boolean is
**inactive**, not active. It is written to `_samvada_outs + 8`
and, as of 0.5.1, still not exposed to the caller: there is no
public fn that returns it. Pause/resume tracking therefore
remains entirely the consumer's problem, and *not* via
`samvada_pump_signals` — see that fn's entry for why signal
delivery is not wired in v0.x — and as of
[ADR-0004](../adr/0004-session-control-lifecycle-and-signal-visibility.md)
that is a **supported property of the 0.x line**, not a gap
awaiting a fix. Two consequences a consumer must plan around:

- **VT switching is not supported while a device is held.** You
  are not told the device was paused, and will draw to a revoked
  fd until you stop.
- **`ResumeDevice`'s replacement fd is dropped.** logind hands
  back a *new* descriptor on resume and the old one is not
  guaranteed to still refer to the same kernel file; samvada has
  no path to give you the new one. After a pause/resume cycle
  your fd is stale.

Supported usage is take-hold-release within one session
activation. The slots at +48 / +56 stay reserved and unwired.

- **Test**: `test_take_device_behaviour` — dispatch, argument
  forwarding, out-parameter read-back, and negative-rc
  pass-through, against the pure-Cyrius mock backend;
  `test_fd_sign_extension` — the `int32 -> int64` sign-extension
  of the fd word across `0`, `INT32_MAX`, `INT32_MIN`,
  `0xFFFFFFFF` and `0xFFFFFFF7`; `test_dispatch_wiring` — that
  it dispatches through slot 16 and nothing else; slot offset 16
  itself pinned by `test_ffi_slot_offsets`. The C wrapper's own
  body (`sb_take_device`) is executed in CI since 1.1.2 by
  `tools/shim_slot_check.c`, against a fake libsystemd: the
  success path (a close-on-exec duplicate, never onto 0..2), the
  `F_DUPFD_CLOEXEC` failure, the arguments it sends and its errno
  pass-through, plus `devnum_ok` (a device number outside uint32 is
  `-EINVAL`, with nothing sent) and the read-back `fd < 0` branch
  (`-EBADF`, `fd_out` -1). On a live bus the native backend's take is
  exercised by mabda's seated run (`roadmap.md` § The seated run), not
  by CI.

### `samvada_session_release_device`

```cyr
fn samvada_session_release_device(major, minor) -> 0 | -err
```

Tell logind the consumer is done with `(major, minor)`. Pairs
with `samvada_session_take_device` at teardown. It would also be
the fn to call on a `PauseDevice`, for a consumer that chooses to
drop master rather than ride out the pause — but no consumer can
reach that path in v0.x, because
[`samvada_pump_signals`](#samvada_pump_signals) does not deliver
the signal.

At full teardown it is a courtesy rather than an obligation:
[`samvada_release`](#samvada_release) issues `ReleaseControl`,
which releases every device taken through this session anyway.
Where it genuinely earns its place is releasing *one* device
while keeping the session and its other devices alive.

- **Pre**: `samvada_init` returned `0` and a previous
  `take_device` for `(major, minor)` succeeded. For a device this
  session does not hold, logind answers `DeviceNotTaken`, which is
  `-22` (`method_release_device`, logind-session-dbus.c). Earlier
  revisions of this page said logind returned success there; it
  never did. samvada still sends the call rather than pre-checking
  its own table: a device a failed take left granted at logind is not
  in that table, and releasing it is what puts logind's view back.
  Releasing a device samvada does not hold never drops control
  while it holds others (1.1.2).
  `major` / `minor` are range-checked in `src/samvada.cyr` before
  any call (1.1.2), and again in whichever backend is active, exactly
  as in `take_device`.
- **Post**: master delegation is gone. The fd from
  `take_device` is *not* closed by this call — caller is still
  responsible for `sys_close(fd)`.

| rc | Meaning |
|---|---|
| `0` | success |
| `-22` / `-38` / `-107` / sd-bus negatives | as above (`-22` additionally covers an out-of-range `major`/`minor`) |

**`0` on success is true only from 0.5.1 onward.** From 0.2.0
through 0.5.0 this fn returned **`1`**, not `0`: `sd_bus_call_method`
returns a *positive* value on success and the C wrapper passed
it straight through, so the `0 | -err` contract this page has
asserted since 0.2.0 was simply false. 0.5.1 normalises in both
places — `sb_release_device` in `deps/samvada_main.c` returns
`(r < 0) ? r : 0`, and `samvada_session_release_device` in
`src/samvada.cyr` independently collapses any non-negative rc to
`0` so a `PURE_CYRIUS` backend is covered too (MED-4). A
consumer that worked around the old behaviour with
`rc == 0 || rc == 1` can drop the second clause; a consumer that
checked `rc != 0` and treated success as failure now works.

- **Test**: `test_release_device_normalises_success` — the mock
  backend deliberately returns `1`, mimicking
  `sd_bus_call_method`, and the pin asserts samvada hands back
  `0`; `test_dispatch_wiring` — that it dispatches through slot
  24 and nothing else. Live exercise HW-gated.

### `samvada_pump_signals`

```cyr
fn samvada_pump_signals() -> events_drained | -err
```

Drain pending bus messages. Calls `sd_bus_process` in a loop
until it returns `0` (queue empty), returns `< 0` (error), or
**256 messages have been processed**. Returns the count of
messages processed. Consumers typically call this once per frame
/ event-loop tick.

The cap (`SAMVADA_PUMP_MAX_EVENTS` in `deps/samvada_main.c`) is
new in 0.5.1. The pre-0.5.1 loop ran until the queue emptied, so
any peer able to emit signals on this connection could hold a
single call captive — measured at 0.77 s under an unprivileged
local flood (MED-5). The public Cyrius signature takes no
arguments and is frozen, so the cap lives in the C wrapper
rather than becoming a parameter. A residual queue is simply
drained on the next tick; a consumer that sees `256` returned
should expect more work pending and may pump again immediately.

The native backend drains the same way (1.1.2): one receive at a
time, each bounded to one message, until the socket is empty — at
most 256 messages and 1024 receives per call, so an over-cap message
being drained can return `0` with work still pending. A receive
error other than "nothing to read" (`EAGAIN`) or an interrupted
receive (`EINTR`, which ends that pump) is returned rather than
reported as a quiet bus (1.1.2; it was swallowed).

- **Pre**: `samvada_init` returned `0`.
- **Post**: up to 256 pending messages have been dispatched by
  `sd_bus_process`. A return of `256` means the queue may not be
  empty; with the C shim anything less means it was. Natively, a
  drain the 1024-receive cap cut off can return less — even `0` —
  with work pending; the next pump continues it.
- **Post — what does NOT happen.** No `PauseDevice` /
  `ResumeDevice` callback runs, because **signal delivery is not
  wired in v0.x.** Earlier revisions of this page claimed
  "any installed match callbacks (e.g. `PauseDevice` /
  `ResumeDevice` from `subscribe_pause_resume`) have run". That
  post-condition was unreachable on the day it was written, and
  is corrected here.

  The mechanics: the C shim populates slot 48
  (`sb_subscribe_pause_resume`) and slot 56 (`sb_unsubscribe`),
  but **no Cyrius code anywhere dispatches either one** —
  `grep samvada_slot_subscribe_pause_resume src/` finds only the
  offset constant's own definition in `src/samvada_ffi.cyr`,
  never a call — and there is no public fn through which a
  consumer could install a match rule. With no match registered,
  `sd_bus_process` drains and discards. `PauseDeviceComplete` is
  unwired on both sides of the FFI boundary, so a consumer
  cannot acknowledge a pause either.

  **And there is no consumer-side workaround in v0.x.** logind
  delivers `PauseDevice` / `ResumeDevice` *exclusively* to the
  active session controller, and the controller is the bus
  connection that called `TakeControl` — which is samvada's,
  established by the first successful `samvada_session_take_device`. A consumer that opens its
  own `sd_bus` and installs its own match is not the controller
  and receives nothing. samvada exposes neither the bus handle
  nor a registration API, so those signals are currently
  unreachable, full stop. What a consumer *can* still do is
  notice that its DRM operations start failing on a revoked fd —
  which is the degraded behaviour ADR-0004 §Decision 3 accepts in
  place of delivery (the consumer "will draw to a revoked fd until
  it stops").

  How a consumer observes a pause was settled by **roadmap N0**
  and ratified as [ADR-0004](../adr/0004-session-control-lifecycle-and-signal-visibility.md)
  (0.6.0): it does not, and N0 exited with no new FFI slot.
  Wire-level detail — the `pause` / `force` / `gone` `type`
  values, the acknowledgement deadline, and why an unacknowledging
  client makes VT switching feel broken — is in `dbus-marshalling.md`
  §PauseDevice / ResumeDevice.

| rc | Meaning |
|---|---|
| `0` | queue was empty |
| `1`..`256` | messages dispatched; `256` means the cap was hit, not that the queue drained |
| `-104` (`-ECONNRESET`) | **the connection is gone** — what sd-bus's `sd_bus_process` answers once a bus has closed, and what the native backend answers since 1.1.1 (until then it returned `0` forever). Release and re-init |
| `-71` / `-105` | native only: a corrupt stream, or a message declaring ≥ 128 MiB — the stream is lost; release and re-init |
| `-22` / `-38` / `-107` / sd-bus negatives | as above; a negative from `sd_bus_process` is passed through unchanged |

- **Test**: `test_pump_signals_behaviour` — dispatch, count
  pass-through, and negative-rc pass-through against the mock
  backend; `test_dispatch_wiring` — that it dispatches through
  slot 32 and nothing else. The 256-event cap lives in the C
  wrapper and is executed by `tools/shim_slot_check.c` in CI
  (1.1.2). Live exercise HW-gated.

### `samvada_release`

```cyr
fn samvada_release() -> 0
```

Drop session control, close the bus, clear module state.
**Idempotent** — safe to call any number of times, including on
a samvada that never initialized (or had `samvada_init` return
an error mid-flight). The scratch buffers are static and stay,
but their **contents are zeroed** — see below.

`ReleaseControl` is dispatched before `close_bus`, and only when
`_samvada_bus != 0` and control is held — not when no device was
ever taken (0.6.0, ADR-0004), nor when it is only recorded as
*may be held* because a control call or a take timed out (1.1.2).
Its return value is ignored on purpose: logind drops session
control implicitly when the connection goes away, so a failure
here cannot leave the session wedged. If the `release_control`
slot is null (a pre-0.5.1 table), the call is skipped and the bus
is closed anyway.

**This revokes every device.** `ReleaseControl` "also releases
all devices for which the controller requested ownership via
`TakeDevice()`" (`org.freedesktop.login1(5)`), and the
subsequent bus close would do it implicitly regardless. Any fd
handed out by `samvada_session_take_device` loses its master
rights here — it remains an open descriptor the consumer must
still `sys_close`, but it is no longer a capability. Stop
drawing before you call this.

- **Pre**: none.
- **Post**: `_samvada_bus == 0`, `_samvada_table == 0`. Calling
  any other public fn afterwards returns `-22` until the
  consumer re-runs `samvada_init`.
- **Post — scratch is wiped.** Both scratch buffers are zeroed
  (LOW-5, 0.5.1). This matters for `_samvada_outs`, whose first
  word held a raw `sd_bus *` that is **dangling** the instant
  `close_bus` runs; `_samvada_sess` held the session object
  path. Neither should survive a release, and before 0.5.1 both
  did. The buffers themselves are static, and a later `samvada_init`
  uses the same ones.

- **Test**: `test_release_idempotent` — calls `samvada_release`
  twice on a never-init'd samvada and asserts both return `0`;
  `test_release_drops_control_and_closes` — that `ReleaseControl`
  and `close_bus` are each dispatched exactly once against a
  live mock, that the API is disarmed afterwards, and that a
  second release does **not** re-dispatch `close_bus`.

### `samvada_main`

```cyr
fn samvada_main(table) -> 0 | -err
```

C-shim entry point. Identical semantics to `samvada_init(table)`
— it calls it and returns the rc unchanged — kept as a
separately-named fn so the shim's expected entry point is
grep-able and so a future shim variant (e.g. a polkit-only
build) can replace it without touching `samvada_init`.

**It returns.** The pre-0.5.1 comment in `deps/samvada_main.c`
claimed `samvada_main()` "never returns until the process
exits"; that was false, and harmless only because the shim's
`main()` exited immediately after. Control reaches the line
after the call, and the rc must be checked.

#### The C-side entry changed in 0.5.1 (breaking, link surface)

`deps/samvada_main.c` no longer defines `main()` unconditionally.
The library entry point is now

```c
long samvada_shim_init(void);   /* 0 | -err */
```

which zeroes a **file-scope `static int64_t
samvada_fn_table[FFI_SIZE / 8]`**, fills its ten `sb_*` wrappers
in, sets `kind = 1` (`LIBSYSTEMD`) at `+64`, and calls
`samvada_main(table)`. Consumers call it once from their own
`main()`, after `_cyrius_init()` and `alloc_init()`.

Two things forced this:

- **`main()` collided.** Every real consumer already defines
  `main()` — mabda's `deps/wgpu_main.c` does — so linking the
  shim in produced `multiple definition of 'main'`. The
  two-stage build this page and `consumer-link.md` have
  documented since 0.2.0 could therefore never have worked
  (CRIT-2). A standalone probe binary can still get a `main()`
  by compiling with `-DSAMVADA_STANDALONE_MAIN`.
- **The table had to outlive the call.** It used to be a local
  in `main()`. Per the lifetime contract in
  [`samvada_init`](#samvada_init), samvada borrows the pointer
  and re-reads it on every dispatch, so a stack table is only
  accidentally safe while its frame happens to still be live —
  which the old `main()`-never-returns story papered over. At
  file scope with `static` storage duration it is correct by
  construction.

CI gates the new shape directly: one step of the `c-shim` job
compiles the shim both with and without `-DSAMVADA_STANDALONE_MAIN`
under `-Wall -Wextra -Werror`, and a second step links
`shim_lib.o` against a **consumer-owned `main()`** that calls
`samvada_shim_init()` — reproducing mabda's shape, which the
pre-0.5.1 link test (it stubbed `main()` out entirely) never did.

Consumers writing their own shim (vs. linking `samvada_main.c`)
are free to call `samvada_init` directly and skip
`samvada_main`. The smoke build (`src/main.cyr`, no shim) calls
neither: it prints `samvada_version()` and the FFI table size, and
exits.

- **Test**: `test_samvada_main_entry` — that it returns at all,
  that it returns `0` on a good table and surfaces `-22` on a
  null one. Before 0.5.1 it had no test whatsoever, despite its
  return value becoming the standalone binary's exit code. The
  compiler still reports it `dead` in the standalone smoke build
  (`CYRIUS_DCE_VERBOSE=1 cyrius build src/main.cyr …`) — expected;
  the C shim is the live caller.

## Internal — FFI plumbing

These 19 fns (all in `src/samvada_ffi.cyr`) are private in the
bundle since 1.1.1 (a consumer naming one gets a compile error);
the tests reach them by compiling `src/` directly, and the C shim
reaches none of them (it mirrors the offsets as `#define SLOT_*`).
They are `@internal`, and not part of the stability contract.
Listed here for completeness; consumer code must not reference
them directly.

| Fn | Purpose |
|---|---|
| `samvada_slot_open_system_bus` … `samvada_slot_unsubscribe` | The eight original slot-offset constants (0, 8, …, 56) — frozen by the append-after-kind invariant; see ADR-0002 |
| `samvada_slot_kind` | Returns `64` — the kind word offset, frozen forever |
| `samvada_slot_take_control` | **New in 0.5.1.** Returns `72` — `sb_take_control(bus, sess_cstr) -> 0 \| -err`. Appended *after* `kind`, per ADR-0002 |
| `samvada_slot_release_control` | **New in 0.5.1.** Returns `80` — `sb_release_control(bus, sess_cstr) -> 0 \| -err`. Also appended after `kind` |
| `samvada_ffi_size` | Returns `88` — total table size in bytes (11 slots). Was `72` (9 slots) through 0.5.0 |
| `samvada_backend_kind_null` / `samvada_backend_kind_libsystemd` / `samvada_backend_kind_pure_cyrius` | Kind-word values: `0` / `1` / `2`. Since 0.5.1 only `1` and `2` are accepted by `samvada_init` |
| `samvada_ffi_alloc` | Bump-allocate a zero-filled 88-byte table, for the tests and benches (a consumer cannot name it since 1.1.1; `samvada_native_init`, since 1.1.3, and the C shim each use a static table of their own) |
| `samvada_ffi_get_slot(t, off)` | Null-safe `load64(t + off)`. Returns `0` if `t == 0` |
| `samvada_ffi_set_slot(t, off, fp)` | Null-safe `store64`. Returns `0` if `t == 0` — the null guard matters more here than on the read path, since an unguarded store to a null table writes to address `off` |
| `samvada_ffi_kind(t)` | Convenience for `get_slot(t, samvada_slot_kind())` |

Slots 72 and 80 exist because logind will not honour
`TakeDevice` from a connection that has not called
`TakeControl`. They were **appended after `kind`** rather than
inserted at the tail of the fnptr run, which is exactly what
ADR-0002 requires: `kind` stays at `+64` forever, so a v0 caller
scanning a v(N+1) table never misreads a fnptr as the kind word,
and a pre-0.5.1 shim handed a v(N+1) table still finds its own
eight slots and the kind word where it expects them.

The slot offsets and kind values are pinned by
`test_ffi_slot_offsets` (12 asserts, now including 72 / 80 / 88)
and `test_ffi_backend_kinds`. `test_ffi_layout_invariants`
(0.5.1) pins the *relationship* rather than the literals: every
slot 8-aligned, distinct, strictly inside `ffi_size`, every
appended slot strictly greater than `samvada_slot_kind()`, and
`kind` still `64`.

Two gaps in that armour closed in 0.5.1, both worth knowing
about because this page and ADR-0002 previously **claimed** they
were already closed:

- **The C side was never compared to the Cyrius side.** The test
  pin only ever checked `src/samvada_ffi.cyr`; nothing read
  `deps/samvada_main.c`'s `#define SLOT_*` / `FFI_SIZE`, so the
  two could drift silently and misroute every dispatch. CI now
  extracts both sets, cross-checks them, fails on any mismatch
  or on an empty parse (a rotted regex), and separately asserts
  `kind == 64`.
- **`samvada_ffi_alloc`'s zero-fill assert was vacuous.** The
  bump allocator hands out untouched pages, so deleting the
  zero-fill loop left the test green. `test_ffi_alloc_and_set_get`
  now dirties a table with `0xDEADBEEF` before re-allocating, so
  the assert can actually fail.

## Module-scope state

Set by `samvada_init`, read by the rest of the API, cleared by
`samvada_release`. Documented here so a consumer reviewing the
implementation knows what each holds (they are reachable only
through the public fns above).

| Var | Set by | Cleared by | Notes |
|---|---|---|---|
| `_samvada_table` | `samvada_init` | `samvada_release` | The **borrowed** fn-table pointer; reset to `0` on release. Never a copy of the table — see the lifetime contract under [`samvada_init`](#samvada_init) |
| `_samvada_bus` | `samvada_init` | `samvada_release` | sd_bus handle; unref'd via `close_bus` slot, after `release_control` |
| `_samvada_sess` | `samvada_init` | contents zeroed by `samvada_release` | Static 512-byte buffer holding the NUL-terminated session object path |
| `_samvada_outs` | `samvada_init` | contents zeroed by `samvada_release` | Static 16-byte scratch. `samvada_init` transiently uses `+0` as the `bus_out` cell; `samvada_session_take_device` then reuses `+0` / `+8` for `(fd_out, inactive_out)` |
| `_samvada_control` | the `TakeControl` a `samvada_session_take_device` sends with nothing held (ADR-0004) | `samvada_release`; a `ReleaseControl` that succeeds, or answers `NotInControl` or a bus failure | Session-control state: `0` not held, `1` held, `2` *may be held* — a `TakeControl` / `ReleaseControl`, or a take made with other devices held, timed out (1.1.2). `ReleaseControl` is owed in 1 and 2 |
| `_samvada_held` | `samvada_session_take_device` | the count is reset | Static table of 256 words, one `(major << 32) \| minor` per device handed out (1.1.2) |
| `_samvada_heldn` | `samvada_session_take_device` (+1 per fd handed out) | `0` at `samvada_init` and `samvada_release`; `samvada_session_release_device` removes one | Count of entries in `_samvada_held`; "the last device" means it reached 0 (1.1.2) |

**samvada allocates nothing (1.1.3).** The three buffers above are
static arrays, and so are the native backend's: the receive and send
buffers, the kernel structures and the fn table. Until 1.1.3 they were
blocks from `alloc()`, made on first use and kept — but the heap is the
consumer's. A consumer that called samvada inside an allocation scope
(`alloc_push`, cyrius 6.7.19) and then took the scope's memory back, or
that used `alloc_reset`, left samvada writing into, and calling through,
memory in use for something else. `samvada_init`
re-zeroes the first two on every entry, and since 0.5.1 `samvada_release`
zeroes them on the way out too (LOW-5): `_samvada_outs + 0`
otherwise retained a raw `sd_bus *` that is dangling the moment
`close_bus` has run.

None of these are synchronised — see
§[Threading contract](#threading-contract). `_samvada_outs`
being a single shared scratch across `init` and every
`take_device` is the specific reason concurrent calls are not
merely racy but actively corrupting.

## Error-code catalog

Quick-reference for the negative codes consumers will see. All
are `-errno` semantics inherited from sd-bus — magnitudes match
`/usr/include/asm-generic/errno-base.h` and `errno.h`.

| Magnitude | Symbol | Source | Meaning in samvada |
|---|---|---|---|
| 2 | `ENOENT` | samvada **or** logind | no system-bus socket to connect to; or logind's `System.Error.ENOENT` (e.g. no such device node) |
| 6 | `ENXIO` | sd-bus | no logind session for the caller's pid (`NoSessionForPID`), or `NameHasNoOwner`. Earlier revisions of this page listed 113 here; libsystemd 262 says 6 |
| 9 | `EBADF` | C shim, native **or** samvada | the `TakeDevice` reply carried no usable descriptor — a peer-bus contract violation. In the shim it read back `fd < 0`, and `sb_take_device` returns this explicitly rather than reading a stale `errno` from a syscall it never made; natively (1.1.2), any malformed-reply case listed under [`samvada_session_take_device`](#samvada_session_take_device), including a descriptor that is not the device asked for; in the public layer (1.1.2), a backend that reported success with no descriptor. **In practice it is not a duplication failure** — a failed dup returns its own errno (see 23 / 24 below); only one failing with `EBADF` itself or with no errno reads back as 9, which a descriptor sd-bus has just handed over cannot produce |
| 12 | `ENOMEM` | C shim, or sd-bus's mapping | libsystemd or the bus is out of memory (`NoMemory`). samvada's own scratch has been static since 1.1.3, and it returned this code when an allocation failed before |
| 13 | `EACCES` | sd-bus **or** native | logind denied: `TakeControl` on the first `take_device` (logind refuses control of this session — the seatless case), or `TakeDevice` (no DRM master available). Natively, from `samvada_init`, the bus refusing authentication (`REJECTED` / `ERROR`, or an `OK` without a 32-hex GUID). Until 1.1.2 the SASL loop also answered `-13` for a server that closed, a receive error, `EINTR`, or a reply split over more than 32 reads; those now carry `-104`, the errno, a retry and the deadline's `-110` |
| 16 | `EBUSY` | samvada **or** logind | from `samvada_init`: called again before `samvada_release`; from `samvada_session_take_device` (since 0.6.0, ADR-0004): its `TakeControl(false)` against a session another controller already holds (`System.Error.EBUSY`) |
| 22 | `EINVAL` | **five sources — ambiguous** | see below |
| 23 | `ENFILE` | C shim | `fcntl(fd, F_DUPFD_CLOEXEC, 3)` failed: system-wide file-table exhaustion |
| 24 | `EMFILE` | C shim, both backends | `fcntl(fd, F_DUPFD_CLOEXEC, 3)` failed: this process hit `RLIMIT_NOFILE`; or (1.1.2, public layer) 256 devices are already held |
| 38 | `ENOSYS` | samvada | requested slot is null (backend doesn't implement that fn). Since 0.5.1 this also means a **pre-0.5.1 backend table** when it comes from `samvada_init` and the null slot is `take_control` |
| 71 | `EPROTO` | native | a malformed reply or corrupt stream (sd-bus would say 74 `EBADMSG` for a bad endian byte — a documented divergence); from `samvada_init` (1.1.2), a SASL exchange that filled the buffer without ending, a Hello reply that names no `:` unique name, or a `GetSessionByPID` reply that is not an `o` holding a valid object path |
| 104 | `ECONNRESET` | sd-bus **and** native | the connection dropped: from the call that saw it, and from every pump after (native since 1.1.1) |
| 105 | `ENOBUFS` | C shim **or** native | session path didn't fit in the 512-byte scratch; or (native) a message declaring ≥ 128 MiB |
| 107 | `ENOTCONN` | samvada | bus open returned `NULL` without an explicit error; or (native, 1.1.1) a call after the connection dropped |
| 110 | `ETIMEDOUT` | samvada **or** sd-bus | the 25 s call deadline; or the broker's `NoReply` for a call logind died holding |
| 113 | `EHOSTUNREACH` | sd-bus | `ServiceUnknown`: logind is not on the bus and could not be activated |
| any other | (sd-bus) | sd-bus | pass-through; consumer logs and aborts |

**Big-endian messages** (native): the framer accepts them and the
unmarshaller reads little-endian only, so a big-endian message is
discarded — its descriptors with it, since 1.1.2 — and a big-endian
*reply* to a pending call is never matched: the call times out, `-110`,
where sd-bus would byte-swap and accept it. It cannot be misread as a
match (a byte-swapped `fields_len` always exceeds the message). logind
and the broker emit native little-endian on every target samvada
supports.

### `-22` is ambiguous

There are **five** independent ways to get `-22` back from a
device call, and samvada does not distinguish them:

1. **samvada not initialized** (Cyrius side, `src/samvada.cyr`)
   — `_samvada_table == 0`, i.e. `samvada_init` was never called,
   returned an error, or `samvada_release` has since run. Also
   covers `samvada_init`'s own rejects: a null table, or a `kind`
   word that is not `1` / `2`.
2. **Bad devnum** (since 1.1.2 `_samvada_devnum_ok` in
   `src/samvada.cyr`, before any wire traffic; behind it `devnum_ok` in
   `deps/samvada_main.c` and `dbus_session_devnum_ok` in
   `src/dbus_session.cyr`) — `major` or `minor` outside
   `[0, UINT32_MAX]`, rejected before the `int64 -> uint32` cast
   that would otherwise truncate it silently. New in 0.5.1
   (MED-2); before it, `SECURITY.md`'s claim that these were
   "validated at C boundary" was simply untrue.
3. **logind's own devnum rejection** — a `major`/`minor` that
   fails logind's validity check comes back as
   `org.freedesktop.DBus.Error.InvalidArgs`, "Device major/minor
   is not valid.", which sd-bus maps to `-EINVAL`.
4. **`org.freedesktop.login1.NotInControl`** — libsystemd's error
   map translates it to `-EINVAL` as well (verified live; see
   `dbus-marshalling.md` §Session control). samvada takes control
   before a device call (on the first take, ADR-0004), so this
   should not appear on a healthy session — but control can be lost
   afterwards (a root process forcing control away, or the session
   ending), and
   samvada does not re-check.
5. **A device samvada already holds** (1.1.2, `src/samvada.cyr`) —
   refused before any call, as logind's `DeviceIsTaken` would answer
   it; and on release, logind's `DeviceNotTaken` for a device this
   session does not hold.

Case 4 is the nastiest, because it is indistinguishable from
case 1 — "you never took control" and "you passed me a bad
table" are the same integer. A consumer must check its own state
and its own arguments first; the wire gives it nothing. The
native backend reads `ERROR_NAME` (header field 4) directly, but
since 1.1.1 maps it through sd-bus's own table
(`tests/fixtures/sdbus_errno_map.tsv`), so both backends return the
same squashed errno; no public fn surfaces the name.

Consumers should treat any negative value as fatal — there is
no transient / retry path in the v0.x API — and should branch on
the sign, not the magnitude. libsystemd owns the mapping from
dbus error *names* to errno numbers, so a logind error whose
name is not in libsystemd's table arrives with a magnitude this
page cannot enumerate.

## Test coverage map

Each public symbol's pins in `tests/samvada.tcyr` — **250
asserts**, all green with no bus, no logind and no device. The
suite as a whole is **1205 asserts** across six suites; see
[`state.md`](../development/state.md) for the per-file split:

| Fn | Test group | Asserts |
|---|---|---|
| `samvada_version` | `v1.1.3 packed triple` | 4 (packed + 3 lanes) |
| `samvada_init` (null) | `init rejects null table` | 1 |
| `samvada_init` (NULL kind) | `init rejects NULL-kind table` | 2 (alloc + reject) |
| `samvada_init` (unknown kind) | `init rejects an unknown backend kind` | 2 (`kind=99` rejected, `PURE_CYRIUS` accepted) |
| `samvada_init` (double-init) | `init rejects double-init without release` | 10 (re-init `-EBUSY` + release clears the guard) |
| `samvada_init` (no control) | `init does NOT take session control (ADR-0004)` | 9 (no TakeControl at init, nor ReleaseControl at a release that took nothing) |
| `samvada_session_take_device` (control lifecycle) | `take_device acquires control on first use`, `a failed take_device gives control back (VT stays live)`, `a failed take keeps control if a device is still held`, `releasing the last device restores the VT` (0.6.0); `a timed-out first take still gives control back; with others held it sends nothing`, `a timed-out TakeControl leaves control owed`, `a failed ReleaseControl is retried, not forgotten`, `ReleaseControl answered NotInControl is not asked again` (1.1.2) | — |
| `samvada_session_take_device` / `release_device` (held table) | `take_device range-checks major/minor before taking control`, `take_device refuses a device it already holds…`, `a failed take with devices held releases that device, unless the bus failed`, `releasing a device samvada never handed out does not revoke the live one`, `a release logind refuses still forgets the device…`, `release_device range-checks…` (1.1.2) | — |
| `samvada_init` (old table) | `init rejects a pre-0.5.1 table (no take_control slot)` | 3 (`-ENOSYS` + API left disarmed) |
| `samvada_init` (no latch) | `a failed init leaves no EBUSY latch` | 3 |
| `samvada_init` (self-clean) | `init self-cleans on late failure (no armed API, no leak)` | 19 (a session-path failure, null `get_session_path` / `open_system_bus` slots, and a TakeControl failure that now surfaces from `take_device`) |
| `samvada_session_take_device` | `take_device: dispatch, args, fd, errors` | 6 |
| `samvada_session_take_device` | `take_device fd sign-extension across int32` | 6 |
| `samvada_session_release_device` | `release_device normalises a positive rc to 0` | 4 |
| `samvada_pump_signals` | `pump_signals: dispatch + count pass-through` | 4 |
| `samvada_release` | `release is idempotent` | 2 (two consecutive calls) |
| `samvada_release` | `release drops control, closes bus, wipes scratch` | 10 |
| `samvada_main` | `samvada_main: returns, and surfaces init's rc` | 3 |
| `samvada_init` / `take_device` / `release_device` (memory) | `the public layer keeps nothing in the consumer's allocation scope` (1.1.3); the native backend's twin is in `tests/dbus_session.tcyr` | 12 |
| `samvada_native_init` | none in `tests/samvada.tcyr` (it opens the real system bus); the table it builds is pinned by `native: populates every slot the C shim does` and `native: fn arities match the frozen fncallN shapes` in `tests/dbus_session.tcyr` | — |
| (all public) | `each public fn dispatches through its OWN slot` | 7 |
| FFI plumbing | `ffi: slot offsets pin C shim contract` | 12 (10 slots + kind + size) |
| FFI plumbing | `ffi: append-after-kind layout invariants` | 10 |
| FFI plumbing | `ffi: backend kinds` | 3 |
| FFI plumbing | `ffi: alloc/get/set round-trip` | 7 |
| FFI plumbing | `ffi: get_slot is null-safe` | 3 |
| FFI plumbing | `ffi: set_slot is null-safe (the WRITE path)` | 3 |
| — | `smoke` | 2 |

### The "needs hardware" claim was false

This page asserted from 0.2.0 through 0.5.0 that
`samvada_session_take_device`,
`samvada_session_release_device` and `samvada_pump_signals` had
**no `tcyr` coverage** because "they need a running system dbus +
logind + a real device node". That was wrong. The fn-table is
just function pointers, so a **pure-Cyrius mock backend**
(`mock_table_new` in `tests/samvada.tcyr`, 0.5.1) exercises the
entire dispatch path — argument marshalling, out-parameter
read-back, rc normalisation, error mapping, call counting —
against no hardware at all. Every 0.5.1 repair is
mutation-proven: reverting the fix makes the suite fail.

What the mock backend does **not** cover, and what genuinely
remains gated:

- **The C wrapper bodies.** `sb_take_device`, `sb_get_session_path`,
  `sb_take_control` and friends in `deps/samvada_main.c` are
  compile-checked by CI (twice, with and without
  `-DSAMVADA_STANDALONE_MAIN`, under
  `-Wall -Wextra -Werror -Wshadow -Wconversion -Wsign-conversion
  -Wcast-qual -Wformat=2`) and their slot `#define`s are
  cross-checked against `src/samvada_ffi.cyr`; since 1.1.2
  `tools/shim_slot_check.c` (CI) executes every wrapper against a
  fake libsystemd that records what each sends — member,
  destination, interface, path, arguments — including
  `sb_take_device`'s `F_DUPFD_CLOEXEC` failure, its errno
  pass-through, the 256-event pump cap, `devnum_ok` and the
  read-back `fd < 0` branch.
- **Live-bus end-to-end.** No CI job covers it: a runner has no seat.
  mabda's `gpu_surface_configure_native_logind` ran the native backend
  end to end from a seated text console on samvada 1.1.2, for its
  4.4.0 and 4.5.3 releases (`roadmap.md` § The seated run): take a DRM
  card, present on it, release it, take it again.
  `tests/samvada_live.bcyr` (the live-bus bench scaffold, 0.4.0)
  drives handshake / take_device / pump through a real table but
  SKIPs without a `LIBSYSTEMD`-kind backend, which the
  standalone build can never provide. The 0.5.1 `TakeControl` fix was
  reproduced by hand against a running `systemd-logind` (without
  it, "You are not in control of this session"; with it, the
  call advances past the control check), a manual observation, not a
  gate.
- **Signal delivery.** Untested because
  [unimplemented](#samvada_pump_signals) — slots 48 and 56 are
  populated by the shim and dispatched by nothing.

## Cross-references

- [ADR-0001 — C shim, then pivot](../adr/0001-c-shim-then-pivot.md) — why the shim exists and when it retires
- [ADR-0002 — append-after-kind FFI invariant](../adr/0002-append-after-kind-ffi-invariant.md) — why slots 72 / 80 landed where they did
- [`dbus-marshalling.md`](dbus-marshalling.md) — wire format; §Session control for `TakeControl` / `ReleaseControl`, §PauseDevice / ResumeDevice for the signal gap
- [`../guides/consumer-link.md`](../guides/consumer-link.md) — two-stage build (consumer-owned `main()` + `samvada_shim_init()`)
- [`../development/roadmap.md`](../development/roadmap.md) — the seated run (live-bus e2e), v1.2.0 (C-shim retirement)
- [ADR-0004 — session-control lifecycle and signal visibility](../adr/0004-session-control-lifecycle-and-signal-visibility.md) — N0's outcome: control scoped to device ownership, no signal delivery
- [`../audit/2026-09-09-audit.md`](../audit/2026-09-09-audit.md) — the CRIT / MED / LOW finding IDs cited throughout this page
- [`../audit/2026-10-29-audit.md`](../audit/2026-10-29-audit.md) — the A-lane close-out (A-1, A-2, A-4, A-6) behind the 1.1.1 notes
- [`../audit/2026-10-29-p1-audit.md`](../audit/2026-10-29-p1-audit.md) — the 1.1.2 P(-1) pass (§ Re-verification, § Final pass) behind the 1.1.2 notes
- [`../sources.md`](../sources.md) — protocol citations
- [`../../SECURITY.md`](../../SECURITY.md) — threat model
