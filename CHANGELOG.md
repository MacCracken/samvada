# Changelog

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [1.1.3] — 2026-12-24

**Cyrius 6.7.18 → 6.7.24, and samvada off the consumer's heap.** The
buffers samvada keeps between calls were blocks from the consumer's
allocator, so a consumer that took that memory back left samvada
writing to it, and calling through it. They are static arrays now. The
one 1.1.2 repair without a test has one, and the security scan sees
three things it did not. The public surface, the FFI layout (11 slots /
88 bytes, `kind` at +64), `dist/samvada.deps` and what goes over the wire
are unchanged. 1205 asserts (was 1152).

### Breaking
- **A consumer must pin cyrius ≥ 6.7.22 to build the 1.1.3 bundle** (was
  6.6.13). It now calls the stdlib's `sys_clock_gettime` (first in 6.7.22)
  and `memmove` (6.7.19); on 6.7.21 `cycc` refuses it with `undefined
  function 'sys_clock_gettime'`. Verified by compiling a consumer of the
  bundle with each toolchain's own `cycc` and stdlib: 6.7.18, 6.7.19 and
  6.7.21 fail; 6.7.22, 6.7.23, 6.7.24 and 6.8.0 (mabda's pin) build, and
  what they built connected, pumped, released and connected again on a
  live system bus. **Migration:** move your pin to 6.7.22 or later
  (`docs/guides/consumer-link.md` § Upgrading from 1.1.2 to 1.1.3).

### Fixed
- **Samvada kept its state in memory the consumer could take back.**
  Seventeen buffers and the fn table came from `alloc()` on first use and
  were kept for the life of the process: 18,672 bytes after the first
  connect and pump. With cyrius
  6.7.19's allocation scopes a consumer that makes its first call inside
  `alloc_push()` / `alloc_pop()` frees them without knowing it, and
  `alloc_reset()` always did. The next call then used memory that held
  something else: a program that connected inside a scope and pumped after
  it was killed by a signal (exit 139) with the 1.1.2 bundle, and runs
  through with this one, which takes nothing from the scope. All of it is
  static data now, 18,928 bytes of zeros that add nothing to the file.
- **The security scan could be walked past in three ways**, two of them
  opened by the toolchain. (1) `lib/io.cyr` includes `lib/mmap.cyr` since
  6.7.19, so samvada's build could map memory, make it executable and
  jump to it, and the scan knew only one of the names that takes; it
  refuses every fn of that module now. (2) String literals joined with
  `+` are one literal since 6.7.19, so `"/e" + "tc/hostname"` opened the
  file and scanned clean; joined literals are judged as the one they
  make. (3) The 64 KB buffer limit counted entries as bytes: a
  module-scope `var b[N]` is N 64-bit words, and `var b: T[N]` was not
  looked at. The first two were run end to end before the fix. Each is a
  planted violation that must fail. Two rarer shapes can still get past
  (2) and (3), because the scan reads every arm of an `#ifdef` and the
  compiler only the one it takes: a path split by `+` with a conditional
  directive between its pieces, and a module-scope `var b[N]` of 8,192
  to 65,535 words after a fn that has a `{` too many when every arm is
  read. Nothing in samvada has either; both are open in
  `docs/development/roadmap.md`.
- **The zero-heap test failed at random on a busy machine**: one of its
  steps depended on what arrived within 20 ms. It decides by messages now.

### Added
- **Tests for the EINTR retries** (P1-5, the one 1.1.2 repair without
  any). A timer signal arrives every 10 ms while a call waits, while the
  handshake waits and while a send is blocked, and the handler plays the
  peer on its third run, so a wait that gives up on a signal fails.
  Taking out any one of the retries on those paths fails a test. They run
  on x86_64 only: the stdlib cannot install a handler, so the test does
  it with that architecture's syscall numbers and structures.
- **Tests that samvada outlives an allocation scope**, for the public
  layer and the native backend (they fail on 1.1.2), and one that no
  static block, at the size its module uses, runs into the next global.
- **`tools/state_sync.py` — the state.md hook CLAUDE.md described but
  nobody had built.** It regenerates the facts in
  `docs/development/state.md` that can be read off the tree — version
  and release date, the toolchain pin, CI runners and pinned actions,
  public and internal fn counts, the FFI table, the stdlib leaves, the
  errno-map, fixture and bench-baseline counts, and every suite's
  asserts, by running each suite on its own — into marked blocks, and
  the hand-typed copies of those numbers left the prose of `state.md`,
  `README.md` and `CONTRIBUTING.md`. The hand-written prose carries a
  `narrative` marker that only a person sets: the snapshot reads stale
  until someone acknowledges the prose for the new version (the tool
  cannot check that it was rewritten, only that someone said so).
  `release.yml` refuses a stale snapshot; `ci.yml` warns on one (it is
  refreshed per release, not per push) and fails if the tool errors.
  Both run its self-test first, which a mutation pass (18 single-point
  mutants) could not get past, and ci.yml plants a stale row that must
  be reported. It runs before the tag, as
  `cyrius distlib` does: `release.yml` writes nothing back, and a
  commit after the tag would leave the tag's own `state.md` stale.

### Changed
- **The toolchain pin is cyrius 6.7.24** (was 6.7.18), with the
  installer's commit and sha256 and the toolchain tarball's sha256 in
  both workflows. Both downloads are retried now: GitHub answered 503 to
  the installer's while this release was prepared, and in `release.yml`
  one such answer would leave a tag without a release.
- **samvada has no `-12` (`-ENOMEM`) of its own.** It has nothing left to
  allocate, so `samvada_init`, `samvada_main` and `samvada_native_init`
  cannot run out. logind can still answer it.
- **The clock is read through the stdlib** (`sys_clock_gettime`), not the
  literal syscall number 228, which the scan no longer allows, and the
  receive buffer is compacted with the stdlib's `memmove`.
- **The seated run is on record.** The README, `SECURITY.md`, the roadmap
  and the API docs said no `TakeDevice` had ever transferred a real
  descriptor. mabda has done it from a text console, with 1.0.1 and
  1.1.2, on AMD and NVIDIA: take the card, present on it, give it back,
  take it again (`docs/development/roadmap.md` § The seated run). That was
  the gate on deleting the C shim (1.2.0).
- **Smaller and faster by the compiler.** The smoke binary is 104,688 B
  (was 115,136), 12,920 B with DCE (was 20,928). Best of 488 runs of each
  build taken in turn on a busy machine: an idle pump 1230 → 1068 ns, a
  small signal drained 3821 → 3200 ns, a call whose reply is waiting 11.2
  → 10.1 µs. 1.1.2's sources built with 6.7.24 measure the same as 1.1.3's
  (`docs/benchmarks.md`, Run 11).
- **Documentation corrected against 6.7.24**: `CLAUDE.md` said a `var
  buf[N]` inside a fn is static data (it is on the stack) and that N is
  always bytes (at module scope it is 64-bit words), `SECURITY.md`
  that large buffers belong on the heap, and `CONTRIBUTING.md` that
  records do. samvada keeps neither there now.
- **Documentation sweep after 1.1.2.** Every living doc was checked
  against the code, tools and CI, and each finding against the code
  again before it was applied: stale descriptions of the CI and
  release workflows, the consumer-link recipe, the error catalogue,
  the wire-format notes, the Cyrius language conventions in
  `CLAUDE.md` (cyrius 6.7.18 accepts comparisons in call arguments,
  negative literals and block-scoped `var`s), file headers in `src/`
  and `tools/`, and the ADR and proposal status lines. Comments only
  in code; `dist/samvada.cyr` is regenerated to match. The released
  1.1.2 entry below is corrected in one place: it now says that its
  EINTR retries (P1-5) had no test.

## [1.1.2] — 2026-10-29

**A deep P(-1) pass, and one HIGH.** Four independent reviews of the
1.1.1 tree — the wire path, the session layer, the CI gates and a CVE
review — found that **any local user could choose the descriptor
`TakeDevice` returned**, three ways for a bus peer to fail a call or
close the bus, gates that could be walked past, and a public layer whose
bookkeeping could revoke a live device. Every repair but the EINTR
retries (P1-5, untested) is pinned by the finding's own proof of
concept and mutation-tested, and the repaired tree was re-verified
twice — five fresh reviewers and two refuting skeptics, then a final
three-lens pass and a skeptic over the merged tree
(`docs/audit/2026-10-29-p1-audit.md` § Re-verification, § Final pass). Same toolchain (cyrius 6.7.18);
the FFI layout (11 slots / 88 bytes, `kind` at +64) and the eight public
signatures unchanged. 1152 asserts (was 873 — 1.1.1's headline 879 counted
the six suite files as asserts). On aarch64, verified under
`qemu-aarch64` but for the five asserts that need `MSG_CTRUNC`, which
qemu-user does not deliver (roadmap).

### Breaking
- **A consumer must pin cyrius ≥ 6.6.13 to build the 1.1.2 bundle** (was
  6.6.5). It now calls the stdlib's `fd_wait_ready` (first in 6.6.13) and
  `sys_statx` (6.6.12); on 6.6.12 `cycc` refuses it with
  `undefined function 'fd_wait_ready'`. Verified by compiling a consumer
  of the bundle with each toolchain's own `cycc` and stdlib: 6.6.12
  fails, 6.6.13, 6.7.5 (mabda's pin) and 6.7.18 build. **Migration:**
  move your pin to 6.6.13 or later (`docs/guides/consumer-link.md`
  § Upgrading from 1.1.1 to 1.1.2).
- **`samvada_init` (native) says why the SASL exchange failed.** Through
  1.1.1 the SASL loop answered `-13` for a server that closed, a receive
  error, `EINTR`, a reply split over more than 32 reads, and `REJECTED`
  alike (an expired receive was already `-110`); now a server that
  closed is `-104`, a receive error its errno, `EINTR` a retry, a slow
  server waits to the deadline (`-110`), a buffer that filled `-71`, and
  `-13` means only that the bus refused authentication. A Hello reply that names no `:` unique name, and a
  `GetSessionByPID` reply that is not an `o` holding a valid object path,
  are `-71`. **Migration:** a consumer that branched on `-13` for "could
  not connect" should branch on `< 0`.
- **`samvada_pump_signals()` (native) returns receive errors.** It
  returned 0 for any receive error but a disconnect, so a pump on a
  descriptor gone bad reported a quiet bus for ever. **Migration:** treat
  any negative pump as an error, as the docs always said.
- **The C shim opens its own connection** (`sd_bus_open_system`, closed
  with `sd_bus_flush_close_unref`), not the thread's shared default bus.
  Code in the consumer that used `sd_bus_default_system` no longer shares
  samvada's connection — or its session control. **Migration:** none, unless
  something relied on that sharing.

### Security
- **A descriptor on a message samvada could not parse stayed queued
  for the next `TakeDevice`** (P1-1, HIGH). Descriptors were attributed
  to messages by each message's own `UNIX_FDS` field, and a message whose
  header samvada could not walk — any big-endian message, or one with an
  unknown field type ahead of `UNIX_FDS` — counted as carrying none. Any
  local user can send samvada such a directed signal with a descriptor
  attached; the next `take_device` returned that descriptor, with
  success, and logind's went to the next take, for another device. The
  bug class of CVE-2022-42012; the C shim was never affected. Now every
  read stops at the end of the message at the head of the buffer — sd-bus's
  own rule — so a message's descriptors are exactly those that arrived
  with its bytes, and consuming a message closes every one it did not
  hand out. Nothing about the message is consulted. `take_device` takes
  the reply's `h` index (it was ignored) and requires a `(hb)` body, a
  `UNIX_FDS` equal to what arrived, and an untruncated set.
- **A signal carrying three descriptors closed samvada's bus** (P1-2).
  The control buffer held one; the truncation branch dropped the bytes
  and answered `-EPROTO`, a disconnect. It holds `SCM_MAX_FD` (253) now,
  delivers every descriptor, and a truncation keeps the bytes.
- **64 one-descriptor signals ahead of a reply failed the call** (P1-3).
  The call's 64-read budget is gone: its deadline is its only bound, and
  every wait is a poll for the time that is left — which also ends a
  call at its deadline, not up to one `SO_RCVTIMEO` (25 s) past it.
- **An over-cap message straddling a send made the genuine reply
  "stale"** (P1-4). The send-time watermark is a stream position now.
- **One signal to the consumer failed its call** (P1-5): `SO_RCVTIMEO`
  stops the kernel restarting an interrupted receive. EINTR is retried
  on the call path and in the handshake, under the deadline.
- **The public-surface and boundary gates missed a `public fn` written
  after other code on the same line** (P1-6). Both read code through
  `tools/cyr_scan.py` now — comments and strings blanked, declarations
  matched anywhere, every `fn` and `public` token accounted for — and
  CI plants a same-line export and requires the gate to fail.
- **The spawn scan could be walked past** (P1-14): `SYS_execve` /
  `__NR_execve`, `execvpe`, `posix_spawnp`, `clone`, hex syscall numbers,
  `&sys_execve`, and any code on a line starting `#` or `*`. It is
  `tools/security_scan.py`, with each bypass a positive control.
- **`tools/dbus_tap.py`'s socket was reachable under the default
  umask** (P1-17), and its upstream connection authenticates as its user.
  It is 0600 under umask 077, captures included.

### Fixed
- **A take that failed after logind granted it could later revoke a
  live device** (P1-8). The public layer counted held devices; a release
  of a device it never counted could bring the count to 0 and drop
  control, which revokes every device. It holds devices by number now,
  refuses a second take of a held device (`-22`, logind's
  `DeviceIsTaken`), and puts logind's view back in step after a failed
  take — for both backends, including the shim's `F_DUPFD_CLOEXEC`
  failure.
- **Control was taken before device numbers were range-checked** (P1-7);
  `TakeControl` mutes a seated VT. They are checked first.
- **A failed `ReleaseControl` was forgotten** (P1-9), leaving the console
  muted; it is retried, and `TakeControl` re-sent whenever nothing is
  held (logind answers it idempotently).
- **A request was still sent on a stream that can no longer be framed**
  (P1-11). It is refused, with the fault's errno.
- **Re-initialising leaked queued descriptors**; **the pump swallowed
  receive errors** and now returns them, and drains until the socket is
  empty (256 events / 1024 reads per call); **a bus socket on fd 0** read
  as "no bus" and leaked — it is moved above stdio (P1-12).
- **The C shim shared the thread's default bus**, so other code using
  it shared samvada's session control, and its close did not close it.
  It opens a private connection and flush-closes it (P1-12).
- **Parsers** (P1-13): a header field of any basic type is stepped over
  (only `s`/`o`/`u`/`g` were); a defined field with the wrong type is
  malformed, as in sd-bus; the limit is checked before `fields_len` is
  read; `AGREE_UNIX_FD` without a prior `OK` is an error; a signature over
  255 bytes poisons the message; a malformed `inactive` no longer reaches
  `active_out` as `-1201`.
- **No gate checked what the shim stores at each slot** (P1-15).
  `tools/shim_slot_check.c` links the shim against a fake libsystemd and
  calls every slot; its swapped-table control must fail. **The corpus
  gate** now checks each fixture's sha256 against `MANIFEST.md`.
- **Tests that could not fail** (P1-16) assert what they claim, and a
  test that wrote 4 bytes past its buffer no longer does.
- **Verified live, unseated**: `samvada_native_init` →
  `samvada_pump_signals` ×2 → `samvada_release` → re-init against this
  host's system bus (dbus-broker 37), from the 1.1.2 bundle: every call
  0. No session control is taken on that path (ADR-0004); `TakeDevice`
  still has never run on a seat (the CG lane).
- `tools/differential/` compares a successful take as success, not as
  two descriptor numbers, closes it, and refuses to run without
  `SAMVADA_DIFF_TAKES_CONTROL=1` — it takes session control.

- **What the re-verification found in the repairs themselves**, and
  fixed (P(-1) audit § Re-verification). Five fresh reviewers broke the
  repaired tree in 34 confirmed ways, none of them a way to misattribute a
  descriptor — every H1 variant they replayed returned the reply's own:
  - `take_device` now checks the descriptor **is** the device asked for —
    a character device whose rdev is `(major, minor)`, by `statx`, open
    read-write and not `O_PATH`, as logind opens it — so a wrong
    attribution can no longer hand out a different device, a socket, or a
    descriptor nobody could read. It proves identity, not provenance: a
    descriptor naming the same node, opened read-write by someone allowed
    to, still passes, and the attribution fix is what keeps one from
    being handed out.
  - A received descriptor never lands on 0..2 (the shim's
    `F_DUPFD_CLOEXEC` minimum is 3 too): with stdout closed, a device on 1
    would have taken every later print.
  - The send is under the deadline too: a broker that stopped reading
    blocked a call for ever once the send buffer filled. Every send is
    non-blocking with a poll for writability for the time left, and
    `SO_SNDTIMEO` (25 s) is the backstop; a request cut off part-way, for
    any reason, latches the connection closed.
  - A readable-but-empty socket (one `MSG_OOB` byte) no longer blocks a
    call past its deadline — it hung for ever without `SO_RCVTIMEO`; a
    clock that fails mid-call ends it instead of polling for ~24 days.
  - The SASL handshake is bounded by the deadline alone (it kept a
    32-read cap, which EINTR used up) and says why it failed: `-110`,
    `-104`, `-71` or the errno, where its loop said `-13`. `OK` needs a
    32-hex GUID. The handshake and Hello now run over a socketpair in
    the tests.
  - Every message the reply loop considers is validated whole first —
    no code 0, no defined field twice, NUL-terminated strings, valid
    object paths — so acceptance no longer depends on field order. The
    Hello reply must name a `:` unique name; GetSessionByPID must answer
    an `o` holding a valid path; a session path must be one.
  - **The public layer**: a release forgets the device whatever logind
    answers, so a device logind already dropped (hot-unplug) no longer
    pins control for ever; a take that times out with other devices held
    sends nothing more to a logind that is not answering, while a timed-out
    *first* take still hands control back, so the console is not left
    muted (ADR-0004); a timed-out `TakeControl` is remembered;
    `release_device` range-checks; a negative descriptor with a success
    code is `-9`; a 257th held device is refused, `-24` (`-EMFILE`).
  - **The gates**: attribute directives (`#must_use public fn …`) and
    `pub` no longer hide declarations; the errno map is asserted from the
    fixture file at run time; syscall numbers are allow-listed, not
    pattern-matched; the shim object's undefined symbols are allow-listed;
    `shim_slot_check` checks every call's arguments. The bundle, compiled
    as a consumer links it, must reference no external symbol (`nm -u`
    empty), and the shim's undefined symbols must all be on
    `tools/shim_symbols.txt`. Every bypass the reviewers demonstrated is a
    planted violation in CI or a `--self-test`, which must fail for its own
    reason. After the final pass: `cyr_scan` applies cycc's own `#` rule
    (a `#word` comment or a `#define` holding a quote had hidden code from
    every gate); `[deps].stdlib` is frozen (`tools/stdlib_allowed.txt`) and
    modules that fork, exec or map executable memory are refused by name;
    the syscall allow-list is positive and `mmap` / `mprotect` are refused;
    `#derive`, `enum` and `#define` are refused in the bundle; the shim may
    include only system headers and its objects may contain no syscall
    instruction; `shim_slot_check`'s fake libsystemd can fail, pinning the
    shim's error paths.
  - A pidfd from `SO_PASSPIDFD` is closed, not leaked.

### Changed
- **Two receives per message.** Bounding every read to one message costs
  a second `recvmsg` per message, and the call path a `poll` per wait —
  the read pattern sd-bus uses. Over a socketpair (`tools/rxbench.cyr`),
  three rounds alternating with 1.1.1, median (range): draining signals
  **486 (479–501) → 2133 (2113–2138) ns per message**; a call whose reply
  is already waiting **6.5 (6.46–6.64) → 14.2 (13.94–14.43) µs**; an idle
  pump **652 (649–656) → 649 (638–653) ns** — flat once every receive
  stopped clearing all 1032 bytes of its control buffer, which cost
  ~150 ns. Against a logind round trip of well over 100 µs, and logind's
  handful of signals per VT switch. The four CPU baselines are flat
  (docs/benchmarks.md, Run 10).
- The 1.0.1 parse-based descriptor dropping (`_dbs_unix_fds`,
  `_dbs_drop_n`, `dbus_session_drop_fds_of`) is deleted; the one-fd
  receive (`dbus_sys_recv_fd`, `dbus_sys_recv_fd_flags`,
  `dbus_sys_parse_scm_rights`) is replaced by `dbus_sys_recv` and
  `dbus_sys_parse_rights`; `dbus_socket_write_all` and
  `dbus_frame_maybe_compact` are replaced by the deadline-bounded
  `_dbs_write` and `dbus_frame_prepare`; the connect handshake is split
  into `dbus_session_sasl` and `dbus_session_hello`, so the tests drive
  it over a socketpair. All internal.

### Removed
- Dead code: `dbus_auth_no_fds` (never produced), `dbus_frame_ok`,
  `dbus_frame_msg_flags`, `dbus_unmarshal_ok`, `dbus_unmarshal_flags`,
  `dbus_session_unique`, `dbus_session_unique_len`,
  `dbus_session_last_error` (and the state it read). The floor that
  remains: 24 fns are reached only from tests — layout pins, test
  hooks (`dbus_session_set_timeout_ms`, `dbus_session_fail_clock_after`,
  `dbus_frame_moved`, ...) and
  message builders — deliberately.

### Documentation
- `SECURITY.md` and the roadmap said a big-endian peer "fails safe"; its
  descriptors were P1-1. True now, and both say since when.
  `public-api.md` said logind accepts `ReleaseDevice` for a device never
  taken: it answers `DeviceNotTaken` (`-22`). `CLAUDE.md` called
  `objcopy -L` required; only below cyrius 6.6.2. `SECURITY.md`'s
  supported-versions table still named 1.0.x current. Thirteen more
  claims the repairs made false are corrected (counts, the device
  counter, the auth rule, the differential's role), and `public-api.md`
  records the native backend's per-case divergence from libsystemd on a
  malformed `TakeDevice` reply, measured.
- The roadmap's upstream-issue lines are gone: the roadmap holds
  samvada's own work.

## [1.1.1] — 2026-10-29

**The A lane, closed with evidence.** The roadmap's four open A items
(resource exhaustion, build and supply chain, the protocol state
machine, the public API contract) each closed with a test, a gate or
a measurement, never with "the code was reviewed". The one exception
is signing release tags, which needs the maintainer's key and is
written up as a procedure in `CONTRIBUTING.md`. Every item but A-6's
turned up at least one real defect, listed under Breaking and Security.
Same toolchain (cyrius 6.7.18); FFI
layout (11 slots / 88 bytes, `kind` at +64), the eight public
signatures and the C shim unchanged. 879 asserts (was 586).

### Breaking
- **The bundle is private-by-default: a consumer can name only the
  eight public fns** (A-6). In 1.1.0 all 201 fns in
  `dist/samvada.cyr` were reachable, because samvada never used Cyrius's
  visibility. It now opens with a bare `private` (`src/visibility.cyr`,
  first in `[lib] modules`), and the eight frozen fns are
  `public fn`. Calling anything else — `dbus_session_set_timeout_ms`,
  `samvada_ffi_alloc`, any `dbus_*` — is a compile error: `'…' is
  private to its file`. **Migration:** use the public API; the
  internals were documented unstable. mabda, the differential harness
  and the C shim reach only public fns and are unaffected (checked).
- **The native backend's error names map exactly as sd-bus's do**
  (A-4). The map held eight names and disagreed with libsystemd 262 on
  the errors a logind restart or a bus disconnect produce:

  | Error name | was | now (sd-bus) |
  |---|---|---|
  | `org.freedesktop.DBus.Error.ServiceUnknown` | -2 | **-113** `EHOSTUNREACH` |
  | `org.freedesktop.DBus.Error.NoReply` / `Timeout` | -5 | **-110** `ETIMEDOUT` |
  | `org.freedesktop.DBus.Error.Disconnected` | -5 | **-104** `ECONNRESET` |
  | `org.freedesktop.DBus.Error.NameHasNoOwner` | -5 | **-6** `ENXIO` |
  | `org.freedesktop.login1.NoSessionForPID` / `NoSuchSession` | -5 | **-6** `ENXIO` |
  | `org.freedesktop.login1.DeviceIsTaken` | -5 | **-22** `EINVAL` |
  | `org.freedesktop.DBus.Error.NotSupported` | -5 | **-95** `EOPNOTSUPP` |
  | `System.Error.<ERRNO>` (any errno name) | -5 except `EBUSY` | **that errno** |
  | `org.freedesktop.DBus.Error.NoSuchDevice` | -19 | **-5** (not an sd-bus name) |

  **Migration:** a consumer that branched on `-2` for "logind is not
  there" must branch on `-113`; anything that worked against the C
  shim now gets the same answer from the native backend.
- **A dead connection is reported, as sd-bus reports it** (A-4). Until
  now a bus that went away was invisible to `samvada_pump_signals()` —
  0 events, every call, forever — and a call after it wrote to the
  dead socket. Now: the call that sees the drop returns **-104**
  (`-ECONNRESET`; was -107 on EOF, -71 on a cut stream, -32 on a failed
  send), every later call **-107** without writing, and the pump
  **-104**. **Migration:** treat -104 or -107 from any call as "the bus
  is gone": `samvada_release()`, then re-init.
- **A message declaring 128 MiB or more is refused, -105** (A-1), as
  sd-bus refuses it (`BUS_MESSAGE_SIZE_MAX`). Until now one forged
  16-byte header committed the framer to draining ~8 GiB.

### Security
- **Stray descriptors could be handed to `take_device`** (A-4, the
  1.0.1 shape again). An ERROR reply was consumed without dropping its
  descriptors, and so was the reply to every call but `take_device`
  (TakeControl, ReleaseControl, ReleaseDevice, GetSessionByPID,
  Hello). A descriptor riding on one stayed at the head of the queue,
  and the next `take_device` popped it FIFO as its own — the mutant
  that removes the ERROR-path drop makes the test's `take_device`
  return inode 7311388, the stray's, instead of 7311390. Every
  consumed message now takes its descriptors with it
  (`dbus_session_done`), and `take_device` takes one only if its reply
  declared one. Defence in depth: only the broker and logind can send a
  reply (the 1.0.0 forgery audit), and neither puts descriptors on
  these.
- **The heap grew on every logind call, and one path was peer-driven**
  (A-1; `alloc()` never frees). Measured on 1.1.0: take_control 200 B
  per call, release_control 192, take_device and release_device 200,
  GetSessionByPID 336 — each `alloc()`ed a buffer to copy a string
  literal into — and a full init/release cycle **600 B**, measured live.
  Worse, the `MSG_CTRUNC` branch of the fd receive did an `alloc(8)`
  per truncation, and truncation is chosen by the peer: attach two
  descriptors to every message and the heap grows 8 B per message
  without bound. All now **0 B**, the live cycle included; the wire
  bytes of every call are byte-identical before and after.

### Changed
- **`tools/boundary_check.py`, a new CI gate.** It compiles two
  consumers generated from the bundle: one calling every `public fn`
  (must build), one calling every other fn (must fail, each named
  private — all 204). `tools/surface_check.py` now reads `public fn`
  and refuses a bundle whose `private` marker is missing or not its
  first declaration. Mutation-verified: no marker, a late marker and
  an extra `public` each fail.
- **`tests/fixtures/sdbus_errno_map.tsv` + `tools/sdbus_errno_probe.c`,
  and a CI gate.** The probe asks libsystemd itself for each name's
  errno; the fixture is its output (186 rows: every sd-bus
  `org.freedesktop.DBus.Error.*`, every `login1.*`, every glibc errno
  name). The test asserts every row, and the c-shim job re-runs the
  probe against the runner's libsystemd and checks the test's rows are
  the fixture's. Checked on libsystemd 262 (host) and 259 (Ubuntu
  26.04); `EFTYPE`, the one row they disagree on, is left out.
- **`release.yml` refuses to publish a bundle that is not the tag's**
  (A-2), and publishes the `.deps` sidecar as `samvada-<tag>.deps`
  with a `SHA256SUMS` row, so a consumer can check a first resolve —
  recipe in `docs/guides/consumer-link.md`.
- The framer keeps a count of bytes compaction has moved
  (`dbus_frame_moved`), so A-1's bound is a test, not an argument.
- `samvada_version()` packed triple `(1,1,0)` → `(1,1,1)`.

### Notes
- **The A lane, item by item, and what closed each.**
  - *A-1, resource exhaustion.* Compaction is linear: bytes moved never
    exceed bytes received, for seven message sizes chosen to straddle
    the cap, fed by a fast peer and a 13-byte dribbler (a mutant that
    compacts after every message breaks it). 200 drained 64 KiB
    messages allocate nothing and the stream resynchronises. 1000
    fd-bearing ResumeDevice signals leave no descriptor, no queue and
    no heap; 300 forced truncations likewise.
  - *A-2, build and supply chain.* `dist/` rebuilt from two clean
    copies of the tree, at different paths, `TZ` and locale, with the
    release-tarball toolchain: byte-identical, and the bundle carries
    no path or timestamp. The first-resolve recipe was checked against
    a real release: mabda's resolved `samvada.cyr` is the
    `samvada-1.0.1.cyr` row of 1.0.1's `SHA256SUMS`. **Still open,
    and the maintainer's to do:** signing tags. Also: the repository's
    releases are not marked immutable (GitHub API `immutable: false`),
    so published assets can be replaced — a repository setting.
  - *A-4, protocol state machine.* Mid-session disconnect, above. A
    logind restart: systemd v262 `session_load()` restores a session's
    controller if its bus name still has an owner
    (`logind-session.c:705-708`), so samvada keeps control and its
    cached state stays true; the mock test drives the new sender, the
    broker's NameOwnerChanged pair and a NoReply for the in-flight call.
    PauseDevice/ResumeDevice orderings around a TakeDevice keep every
    descriptor with its message; `PauseDevice("pause")` is drained and
    not acknowledged, per ADR-0004. The Hello-ordering divergence stays
    documented, not matched.
  - *A-6, public API contract.* Above.
- **Each fix is mutation-tested**, and every mutant fails a test:
  - the old error map and the System.Error family removed;
  - the pump hiding EOF, the closed latch removed, and EOF mapped back
    to -107;
  - reply and ERROR descriptors kept;
  - a per-call `alloc` reinstated in take_control and in the CTRUNC
    branch, and the pump keeping signal descriptors;
  - eager compaction, and the 128 MiB check removed (on the call
    path, a hang into the timeout).
- **Verified, and what was not.**
  - The full `ci.yml` passes locally and in an `ubuntu:26.04`
    container.
  - The native handshake and the init/release cycle ran live on the
    system bus from the 1.1.1 bundle, unseated.
  - mabda (cyrius 6.7.5) compiles against the private bundle under
    `-D MABDA_LOGIND`.
  - The bundle builds for consumers on cyrius 6.6.5, 6.7.5 and 6.7.18,
    with stdlib leaves before or after it.
  - **Not verified:** `take_device` on a seated session (CG lane); the
    C-shim binary executed; `release.yml`'s new steps (the tag push is
    their first run); aarch64 hardware.
- **The boundary is Cyrius-level.** An `object;` build still exports
  every fn as a GLOBAL DEFAULT symbol on 6.7.18, the private ones
  included, although the cyrius guide says private fns are omitted
  from the exported symbol table. C code linked against the object can
  therefore still declare an internal `extern`.
- **Corrupt-stream divergence, kept and documented.** A bad endian byte
  is -71 (`EPROTO`) here and -74 (`EBADMSG`) in sd-bus. On a bad
  protocol version, sd-bus drops the message and samvada fails the
  stream. samvada is the stricter of the two; a well-behaved broker
  sends neither.
- Benches flat; the smoke binary is unchanged in size. See
  `docs/benchmarks.md` Run 9.

## [1.1.0] — 2026-10-28

Toolchain minor. Pinned Cyrius bumped `6.6.20` → `6.7.18` (the 6.7
language minor), the stdlib re-vendored under it, and CI moved to
Ubuntu 26.04 LTS with every action at its latest major. One source
change came out of the 6.7.x migration notes: samvada no longer
spells any syscall number of its own under an aarch64 conditional.
The public surface, the FFI layout (11 slots / 88 bytes, `kind` at
+64) and the C shim are untouched; 586 asserts pass (585 + 1, see
below).

### Breaking
- **A consumer must pin cyrius ≥ 6.6.5 to build the 1.1.0 bundle.**
  1.0.2's bundle built on 6.6.4; older pins were not tried. The bundle's send path now
  calls the stdlib's `sys_sendto`, which cyrius added in 6.6.5.
  Measured with a probe built from the bundle under each toolchain's
  own stdlib: on 6.6.4, `cycc` exits 1 (`refusing to emit binary with
  1 reachable undefined function(s)`, naming `sys_sendto`); on 6.6.5 it builds and the native
  handshake runs; 1.0.2's bundle still builds on 6.6.4.
  **Migration:** move your `cyrius` pin to 6.6.5 or later. mabda pins
  6.7.5 and is unaffected (compile-checked, see Notes).

### Changed
- **No native aarch64 syscall number in samvada's own code.** cyrius
  6.7.12+ rewrites x86 syscall numbers on ELF-aarch64 through a
  compat chain that matches a *number*. A native number written under
  `#ifdef CYRIUS_ARCH_AARCH64` is therefore one future row away from
  a silent wrong call, and nothing judges a number returned from a
  fn. The cyrius guide's syscall rule 3 is "never write the
  aarch64-native number under an `#ifdef CYRIUS_ARCH_AARCH64`".
  samvada had five such regions; it now has none:
  - `sendto`: `dbus_socket_write_all` calls the stdlib's `sys_sendto`
    (new in cyrius 6.6.5). `dbus_socket_sendto_nr` (206 / 44) is
    removed. The file's "the stdlib has no send side" note had been
    stale since 6.6.5.
  - `recvmsg`: the call was already the stdlib's `sys_recvmsg`.
    `dbus_sys_recvmsg_nr` (212 / 47) existed only for a test to
    assert against, and is removed.
  - `clock_gettime`: no stdlib name exists, so it is spelled as the
    stdlib's own `lib/chrono.cyr` spells it: the x86 number, `228`,
    as a literal at the call site, which the compiler folds to 113 on
    aarch64 through the row chrono and `lib/bench.cyr` depend on (the
    guide's rule 2). `dbus_session_clock_nr` (113 / 228) is removed.
  - The tests' own `sendmsg` helpers (`t_sendmsg_nr`, `s_sendmsg_nr`,
    211 / 46) are replaced by `sys_sendmsg`.

  The three removed fns were `dbus_*` internals: bundle-reachable,
  but outside the frozen 8-fn surface, which `surface_check.py`
  confirms is unchanged. None has a `1000 + N` private alias: those
  exist only for native numbers a compat row already claims, and the
  decoded 6.7.18 chain has none for 1113, 1206 or 1212. Spelling one
  would have sent an unknown syscall number (ENOSYS).
- **`tests/dbus_sys.tcyr`'s numbers group** is now "the socket calls
  are the stdlib's". On x86_64 it pins `SYS_RECVMSG` 47,
  `SYS_SENDMSG` 46 and `SYS_SENDTO` 44, the kernel ABI, so a stdlib
  typo fails; `sendto` is the new assert (66 → 67). On aarch64 it no
  longer asserts numbers at all, since the stdlib may legitimately
  spell either the native or the routed x86 one. The aarch64 proof
  is behavioural, and the `-strace` run is in Notes.
- **New CI gate (security job): no native-aarch64 region.** It fails
  on `#ifdef CYRIUS_ARCH_AARCH64`, `#ifndef CYRIUS_ARCH_X86` or
  `#ifplat aarch64` in `src/` or `tests/`, and on any `#else` /
  `#elif` in a file with an arch conditional. It has its own grep,
  because `scan()` drops `#`-led lines as comments. Mutation-verified:
  each of the four region shapes exits 1; the pristine tree and a
  comment that merely mentions the macro exit 0.
- **Toolchain pin** `cyrius.cyml [package].cyrius` bumped
  `6.6.20` → `6.7.18`. In `ci.yml` and `release.yml`,
  `CYRIUS_TARBALL_SUM` moved to `1411e773…702c47fe`. That sum was
  computed from the downloaded `cyrius-6.7.18-x86_64-linux.tar.gz`
  and matched against both the release's `.sha256` and GitHub's
  asset digest. The tarball's `cycc`, `cyrius`, `cyrfmt`, `cyrlint`
  and `lib/` are byte-identical to the 6.7.18 the local gates ran on.
- **Installer pin moved to cyrius's `6.7.18` tag** —
  `CYRIUS_INSTALL_SHA` `6020f5ba…` → `a1cf8c02…`, `CYRIUS_INSTALL_SUM`
  → `28515fca…ac8f5f7`, the same bytes as the release's own
  `install.sh` asset. The 6.6.20 installer refuses a stripped
  signature at or above the first signed release, which could have
  failed CI's offline install. It does not: the
  `CYRIUS_INSTALL_TARBALL` path verifies a local `.sha256` if one is
  present and never reaches the signature check, so CI's own pinned
  sum stays the integrity floor. Verified by running the CI step
  verbatim, with a throwaway `$HOME` (see Notes).
- **Stdlib re-vendored** — `lib/` wiped and re-resolved with
  `cyrius deps`. All 26 files are byte-identical to 6.7.18's stdlib,
  and 22 of them changed. `cyrius.lock` regenerated (26 rows), and
  `cyrius deps --locked` (6.7.6+) agrees with it.
- **CI runs on `ubuntu-26.04`** — every job in both workflows,
  named explicitly. `ubuntu-latest` still resolves to 24.04, so
  leaving the label alone would not have moved anything. GitHub
  lists 26.04 as a **public preview** (`actions/runner-images#14226`:
  possible queueing, software may shift); `ubuntu-24.04` is the
  fallback label, and `ci.yml` says so. The libsystemd apt step
  keeps its conditional removal of unused third-party sources; the
  26.04 image already drops Chrome's.
- **Actions to their latest releases**, still pinned by commit SHA:
  `actions/checkout` v4 → **v7.0.1** (`3d3c42e5…`),
  `actions/upload-artifact` v4 → **v7.0.2** (`cf430e03…`),
  `actions/download-artifact` v4 → **v8.0.2** (`9000827c…`),
  `softprops/action-gh-release` v2 → **v3.0.3** (`efb35369…`). Tag →
  commit resolved through the GitHub API, dereferencing annotated
  tags. Every major's breaking notes were checked against how the
  workflows use them; none applies:
  - checkout v7 blocks fork-PR checkouts under
    `pull_request_target` / `workflow_run`, which these workflows do
    not use, and every checkout already sets
    `persist-credentials: false`.
  - download-artifact v5 changed the path for single by-*ID*
    downloads, but release.yml downloads by name.
  - download-artifact v8 makes a digest mismatch an error, which is
    stricter and wanted.
  - upload-artifact v7's unzipped upload is opt-in (`archive:
    false`), so the default zip is unchanged.
  - gh-release v3 moves to the Node 24 runtime. Its `name`,
    `body_path`, `prerelease` and `files` inputs are unchanged.
- **The C shim's retirement moves to 1.2.0.** The roadmap had
  reserved 1.1.0 for it, gated on the CG lane, which has not
  cleared. Renumbered in the roadmap, README, `state.md` and
  `consumer-link.md`; earlier CHANGELOG entries keep the number they
  were written with.
- `samvada_version()` packed triple `(1,0,2)` → `(1,1,0)`; the
  version-triple pin in `tests/samvada.tcyr` updated lock-step.

### Fixed
- **`docs/guides/consumer-link.md` quoted 6.6.20's `--emit-object`
  error.** 6.7.18 prints `error: cyrius build: unknown option
  '--emit-object'` on stderr and the usage line on stdout, exit 1,
  nothing written. The quote has been updated, and the guide's
  requires-block and symbol-visibility claims were re-checked on
  6.7.18.
- **`state.md` said a downstream build against an unreleased
  samvada needs the tag pushed first.** It doesn't: a scratch copy
  of the consumer with `[deps.samvada] path = …` builds against the
  working tree. The recipe is now in `state.md`, along with the trap
  that made it look impossible.

### Notes
- **Checked against cyrius's migration notes for the whole 6.7.x
  section** (6.7.0 → 6.7.18), in samvada's own sources. Nothing
  needs a change. The entries that reach samvada, and why each
  holds:
  - The new cyrlint offset and write-length rules (6.7.11 TL-3,
    6.7.12 TL-21) report 0 warnings. 6.7.18 still prints them as
    `  warn line N:`, so CI's `^\s*warn ` grep still fails on one.
    That was checked with a probe file that trips the new rule; a
    gate that silently stopped matching would have passed too.
  - Bare value-builtin statements are now refused (6.7.16 FE-3,
    6.7.17 FA2-1). samvada's 180 `load8/16/32/64` calls are never
    bare.
  - Include-once now keys on the whole spelling (6.7.15 IT-5,
    6.7.17 FA1-4). The consumer recipe's repeated leaves still
    compile, to a byte-identical object.
  - `cyrius tests` is gone (6.7.12 TL-7) and bare `cyrius bench`
    exits 1 (6.7.9). CI uses `cyrius test` and names its `.bcyr`
    files.
  - DCE changes (6.7.11, 6.7.14, 6.7.18): the release build's
    `CYRIUS_DCE=1` build, tests and bench pass.
  - The `.deps` sidecar derivation is unchanged: 4 leaves.
  - **aarch64 syscall renumbering (6.7.12 DW-1, 6.7.14 PL-6, 6.7.15
    PL-9/10) did not change samvada's calls, but samvada had the
    shape the guide calls fragile.** Its `#ifdef
    CYRIUS_ARCH_AARCH64` pins returned native numbers: `sendto` 206,
    `recvmsg` 212, `clock_gettime` 113. 6.7.18's ELF chain, decoded
    from `src/backend/aarch64/emit.cyr` at the `6.7.18` tag, has no
    row sourced at any of the three, so they passed through. Fixed
    in this release rather than left open (Changed, above).
- **aarch64 under qemu-user: 2 asserts fail in
  `tests/dbus_sys.tcyr`, identically on 6.6.20 and 6.7.18** (65/67
  before the syscall change above, 62/64 after it, which dropped the
  group's three aarch64 number asserts):
  - `EPROTO reported on truncated ancillary data` (got 1)
  - `MSG_CTRUNC closed every descriptor` (11 vs 9)
  
  This is not a migration regression, and CI does not run aarch64.
  The likely cause is qemu-user's ancillary-data emulation, but
  that is unconfirmed: aarch64 hardware is untested. Left open on
  the roadmap.
- **Verified, and what was not.**
  - Every `ci.yml` step passes locally under 6.7.18: lint, fmt,
    vet, distlib (`dist/` in sync), surface, build, ELF, smoke
    (`samvada_version = 1.1.0`), the 7 test targets, the bench, the
    live-bench skip path, the C-shim compile in both modes, the
    consumer-owned `main()` link, the corpus decode, slot offsets,
    the security scan and the docs checks.
  - The CI toolchain-install step, run verbatim with the new pins in
    a throwaway `$HOME` and with `~/.cyrius/bin` off `PATH`,
    installs 6.7.18. The host's own toolchain was checked untouched
    before and after.
  - **The whole of `ci.yml` also passes in an `ubuntu:26.04`
    container** (26.04.1 LTS, gcc 15.2, Python 3.14.4), installer
    included. Both pinned sums verify, apt resolves libsystemd-dev
    259.9 from the 26.04 archive, and the strict-flag shim compile
    passes. Each job ran from a fresh copy of the tree. This is the
    stock Ubuntu image, not GitHub's runner image: `curl`, `git`,
    `gcc`, `python3`, `xxd`, `file` and `gawk` were installed first
    to stand in for what the runner ships (`xxd`, `file` and `gawk`
    are in the 26.04 server image manifest). `release.yml`'s action
    steps (upload, download, publish) cannot run locally; the 1.1.0
    tag push is their first run.
  - **The aarch64 calls, traced.** `dbus_auth`, `dbus_session` and
    `dbus_sys`, built `--aarch64` and run under `qemu-aarch64
    -strace`, before and after the syscall change, reach the same
    calls in the same counts: `sendto` 2 / 20 (with `MSG_NOSIGNAL`),
    `clock_gettime(CLOCK_MONOTONIC, …)` 54, `sendmsg` 5 / 204,
    `recvmsg` 20,034 / 204. No misrouted or unknown syscall appears.
  - **Mutants**, each caught by a behavioural test rather than a
    number pin:
    - `sys_sendto` → `sys_write`: the departed-peer test is killed by
      SIGPIPE.
    - Clock 228 → a native 113 on x86, which is `setreuid`: "the
      monotonic clock works" fails, then the suite hangs into the
      timeout (exit 124).
    - `sys_recvmsg` → `sys_read`: the fd round-trip asserts fail.
  - The native handshake ran against the live system bus from a
    probe built on the 1.1.0 bundle: `samvada_native_init` 0,
    `samvada_pump_signals` 0, `samvada_release` 0, re-init 0. That
    was unseated, and `take_device` was **not** exercised (it takes
    session control). The seated-host path is still the CG lane.
  - The C-shim two-stage recipe compiles and links on 6.7.18
    against libsystemd 262, and was not executed. `readelf -sW`
    shows the eight libc-named symbols still `vis=HIDDEN`.
  - **Downstream**: mabda, on its own 6.7.5 pin, compiles against
    the 1.1.0 bundle under `-D MABDA_LOGIND` (compile-only).
- Benches flat (≤1 ns against a same-day 1.0.2-on-6.6.20
  re-measure). The smoke binary grows 106,904 → 111,032 B, while
  under DCE it moves 20,888 → 20,920 B: the growth is stdlib code
  DCE removes. See `docs/benchmarks.md` Run 8.
- `cyrius distlib` still warns `sys_recvmsg` is undefined on
  x86_64-windows; that is left open on the roadmap.

## [1.0.2] — 2026-10-28

Toolchain patch. Pinned Cyrius bumped `6.6.2` → `6.6.20` and the
stdlib re-vendored under it. No source-logic change: all 585
asserts pass unchanged, and the public surface, the FFI layout
(11 slots / 88 bytes, `kind` at +64) and the C shim are
untouched.

### Changed
- **Toolchain pin** `cyrius.cyml [package].cyrius` bumped
  `6.6.2` → `6.6.20`. CI and release both read this pin.
  `CYRIUS_TARBALL_SUM` in `ci.yml` and `release.yml` moved with
  it, to `38814a81…d04d265e` — computed from the downloaded
  `cyrius-6.6.20-x86_64-linux.tar.gz` and matched against the
  release's own `.sha256`. The installer-script pin is unchanged.
- **Stdlib re-vendored** — `lib/` wiped and re-resolved with
  `cyrius deps`; all 26 files are byte-identical to 6.6.20's
  stdlib. This picks up 6.6.5's aarch64 peer fix
  (`SYS_UNLINKAT` 35 → 263, so an un-re-vendored `sys_unlink`
  ran `nanosleep`), which the roadmap had listed as a bump-time
  step.
- **`cyrius.lock`** — `cyrius deps` writes one for a stdlib-only
  project from 6.6.9: 26 sha256 rows over `lib/`.
- **`dist/samvada.deps` shrinks from 10 leaves to 4** — `alloc`,
  `syscalls`, `string`, `fnptr`. 6.6.18's `distlib` derives the
  sidecar by compiling the bundle on six targets rather than
  copying `[deps] stdlib`, so the six leaves samvada declares but
  the bundle never calls no longer reach consumers.
  `dist/samvada.cyr` gains the matching compile-verified
  `include` block, so `include "lib/samvada.cyr"` alone compiles
  (2,646 → 2,652 lines). **A consumer that called `fmt`, `io`,
  `vec`, `str`, `assert` or `tagged` without declaring them now
  fails to build** with a hint naming the leaf. mabda declares
  every leaf it uses, so it is unaffected.
- `samvada_version()` packed triple `(1,0,1)` → `(1,0,2)`; the
  version-triple pin in `tests/samvada.tcyr` updated lock-step.

### Fixed
- **`docs/guides/consumer-link.md` described 6.6.2-era CLI
  behaviour.** It said `cyrius build … --emit-object` is silently
  ignored and writes an executable to the `.o` path; from 6.6.5
  it fails with `unknown option '--emit-object'`. Both passages
  updated (roadmap items). It also said the `cycc` recipe's
  include loop "is exactly the contents of `dist/samvada.deps`"
  and that the bundle must come last — neither is true of the
  6.6.20 bundle. Rewritten. Verified on 6.6.20: the documented
  loop, the bundle first, and the bundle alone each compile to a
  relocatable and link with the shim.
  Added *Upgrading from 1.0.1 to 1.0.2*.

### Notes
- **Checked against cyrius's migration notes for 6.6.3 → 6.6.20**,
  in samvada's own sources (`src/`, `tests/`; vendored `lib/`
  excluded). 6.6.20 binds every call to a redefined fn's *last*
  definition: the only duplicate fn is `main`, defined once per
  entry point, and no test includes another entry point. 6.6.20
  refuses `sizeof` / `mulh64` / `fncall0`..`fncall8` as names:
  samvada calls `fncallN` and defines none. 6.6.17's bare
  `cyrius test` still runs `[build].test` and discovers
  `tests/*.tcyr` (7 targets). 6.6.16's `MSG_NOSIGNAL` is what
  samvada's own writer already sends with. No `struct`, `f64` or
  `Result` code, so 6.6.13 and 6.6.16's by-value copy do not
  apply.
- **`cyrius distlib` now warns `sys_recvmsg` is undefined on
  x86_64-windows.** This is the roadmap's 6.6.18 item, now
  reproduced in samvada's own distlib rather than only through
  mabda's. It is a warning: distlib exits 0, and CI's dist gate
  checks freshness, not warnings. Left open on the roadmap.
- **Verified, and what was not.** The full CI gate set is green
  under 6.6.20. Beyond the gates, a probe built from the new
  bundle ran the native handshake against the live system bus:
  `samvada_native_init` 0, `samvada_pump_signals` 0,
  `samvada_release` 0, re-init 0. Unseated, and `take_device`
  was **not** exercised — it takes session control, and the
  only session on hand was the graphical one. So the seated-host
  path the roadmap asks for at a toolchain bump is still unrun;
  it is the CG lane. The C-shim two-stage link was rebuilt
  against libsystemd 262 but not executed, for the same reason.
- Benches flat (≤1 ns against a same-day 1.0.1-on-6.6.2
  re-measure); the smoke binary grows 80,920 → 106,904 B
  (DCE 15,384 → 20,888 B) on unchanged samvada source. See
  `docs/benchmarks.md` Run 7.

## [1.0.1] — 2026-09-09

**The A lane, closed.** 1.0.0 shipped with four of seven audit
dimensions covered and the rest tracked as the A lane. This release
works through them and fixes **ten** defects and makes the frozen API frozen — two of which meant
samvada handed the consumer the *wrong descriptor* or the *wrong
device*, silently, and returned success.

### Fixed
- **A-3 [HIGH] — `take_device` could return someone else's file
  descriptor.** There is one fd queue with two fill sites
  (`dbus_session_call` and `pump_signals`) and one drain site
  (`take_device`), which pops FIFO. logind's `ResumeDevice` **signal
  carries a descriptor**, and signals are never surfaced (ADR-0004),
  so that fd sat at the head of the queue until the next
  `take_device` collected it *by mistake*. Measured:

  ```
  signal fd X inode = 3201875
  reply  fd Y inode = 3201877
  take_fd() inode   = 3201875   <-- the SIGNAL's fd
  ```

  In the flow mabda actually has — take DRM device A, VT-switch away
  and back, pump, then take input device B — the compositor is handed
  A's DRM descriptor instead of B's evdev one. Fixed using what the
  wire format already specifies: a message declares its own
  descriptor count in `UNIX_FDS`, and `SCM_RIGHTS` fds arrive in
  stream order, so discarding a message discards exactly that many
  from the head. Same class as AUDIT-4.
- **A-5 [HIGH] — an out-of-range device number was silently
  truncated.** The C shim gates both device calls on
  `devnum_ok(v) == (v >= 0 && v <= UINT32_MAX)` *before* the 64→32
  narrowing (0.5.1, audit MED-2). CLAUDE.md says a `PURE_CYRIUS`
  backend must re-supply that check; at the N6 cutover it did not,
  checking only `v < 0`. `_dbm_u32` writes the low four bytes, so a
  major of `2^32 + 226` went on the wire as **226** — a different,
  valid device — and returned success where the shim returns
  `-EINVAL` without touching the bus. The differential harness
  compares error codes for in-range values only, which is why it
  never noticed.
- **A-6 [MEDIUM] — a null session path segfaulted.** All four native
  fns that take one (`take_device`, `release_device`, `take_control`,
  `release_control`) reached `strlen(sess)` on a null pointer.
  Measured `exit=139`. The public path survives only because
  `samvada_init` happens to allocate `_samvada_sess` as a zeroed
  buffer — luck, not design, and these ship in `dist/samvada.cyr`
  where callers we do not control reach them. **Fixed in two passes,
  honestly recorded**: the first covered only the two device fns and
  `take_control(0, 0)` went on crashing. All four now share one
  predicate so it cannot be half-applied again.
- **A-1 [MEDIUM] — the 60 Hz pump leaked memory forever.** `alloc()`
  is a bump allocator that never frees, and the consumer is a
  compositor that pumps for days. Measured on the **idle** path,
  where nothing is even read:

  | | before | after |
  |---|---|---|
  | per idle pump | 8 bytes | **0** |
  | per day at 60 Hz | ~41 MB | **0** |

  Also removed a per-*message* allocation in the reply loop and the
  fresh 88-byte FFI table `samvada_native_init` allocated on every
  call — `public-api.md` documents init-after-release as the
  supported recovery path, so that was a permanent leak on a path
  consumers are told to use (measured 744 B/cycle).

- **A-5 [HIGH] — the marshaller had no bounds at all.** Every writer
  advanced the cursor without checking `dbus_marshal_cap()`, and a
  caller-supplied length reached `_dbm_bytes` unvalidated. A
  **negative** length walked the cursor backwards out of the buffer's
  start; an **oversized** one wrote past its end, after which
  `finish()` reported the oversized total and `dbus_session_call`
  would have handed that to `write_all` — putting adjacent heap on
  the wire. `field_str` and `body_str` are exported in
  `dist/samvada.cyr`, so the length is not necessarily samvada's own.
  The marshaller now **poisons** rather than truncating (a message
  that did not fit must never go out as a shorter, still-parseable
  one) and the call path refuses to transmit a poisoned buffer.
- **A-5 [MEDIUM] — the AUDIT-1..3 bounds check was fail-OPEN.** Every
  guard added in 1.0.0 was written `if (_dbu_limit > 0)`, `_dbu_limit`
  defaults to 0, and `set_limit` accepted 0 or negative without
  complaint — so the decoder's **default state had no bounds at
  all**, and a wire-supplied `0xFFFFFFF0` string length was handed
  straight back to the caller. That is AUDIT-1 verbatim, re-openable
  by any path that forgot to declare the extent. Now fail-closed: an
  undeclared extent means everything is malformed, and `set_limit`
  rejects a nonsensical one. *A bounds check whose default is "no
  bounds" is not a bounds check.*
- **A-5 [LOW] — a large timeout silently disarmed the deadline.**
  The per-call deadline is armed as `t0 + timeout` and gated on
  `deadline > 0`, so a large enough budget wrapped the sum negative
  and switched the guard **off** rather than firing it. Capped at 24
  hours. *A bound its own argument can turn off is not a bound.*

### Security
- **A-2 [HIGH] — the toolchain that builds and releases samvada was
  never signature-verified on CI.** The installer *script* was pinned
  to a commit and checksummed (0.5.1, audit MED-9), but the
  **toolchain tarball it downloads was not** — and the comment
  conflated the two. `install.sh`'s Ed25519 check needs a
  pre-existing trusted `cyrsign`; a clean runner has none, so
  `_verify_signature()` returns 2 and **skips before it even fetches
  the signature**. Integrity reduced to a `.sha256` sidecar served
  from the same origin as the tarball — same host, same compromise.
  Both workflows now fetch the tarball and verify it against
  `CYRIUS_TARBALL_SUM`, pinned in this repo, before handing it to the
  installer's offline hook. A version bump without a sum bump now
  fails loudly, which is the point.
- **A-2 [HIGH] — every GitHub Action was pinned by mutable tag**,
  including third-party `softprops/action-gh-release@v2` running in
  the **only job holding `contents: write`**. A repointed upstream
  tag would execute attacker code with a token that can rewrite the
  repo, its tags and its releases — the `tj-actions/changed-files`
  pattern. All nine `uses:` refs are now pinned by 40-char commit
  SHA, with `.github/dependabot.yml` added so they age deliberately
  instead of rotting.

### Changed
- `dbus_auth`'s `drain_lines` doc comment claimed `no_fds` was among
  its returns. It is not — `dbus_auth_no_fds()` is defined and never
  produced by any path, because a server refusing fd passing answers
  `ERROR`. The constant is retained (its numbering is pinned by
  tests) but is dead, and the comment no longer claims otherwise. The
  property that matters is now pinned: `drain_lines` can only return
  `ok` by having **seen** `AGREE_UNIX_FD`, so it cannot silently
  downgrade to a bus samvada cannot use.
- `dbus_session_set_timeout_ms`'s docstring claimed it was "not
  reachable from the public API". **That was false** and is
  corrected in place rather than quietly dropped — see *Known
  limitations*.

### Added
- 68 new assertions (**585 total**, from 517), every repair
  mutation-tested. Two mutation results are worth recording because
  they differ in kind: removing the fd-ownership guard *fails* its
  pin, while removing the wall-clock deadline does not fail the suite
  — it **hangs** it (exit 124). When mutation-testing blocking I/O,
  run under `timeout` and treat exit 124 as a positive result.
- **`tools/surface_check.py` + `tools/public_surface.txt`, wired into
  CI** — the public API surface is now frozen **mechanically**. Two
  CLAUDE.md invariants were enforced by review only until now:
  *"public API frozen"* and *"do not expose FFI types in public
  function signatures"*. The A-6 audit proved both were unenforced by
  adding a public fn that returns the raw FFI fn-table and another
  that accepts one — lint, fmt, vet, distlib, build, smoke, the slot
  cross-check and every test assert passed. **Review is what AUDIT-4
  survived.**

  The gate diffs `dist/samvada.cyr` — the bundle a `[deps.samvada]`
  consumer actually links, not `src/` — against a checked-in manifest,
  and runs immediately after the distlib freshness check so it is
  never reading a stale bundle. Mutation-verified before wiring: a new
  export, a re-signed export, a removed export, and a `clean` fn that
  gains a fn-table parameter each exit 1; the pristine bundle exits 0.
  Adding or re-signing a public fn now requires editing the manifest.
- A hostile-input pass over the SASL reader (unterminated lines, an
  8000-byte line with no CRLF, binary garbage, `REJECTED`, `ERROR`,
  a line split across reads). No defect found; the bounds hold.

### Known limitations — unchanged, now stated
- **`dist/samvada.cyr` exports 198 functions against a documented
  public surface of eight.** `@public` and `@internal` are comments
  with no mechanical meaning, so every internal is consumer-reachable
  — the premise AUDIT-1 already rested on. Cyrius has no visibility
  mechanism; the honest contract is now in `public-api.md` rather
  than implied.
- **`release_device`'s control accounting is a bare counter.**
  Reaching zero issues `ReleaseControl`, which makes logind revoke
  every device still held. samvada's counter is kept honest only by
  logind answering `DEVICE_NOT_TAKEN` for a device it never gave out
  — a property of the peer that samvada does not verify. Not changed
  in a patch release; recorded in `SECURITY.md`.
- **The consumer fetch path is authenticated only by the lock.**
  `[deps.samvada]` fetches `dist/samvada.cyr` from a git clone of the
  tag; samvada's tags are lightweight and unsigned. With
  `cyrius.lock` present a repointed tag is refused (commit-pin
  mismatch, verified); on a **first** resolve or a version bump there
  is nothing to check against.
- **A-4 is PARTIAL and A-1 is not fully closed** — see the roadmap.

## [1.0.0] — 2026-09-09

**Native dbus in Cyrius.** samvada speaks dbus over a raw unix
socket with no libsystemd, no C shim and no `pkg-config`. The road
[ADR-0003](docs/adr/0003-native-cyrius-dbus.md) set out at 0.5.1 is
complete: N0 through N7, seven milestones, ~1000 lines of Cyrius
replacing a C dependency at every consumer's edge.

`samvada_version()` → `(1,0,0)`.

### Added
- [`docs/audit/2026-09-09-native-audit.md`](docs/audit/2026-09-09-native-audit.md)
  — the pre-1.0 security audit of the native marshaller.
- **The A lane** in
  [`docs/development/roadmap.md`](docs/development/roadmap.md) —
  A-1 through A-6, the audit dimensions 1.0.0 did **not** cover,
  each with exit criteria that demand evidence rather than review.
  The audit planned seven dimensions and covered four; the
  remainder now has an owner instead of living in that document's
  closing paragraph. Highest value is **A-1, resource exhaustion**,
  the one dimension where samvada has no evidence at all and
  `alloc()` never frees inside a process that pumps at 60 Hz.
  Nothing in the lane blocks a tag — it gates the *claim* that
  samvada is audited-hardened, which 1.0.0 does not make. The
  roadmap now runs **three** lanes, not two.
- Benchmark rows filled: native handshake **167 µs** vs libsystemd
  **494 µs**; `pump_signals` **2138 ns** idle. The `TakeDevice`
  round-trip row stays empty and says why.

### Fixed
- **AUDIT-4 (HIGH, functional) — the reply path could not receive a
  file descriptor at all.** `dbus_session_call` read replies with
  plain `sys_read`; on an `AF_UNIX` socket the kernel delivers a
  message's bytes and **discards its `SCM_RIGHTS` payload** unless
  the reader uses `recvmsg` with a control buffer. The reply framed
  and parsed correctly, its header still said `UNIX_FDS = 1`, its
  body still held a valid index — and the descriptor was gone.
  `take_device` could therefore only ever return `-EBADF`, or an
  unrelated fd left over from an earlier `pump_signals`. **Handing
  a DRM-master fd to a compositor is samvada's headline 1.0
  capability, and it did not work.**

  Measured end to end on the live bus via `Inhibit` (an fd-bearing
  logind reply that needs no seated session):
  `frame_take_fd()` **-1 → 4**.

  It survived five releases, the hand audit, the differential
  harness and 400-plus passing tests because an unseated host
  answers `TakeDevice` with `AccessDenied` and **an ERROR reply
  carries no fd** — so the fd branch was never once executed.
  `pump_signals` had always used `recvmsg` correctly; only the
  request/reply path did not, and that is the path descriptors
  arrive on.

  Fixed by reading through `dbus_sys_recv_fd_flags` and queueing the
  descriptor. The SASL reader keeps `sys_read` — no fds cross during
  authentication. Pinned by `test_reply_fd_survives_the_call_path`
  (mutation-tested: restoring `sys_read` fails it).

### Security
**Reply provenance — samvada now checks, instead of trusting the
bus to.** Two guards added to `dbus_session_call`, both of which
**exceed** the synchronous `sd_bus_call` path they replace (it
checked neither):
- **`DESTINATION` must be us.** `open_system_bus` now retains the
  unique name the bus assigns in the `Hello` reply body — which
  samvada previously read and discarded — and a matching reply is
  accepted only if its `DESTINATION` equals it. Mirrors sd-bus's
  async guard (`sd-bus.c:2790`). Deliberately permissive when the
  field is **absent**, exactly as sd-bus is, and that is
  load-bearing rather than lax: the `Hello` reply is matched before
  the bus has told us our own name. Making it strict does not fail
  the connect path, it **deadlocks** it.
- **Send-time watermark.** Bytes already pending when the request
  is written cannot be a reply to it — no peer answers before it
  receives. Mirrors sd-bus's `i = bus->rqueue_size`
  (`sd-bus.c:2448`) and closes the pre-plant window that sequential
  serials would otherwise leave open. A byte *count*, not an offset,
  because `maybe_compact()` slides the buffer.

**Wall-clock timeouts — samvada previously had none at all.** The
socket is blocking, nothing called `setsockopt`, and the reply
loop's `64 spins` counts *messages*, not seconds; a bus that
accepted a request and then said nothing hung the caller
indefinitely. Two bounds now, because one is insufficient:
- **`SO_RCVTIMEO` armed at connect** — so it covers the SASL
  handshake too — set to **25 s**, matching `DBUS_DEFAULT_TIMEOUT`
  and sd-bus's `BUS_DEFAULT_TIMEOUT`. Its `-EAGAIN` is translated to
  `-ETIMEDOUT`, not surfaced raw, which would reach a consumer as a
  nonsensical "try again" on a blocking API.
- **A per-call `CLOCK_MONOTONIC` deadline** — `SO_RCVTIMEO` bounds a
  single receive but not the *call*: a peer dribbling one byte per
  read satisfies every individual timeout while the call runs
  unbounded. Monotonic specifically, so no NTP step or suspend can
  extend or prematurely fire it. A clock failure disables the
  deadline rather than failing the call.

Constants measured on the host, not copied from headers
(`SO_RCVTIMEO=20`, `timeval` 16 bytes with `tv_usec` at +8,
`clock_gettime` 228/x86_64, 113/aarch64). Verified live:
`getsockopt` on the real bus fd reports 25 s.

**No `SENDER` check, deliberately.** The intuitive guard — require
`SENDER == org.freedesktop.login1` — would reject **every genuine
reply**: the broker rewrites `SENDER` to the sender's *unique* id,
so real logind replies arrive as `:1.5`. Confirmed against all four
captured logind replies in `tests/fixtures/dbus/`. Pinning logind's
unique id instead was rejected because a logind restart would
strand a long-lived consumer with a stale pin.

Live-verified end to end (timeout armed at 25 s, unique name
learned, `GetSessionByPID` accepted, `Inhibit` fd intact) and
mutation-tested. The mutation results differ instructively: removing
the `-EAGAIN` translation *fails* its pin (`got -11, expected
-110`), while removing the deadline does not fail the suite — it
**hangs** it (exit 124). The hang is the finding.

Three further defects found and fixed, all the same class — **the
unmarshaller trusted wire-supplied lengths without checking them
against the bytes present**:
- **AUDIT-1 (HIGH)** — a string field claiming `0xFFFFFFF0` bytes
  had that length returned to the caller with a pointer into the
  message. Measured: `str_at returned len=4294967280`.
- **AUDIT-2 (MEDIUM)** — `find_field` walked to `16 + fields_len`
  from the header; a 48-byte message claiming `fields_len = 65535`
  read ~65 KB past the end.
- **AUDIT-3 (HIGH)** — the body cursor took its end from `body_len`
  alone. Measured: `remaining = 16777215` in a 32-byte message,
  with `next_u32()` reading beyond it under attacker control.

None was reachable through samvada's own paths — the framer only
yields a message once `avail >= total`. They are filed at these
severities anyway because *"unreachable because the caller happens
to validate first"* is the exact shape of 0.5.1's two CRITICALs,
and this module ships in the consumer bundle where callers we do
not control can reach it. The one internal caller that touches
attacker-influenced data survived by luck, not design.

Fixed by making the message extent explicit and enforced in the
module (`dbus_unmarshal_set_limit`) rather than assumed of the
caller. Pinned by regression tests.

### Notes — read these before treating 1.0.0 as hardened
- **The first multi-agent audit FAILED; the reply-forgery re-run
  succeeded.** All eight agents of the original sweep terminated on
  a session limit with zero findings, so that pass was performed by
  hand instead and covered **three of seven planned dimensions**.
  The question it named as most valuable — reply forgery — was then
  re-run as a three-lane workflow with an adversarial adjudicator,
  and **that is where AUDIT-4 was found**. **Resource exhaustion and
  build/supply-chain remain NOT audited**, and the audit document
  lists them as outstanding rather than omitting them.
- **Reply forgery: audited, answer is no.** A hostile peer on the
  system bus **cannot** forge a reply samvada accepts. Verified
  structurally in dbus-broker's source and live as uid 1000 with the
  attacker given the victim's exact unique name, the correct serial
  and a spoofed `SENDER` — forged `METHOD_RETURN` and `ERROR` were
  both delivered zero times. **Severity LOW; it does not gate this
  release.**

  Two honest caveats. First, **the protection is the bus's, not
  samvada's**: samvada matches on `REPLY_SERIAL` alone and checks
  neither `SENDER` nor `DESTINATION`, so on a permissive or
  non-tracking bus — or against an attacker interposed on the
  socket — a forged reply is accepted unconditionally. A relay that
  rewrote a reply in flight made the real binary return
  `/org/freedesktop/PWNED1/session/_99`. Second, **this is not a
  regression from libsystemd**: `sd_bus_call` checks neither field
  either, so "we match sd-bus" is true here and worth nothing. Any
  real fix must exceed it — **and both were implemented before this
  tag** (see *Security* above). The bus remains the primary defence,
  but it is no longer the only one.

  Predictable serials turned out to be **irrelevant** — the broker
  rejects on sender identity, not serial secrecy — so serial
  randomisation is explicitly not the fix.
- **samvada's one in-code defence was an accident, and is now
  pinned.** The only frame a hostile peer can push to samvada is a
  directed `SIGNAL` carrying a matching `REPLY_SERIAL`; it is
  discarded solely because the reply matcher returns for message
  type 2/3 and nothing else. That guard read as spec-correctness
  (ignore `NameAcquired`), so its anti-forgery value was incidental
  and undocumented. Pinned by
  `test_forged_signal_cannot_impersonate_a_reply`.
- **The C shim is NOT deleted.** N7 planned to delete it; that is
  **deferred to 1.1.0** because the CG lane never cleared — mabda
  has never run the native backend and no seated session exists
  here, so a `TakeDevice` that returns a real descriptor remains
  unverified by anyone. Deleting the shim would remove both the
  fallback and `tools/differential/`, which had just caught a real
  `pump_signals` defect. Consumers lose nothing by waiting:
  `samvada_native_init()` already builds with zero libsystemd.
- **Two v1.0 criteria ship partially met, marked `[~]` in the
  roadmap rather than redefined**: libsystemd is absent from
  consumer builds (✅) but the shim is not deleted (❌); two
  benchmark rows are filled (✅), the `TakeDevice` one is not (❌).
- **Downstream consumer green is OPEN at 1.0.0**, exactly as the CG
  lane's expiry clause anticipated. The native backend is
  **not-yet-consumer-validated** and re-evaluated at 1.1.0.

### The road, for the record
| | |
|---|---|
| N0 (0.6.0) | ADR-0004; found `TakeControl` at init was blanking the console |
| N1 (0.7.0) | `SCM_RIGHTS` fd passing; found a surplus-fd leak |
| N2 (0.7.1) | golden corpus; corrected our own SASL docs |
| N3 (0.8.0) | transport, auth, framing; native SASL against the real bus |
| N4 (0.9.0) | `Hello` byte-identical to libsystemd's, accepted by the bus |
| N5 (0.10.0) | the frozen API on `kind = PURE_CYRIUS` |
| N6 (0.11.0) | cutover; error-code parity verified |
| N7 (1.0.0) | audit, benchmarks, tag |

## [0.11.0] — 2026-09-09

**N6 — cutover.** The native Cyrius dbus backend ships in the
consumer bundle. A consumer can now reach a working dbus client with
**no C shim, no libsystemd and no `pkg-config`** — verified by
building a probe against `dist/samvada.cyr` alone and confirming the
binary has **zero libsystemd references**:

```
samvada_native_init -> 0
take_device(226,1)  -> -13
release             -> 0
```

The C shim stays in tree, still compiling and still passing CI, as
the differential reference. It is deleted at 1.0.0 (N7), not before.

### Added
- **`samvada_native_init()`** — the one new public fn, and the only
  supported way to reach the native backend. It exists because
  CLAUDE.md forbids exposing FFI types in public signatures: without
  it a native consumer would have to write `samvada_ffi_alloc()` +
  `dbus_native_populate(t)` + `samvada_init(t)`, which hands them a
  fn-table pointer. Additive — `samvada_init`'s frozen signature is
  untouched and shim consumers are unaffected.
- **The native modules enter `[lib] modules`.** This *is* the
  cutover. `dist/samvada.cyr` goes 332 → 2008 lines; the exported
  `samvada_*` set goes 26 → 27 (the new entry point), plus the
  `@internal` `dbus_*` layer. The "bundle unchanged" exit criterion
  that governed N1–N5 was scoped to the pre-cutover milestones and
  retires here, as designed.
- **`tools/differential/`** — builds both backends into one process
  and compares every return value. Sequential A/B is forced, not
  chosen: the module-scope state and the `-EBUSY` re-init guard make
  two live backends in one process impossible by construction.

### Fixed
- **Native `pump_signals` never read from the socket.** It drained
  only what was already buffered, so it could never observe anything
  new. Now does a non-blocking `MSG_DONTWAIT` receive first, with
  any `SCM_RIGHTS` descriptor queued rather than dropped.
  `MSG_DONTWAIT` is per-call deliberately: setting `O_NONBLOCK` on
  the socket would make the request/reply path non-blocking too and
  turn every method call into a busy-wait.

### Notes
- **Error-code parity HOLDS**, and it is the contract. `init`,
  `take_device`, `release_device` and `release` return identical
  values from both backends — including `-13` (`AccessDenied`) and
  `-22`, the two a consumer is most likely to branch on.
- **`pump_signals`' event count is NOT a parity target, and the
  differential found out the hard way.** Its first version reported
  **BREACHED** on shim=1 vs native=0. Investigating rather than
  "fixing" showed both backends handle the same `NameAcquired`
  exactly once, at different points: libsystemd drains its own queue
  at pump time, while the native backend consumes it earlier as a
  non-matching message inside `get_session_path`'s reply loop.
  Pinning the count would pin an internal buffering schedule. The
  harness now reports it and excludes it, with the reasoning written
  down so it is not re-litigated.
  This is exactly the failure mode N6 exists to catch — it just
  turned out that the first thing it caught was an over-strict
  test rather than a defect.
- **`dbus_session` gained a real dependency on `dbus_sys`** through
  the pump fix, which surfaced immediately as an undefined-function
  build failure in the session tests. Recorded because it is the
  kind of coupling that is invisible until the module graph is
  exercised.
- **Still not verified**: a `TakeDevice` that returns an actual fd.
  That needs an active seated session, which no host here has. Both
  backends agree on `-13` off a seat, which is as far as this
  environment can go — the CG lane remains open.

## [0.10.0] — 2026-09-09

**N5 — the logind session layer.** samvada's **frozen public API now
runs on a fully native Cyrius backend** against the real bus, with
`kind = PURE_CYRIUS` and zero libsystemd anywhere in the path:

```
samvada_init       -> 0
take_device(226,1) -> -13
release_device     -> -22
release            -> 0
```

`samvada_init -> 0` means connect + SASL + `Hello` +
`GetSessionByPID` + `TakeControl` all succeeded natively. And
`take_device -> -13` is **`AccessDenied`, a device-level error — not
`-22` (`NotInControl`)**, which is precisely the milestone's exit
criterion. `-22` from `release_device` is logind's own
"device not taken", correct since the take failed.

No public API change; the consumer bundle is untouched (26 exported
fns, no native module until N6).

### Added
- **`src/dbus_session.cyr`** — the six logind calls, a serial
  counter, reply correlation by `REPLY_SERIAL`, dbus-error-name to
  errno mapping, and `dbus_native_populate()` which fills the SAME
  FFI table the C shim fills.
- `tests/dbus_session.tcyr` — 45 asserts.

### Notes
- **Written to the C shim's ABI, deliberately.** Every native fn
  matches a frozen `fncallN` shape exactly — **including the
  vestigial leading `bus` argument and the C-style out-pointer
  pairs**, shapes no Cyrius-native design would choose. A mismatch
  is a silent crash through `fncallN`, not a compile error.
  The pin for this is the strongest in the suite: the tests call
  each native fn **directly at its declared arity**, so a lost or
  gained parameter fails the BUILD. Verified by mutation —
  dropping `active_out` from `take_device` now yields
  `error: 'dbus_native_take_device' expects 5 arguments, got 6`.
- **Session selection: DOCUMENT, not validate.** `GetSessionByPID`
  returns the caller's session, which is not necessarily seated —
  on this host it returns a `Seat=""` session while seat0 belongs
  to the display manager, so `TakeDevice` cannot get DRM master
  there regardless. Validating the session's `Seat` would need
  `org.freedesktop.DBus.Properties`, which ADR-0003's scope fence
  defers past 1.0; widening the fence to produce a nicer error
  message is a bad trade. samvada surfaces logind's error verbatim.
- **Session paths are passed through opaquely.** logind returns
  `/org/freedesktop/login1/session/_32`, where `_32` is hex-escaped
  ASCII `'2'`. samvada only ever echoes the path back as a method
  target — never parses or compares it — so no unescaping is
  needed. Anything that starts comparing session ids must implement
  it first.
- **Error-parity is a contract, and it starts here.** The frozen API
  promises sd-bus errno pass-through, so the native backend has to
  reproduce libsystemd's name→errno map or consumers branching on
  magnitudes break. Eight names are mapped; anything unmapped is
  `-EIO` rather than a plausible-looking wrong value. The captured
  `AccessDenied` reply maps to `-13`, matching the live run.
- **An empty-body call carries NO signature field at all.**
  `ReleaseControl` takes no arguments; emitting `SIGNATURE=""` is a
  distinct encoding. Pinned.
- **The serial wrap is a pure fn so it can be tested.** Driving
  `next_serial()` to the u32 ceiling would take four billion calls;
  extracting `dbus_session_wrap_serial()` makes the one branch that
  matters a one-line assertion. Found because the first version of
  that test could not fail.
- **Unsolicited traffic is discarded, not treated as an error.**
  The bus emits `NameAcquired` on the connect path before any match
  rule exists, so a reader that takes the first message as its
  answer gets the signal instead of its reply.

## [0.9.0] — 2026-09-09

**N4 — marshal and unmarshal.** Native Cyrius now speaks dbus end
to end: connect, SASL, build a `Hello` **byte-identical** to
libsystemd's, send it, and decode the bus's reply. No libsystemd in
that path. This also closes N3's deferred exit criterion.

```
SASL ok
Hello is 128 bytes
  msg type 2  serial 4294967295  len 101
  UNIQUE NAME = :1.20566
  msg type 4  serial 4294967295  len 181
```

One read, two messages, the unique name extracted, and the
`0xFFFFFFFF` serial read back POSITIVE. No public API change; the
consumer bundle is untouched (26 exported fns, no native module).

### Added
- **`src/dbus_marshal.cyr`** — header, `(yv)` field array and body
  for `u` / `s` / `o` / `g` / `b` / `h`. Reproduces the captured
  `Hello` **byte for byte, all 128 of them**.
- **`src/dbus_unmarshal.cyr`** — locates header fields BY CODE and
  pops body values through an aligned cursor.
- `tests/dbus_codec.tcyr` — 48 asserts.

### Notes
- **Field order is never assumed.** The corpus shows `[1,3,2,6]` on
  a call, `[5,7,6,8]` on its reply and `[5,6,8,9,7]` on an
  fd-bearing reply — it is an implementation choice, not a spec
  requirement. Fields are located by scanning for their code, and a
  test builds the same message with a deliberately different field
  order to prove extraction is unaffected.
- **The corpus is a regression fixture; the BUS is the correctness
  oracle.** Byte-equality against a golden buffer tests "did you
  reproduce libsystemd's arbitrary ordering". What actually proves
  correctness is that the daemon accepted our 128 bytes and
  answered — which it did.
- **`fields_len` EXCLUDES the trailing pad.** Hello's is 109, and
  the body starts at `align8(16 + 109)` = 128. Encoding the pad
  into the length is the obvious off-by-three.
- **`g` is length-prefixed by ONE byte, not four.** Treating it
  like `s` reads the signature text as a length. Pinned.
- **`b` is a u32 on the wire** — one byte semantically, four
  physically, strictly 0 or 1. The decoder rejects 2; the encoder
  normalises 99 to 1.
- **`h` is an INDEX**, not a descriptor: the fd arrives out of band
  via `SCM_RIGHTS` and is queued by `dbus_frame`. The body carries
  only a u32 into that array.
- **Every header u32 goes through `load32`**, which zero-extends —
  and a test asserts on our OWN encoding that `load64(b + 4)` is
  negative, so the reason the rule exists stays visible. This is
  the opposite of `dbus_sys.cyr`, which sign-extends correctly
  because an `SCM_RIGHTS` payload really is a signed int32 fd.
- A malformed field array (signature length 0) is refused rather
  than walked forever.

## [0.8.0] — 2026-09-09

**N3 — transport, auth and framing.** Native Cyrius code now
authenticates to a real dbus daemon with no libsystemd in the path.
Three new modules, 210 new asserts, and two live defects fixed in
the module N1 shipped. No public API change; the consumer bundle is
untouched (26 exported fns, no native module in it until the N6
cutover).

### Added
- **`src/dbus_frame.cyr`** — splits a byte stream into whole
  messages. Owns THE receive buffer; `dbus_auth` borrows it rather
  than keeping its own, because `alloc()` never frees and a private
  buffer would either copy or lose the server's pipelined residual.
- **`src/dbus_socket.cyr`** — `sockaddr_un` construction for both
  address forms, connect, and a reliable write.
- **`src/dbus_auth.cyr`** — the SASL handshake as a line-oriented
  reader over the shared buffer.
- 210 asserts across `tests/dbus_frame.tcyr` and
  `tests/dbus_auth.tcyr`, all corpus- or socketpair-driven.

### Fixed — two live defects in `src/dbus_sys.cyr` (shipped 0.7.0)
- **`MSG_CTRUNC` leaked every descriptor the kernel had installed.**
  The truncation check returned `-71` *before* parsing, but the
  kernel installs the fds that fit before `recvmsg` returns.
  Measured in C against that exact 24-byte control buffer: sending
  3 fds sets `MSG_CTRUNC` **and** installs **2 descriptors**, both
  of which leaked, per truncated message, unbounded, inside a
  compositor. Now closed before the error returns.
  My first Cyrius probe for this **passed against the leaking
  version** — a lowest-free-fd probe cannot see it, because the
  kernel installs the surviving fds at the lowest free numbers.
  The pin now counts open descriptors, as the C proof did.
- **A 4-byte read past the control buffer.** The surplus-fd walk
  used `load64(ctrl + off)` where `off + 4 <= clen`; for a legal
  2-fd cmsg `clen` is 24 and `off` reaches 20, so it read bytes
  24..27 of a 24-byte allocation. The mask hid the garbage and the
  bump allocator made it harmless; neither made it correct. Now
  `load32`.

### Notes
- **`load32`, never `load64`, for header u32s — and this is the
  opposite of what `dbus_sys.cyr` correctly does.** `load32`
  zero-extends. `load64(p + 4)` on the bus's very first reply
  returns **-4294967283**, because the `0xFFFFFFFF` serial occupies
  the high half of that load; `total` then goes negative, the
  cursor advances backwards and the framer never terminates.
  `dbus_sys.cyr` sign-extends deliberately and correctly — an
  `SCM_RIGHTS` payload is a signed int32 fd — so copying that idiom
  into the header path is the trap. Both behaviours are now pinned
  by tests that assert the *dangerous* form is dangerous.
- **The send path is `sendto` with `MSG_NOSIGNAL`, not
  `sys_write`.** Writing to a departed peer raises `SIGPIPE`, whose
  default disposition kills the process — not survivable for a
  library inside a compositor. `SIG_IGN` was rejected as the
  mechanism: it is process-global *and* inherited across `execve`,
  and samvada does not own mabda's signal policy. Pinned by a test
  that writes to a closed peer, expects `-EPIPE`, and then asserts
  the next line still runs.
  This required hardcoding the syscall number, because **the stdlib
  has no send-side socket call at all** — `sys_recvmsg` and
  `sys_recvfrom` exist, `sys_sendto`/`sys_sendmsg`/`sys_send` do
  not. Pinned with both arches (44 / 206), never a single number.
- **The two `sockaddr_un` forms can produce the same `addrlen`.**
  For a 10-byte name, filesystem gives `2+10+1` and abstract gives
  `2+1+10` — both 13. A test checking only the length would pass
  against a completely wrong address. What differs is the layout:
  abstract puts a NUL at `sun_path[0]` with no terminator. The test
  was written the wrong way first and caught by its own failure.
- **An over-capacity message is drained, not fatal.** D-Bus carries
  the full length in the fixed header, so the exact byte count to
  discard is known before a single body byte is read and the stream
  resynchronises. A bare length-prefix protocol could not do this.
- **Partial-tail handling is proven by drip-feed, not by a
  fixture.** No corpus fixture ends mid-message — that claim was
  made once from a decoder bug and retracted in 0.7.1. So the path
  is proven by feeding the 282-byte two-message buffer one byte at
  a time, and at chunk sizes 3/7/16/100, asserting no state other
  than `need_more` while incomplete.
- **Honest caveat on the write-all loop**: it is required (a torn
  request desynchronises the connection) but is **permanently
  unexercised** at samvada's message sizes, 48–238 bytes against a
  default `SO_SNDBUF` of hundreds of KB. A future closeout must not
  "prove" it with a test that cannot fail.
- **Big-endian framing is synthetic.** All 13 dbus fixtures are
  `'l'`. The `'B'` path is covered only by a hand-built twin of a
  real header, and is labelled as such in the test.

## [0.7.1] — 2026-09-09

**N2 — the golden byte corpus.** Fifteen fixtures of real dbus wire
traffic, captured while the libsystemd C shim still exists, because
the shim is deleted at the v1.0 cutover (roadmap N7) and the
reference implementation goes with it. No source change to the
public API or the bundle; `dist/samvada.cyr` still exports 26 fns.

### Added
- **`tools/dbus_tap.py`** — a transparent AF_UNIX relay. Point any
  client at it with `DBUS_SYSTEM_BUS_ADDRESS` and it dumps both
  directions, preserving chunk boundaries and forwarding
  `SCM_RIGHTS` ancillary data. No C, no libsystemd, no privileges.
- **`tools/dbus_decode.py`** — a message decoder written against
  the D-Bus specification rather than samvada's own
  `dbus-marshalling.md`, deliberately: the corpus exists to *check*
  that document, so a decoder derived from it would agree with its
  errors.
- **`tests/fixtures/dbus/`** — 15 fixtures plus a `MANIFEST.md`
  carrying host, systemd version, date, sha256s, and a REAL /
  SYNTHETIC marker per file.
- **CI gate**: every fixture must decode, exactly one may be
  SYNTHETIC, and the MANIFEST must keep stating its unmet criterion.

### Fixed
- **`dbus-marshalling.md`'s SASL section was wrong.** It documented
  a six-step ping-pong. The captured reality is **one pipelined
  48-byte write** — `\0AUTH EXTERNAL\r\nDATA\r\nNEGOTIATE_UNIX_FD\r\nBEGIN\r\n`
  with an *empty-credential* `DATA` step — answered by **three
  lines in a single 58-byte read**. Both forms are legal, but a
  reader built to the documented one **hangs against a real bus**
  waiting for lines that already arrived. Corrected, with the older
  form retained as the valid alternative it is.

### Notes
- **The synthetic fixture is derived from captured bytes, not from
  prose.** A successful `TakeDevice` reply cannot be captured here
  — it needs an active seated session, and this host has none, so
  the real `AccessDenied` error reply is what got captured. Rather
  than hand-assemble it from our own documentation (which would put
  the same error into the fixture *and* the implementation at
  once), `Manager.Inhibit` was used: it returns `h` with a real
  `SCM_RIGHTS` cmsg and needs no seat. The synthetic is that REAL
  message with `h` -> `hb` and the body extended by the boolean,
  and the two decode identically apart from those fields. It is
  still marked SYNTHETIC.
- **Eight findings the capture established**, each previously an
  assumption. Beyond the SASL correction: one read carries **two
  complete messages** (the very first exchange does — 101 + 181 =
  282 bytes, zero residual), so a one-message-per-read reader
  silently drops the signal; alignment is relative to the start of
  **each message**,
  not the buffer — the decoder got this wrong at first and
  mis-read the second message's header, a bug invisible until a
  multi-message buffer appears; header field order is neither
  ascending nor stable across message kinds (`[1,3,2,6]`,
  `[5,7,6,8]`, `[5,6,8,9,7]` all observed); the bus's own first
  `METHOD_RETURN` carries serial **`0xFFFFFFFF`**, which in a
  language with no unsigned type and a logical `>>` will fire a
  signed-comparison bug on *message one*.
- **Byte stability, measured over two runs.** Client -> bus is
  byte-identical except the pid argument in `GetSessionByPID`
  (2 bytes). So request-side fixtures can be compared directly.
  Reply-side cannot: they carry the connection's unique name and
  bus-assigned serials, which must be masked.
- **One exit criterion is NOT met and says so.** The roadmap asks
  for a second capture on a *different host / systemd version* to
  prove the corpus is not over-fitted. Only one host is available,
  so this is outstanding and recorded in the MANIFEST. Until then
  the corpus is a regression fixture for samvada's own encoder,
  **not** a conformance oracle — the oracle is the bus itself
  (N4).

## [0.7.0] — 2026-09-09

**N1 — SCM_RIGHTS fd passing, proven before any dbus byte exists.**
The first executable module of the native Cyrius backend
([ADR-0003](docs/adr/0003-native-cyrius-dbus.md)). Deliberately
first: proposal 0001 rates fd passing the pivot's only
Low-confidence module, and its fallback is cheap *only* while
nothing is built on top of it.

No public API change, and **no change to the consumer bundle** —
`dist/samvada.cyr` still exports exactly 26 fns and does not
contain `dbus_sys`. The native modules stay out of `[lib] modules`
until the N6 cutover, which is the roadmap's standing exit
criterion for every pre-cutover milestone.

### Added
- **`src/dbus_sys.cyr`** — receives a file descriptor over a unix
  socket via `SCM_RIGHTS`, in pure Cyrius. Two entry points:
  `dbus_sys_recv_fd()` (the `recvmsg` half) and
  `dbus_sys_parse_scm_rights()` (the cmsg-walk half).

  The split is not cosmetic. The kernel validates ancillary data
  before `recvmsg` returns, so a malformed cmsg can never arrive
  through a real socket — every bounds and type guard would have
  shipped **unreachable from any test**. Splitting the pure byte
  transform out makes all of them provable with a hand-built
  buffer, which is the same "most of it needs no dbus" principle
  the later marshaller milestones rest on.
- **`tests/dbus_sys.tcyr`** — 63 asserts, no bus, no logind, no
  hardware. An fd crosses a real `socketpair` and is proven to be
  the *same open file* by `fstat` dev/ino; `FD_CLOEXEC` is asserted
  via `F_GETFD` rather than trusted; every ABI constant is pinned;
  and 200 round trips leave the descriptor table unchanged.

### Fixed (found by writing the tests)
- **A surplus `SCM_RIGHTS` descriptor was silently leaked.**
  `CMSG_SPACE(1 fd)` and `CMSG_SPACE(2 fds)` are **both 24 bytes**
  (`16 + align8(4)` == `16 + align8(8)`), so a two-fd message fits
  a one-fd control buffer *exactly* and arrives with **no
  `MSG_CTRUNC`**. The first draft returned the first descriptor and
  left the second installed in the process's table for its
  lifetime. The parser now walks the remaining `cmsg_len` and
  closes every surplus fd. Pinned by probing `rfd + 1` with `fstat`
  and requiring `-EBADF`.

### Notes
- **Diffed, not derived.** The cmsg layout was taken from working
  in-language implementations —
  `kybernet/src/lib/notify.cyr:182-235` (receive walk with
  `MSG_CTRUNC` and bounds checks),
  `argonaut/src/notify.cyr:176-207`,
  `cyrius-doom/.../client.cyr:206-228` (send side) — then every
  constant was re-confirmed against glibc's own
  `offsetof`/`sizeof`/`CMSG_*` on x86_64. This is why proposal
  0001's Low confidence rating for this module was too pessimistic.
- **The aarch64 trap is real and is avoided.** `cyrius-doom`
  hardcodes `WL_SYS_SENDMSG = 46` with no aarch64 branch. 46 is
  `sendmsg` on x86_64 but **`ftruncate`** on aarch64 (verified:
  `__NR3264_ftruncate = 46` in `asm-generic/unistd.h`), so copying
  it verbatim would not fail loudly there — it would truncate a
  file. samvada arch-selects (`sendmsg` 46/211, `recvmsg` 47/212)
  and pins both numbers in a test.
- **`MSG_CMSG_CLOEXEC` is used on receive**, so the descriptor
  arrives with `FD_CLOEXEC` already set. That is the receive-side
  counterpart of 0.5.1's `F_DUPFD_CLOEXEC` fix (MED-3) — the
  native backend never has the window the C shim had to close by
  hand.
- **Non-reentrant by construction, and stated rather than
  discovered**: the scratch is file-scope because `var buf[N]`
  inside a Cyrius fn is STATIC data, not stack. samvada is
  single-threaded by design.
- Every guard is mutation-proven: removing the type check, the
  level check, either `cmsg_len` bound, the sign-extension,
  `MSG_CMSG_CLOEXEC`, the surplus-fd close, or corrupting
  `CMSG_DATA`'s offset each fails the suite.

## [0.6.0] — 2026-09-09

**N0 — the first milestone of the road to native Cyrius dbus.**
Ratifies [ADR-0004](docs/adr/0004-session-control-lifecycle-and-signal-visibility.md)
and fixes a user-visible console regression that 0.5.1 introduced.
No public signature changes; no new FFI slot, so the table stays at
11 slots / 88 bytes and N1 is unblocked. Tests 131 → 162.

### Fixed
- **`samvada_init()` blanked the console and disabled the keyboard
  on any seated VT session.** 0.5.1 fixed CRIT-1 by calling
  `TakeControl` inside `samvada_init()` — the right call in the
  wrong place. logind's `method_take_control` passes
  `prepare = true`, and that branch runs `session_prepare_vt()`,
  which for any session with `vtnr >= 1` performs:

  ```c
  ioctl(vt, KDSKBMODE, K_OFF);        /* keyboard off   */
  ioctl(vt, KDSETMODE, KD_GRAPHICS);  /* console blanks */
  ioctl(vt, VT_SETMODE, &mode);       /* VT_PROCESS     */
  ```

  So initializing samvada muted the user's console **before any
  device was requested**, and left it muted if the subsequent
  `TakeDevice` failed. The concrete path for the only consumer:
  mabda calls `samvada_shim_init()` at startup, its logind attempt
  can return "unavailable" and fall back to kiosk, and samvada
  stays initialized — console dead for the life of the process.

  **Session control is now scoped to device ownership**:
  `samvada_init()` no longer takes it (it still validates the slot,
  so a pre-0.5.1 backend fails loudly at init);
  `samvada_session_take_device()` acquires it lazily on the first
  take and hands it straight back if that take fails;
  `samvada_session_release_device()` drops it when the **last**
  device is released, so logind's `session_restore_vt()` returns
  the console immediately; `samvada_release()` drops it if held.

  **Why it was not caught in 0.5.1**: `session_prepare_vt()` opens
  with `if (s->vtnr < 1) return 0;`, and every session on the audit
  host is seatless (`vtnr == 0`). The defect could not reproduce in
  the only environment available — the same shape as CRIT-1 itself.

### Added
- [`docs/adr/0004-…`](docs/adr/0004-session-control-lifecycle-and-signal-visibility.md)
  — the N0 decision, in two parts: the control lifecycle above, and
  a ratification that **samvada does not deliver `PauseDevice` /
  `ResumeDevice` in the 0.x line**. That is now a documented
  property rather than the gap the 0.5.1 audit filed as MED-7.
- 31 new asserts (131 → 162), each mutation-proven: reverting any
  part of the control lifecycle fails the suite. Pins cover init
  *not* taking control, lazy acquisition, control returned on a
  failed take, control *kept* when another device is still held,
  and control dropped on last release.

### Changed
- Roadmap N-lane renumbered: 0.5.2 was consumed by the cyrius 6.6.2
  toolchain patch, so N0 ships as **0.6.0** and every later
  milestone shifts up one minor (N1 → 0.7.0 … N6 → 0.11.0).
- `samvada_version()` packed triple `(0,5,2)` → `(0,6,0)`.

### Notes
- **What we accept, stated plainly.** VT switching is not supported
  while a device is held: the consumer is not told the device was
  paused and will draw to a revoked fd until it stops. And
  `ResumeDevice`'s replacement fd is dropped, so after a
  pause/resume cycle the consumer's fd is stale. Supported usage is
  take-hold-release within one session activation.
- **Findings that made deferring signal delivery the right call**,
  all verified against systemd v261 source rather than the man page
  (which is wrong about the timeout):
  `PauseDevice("pause")` — the only type requiring an ack — is
  emitted solely from the no-VT branch of `session_activate()`, so
  a VT seat receives `"force"`, which needs no reply; `struct Seat`
  has no timer at all, and `session_leave_vt()` acknowledges VT
  switches unconditionally, so nothing waits on us; and
  `ResumeDevice` hands back a *new* fd, which means a "notify me"
  contract would be actively misleading without an fd-handoff path.
- **Recorded for whoever revisits this**: the signals are *unicast*
  (`sd_bus_message_set_destination` to the controller's unique
  name), so dbus-broker routes them with **no `AddMatch`** — a
  future implementation needs only a local filter, and can use a
  **C** filter in the shim rather than the Cyrius-fnptr-as-
  `sd_bus_message_handler_t` path that has never executed.

## [0.5.2] — 2026-09-09

Toolchain patch. Pinned Cyrius bumped `6.6.1` → `6.6.2`, which
contains the upstream fix for the symbol-collision defect samvada
filed during the 0.5.1 audit. No source-logic change; 131 tests
pass unchanged.

### Fixed
- **The `objcopy` symbol-localization step is no longer needed.**
  cyrius 6.6.2 fixes the defect samvada filed
  (`cyrius/docs/development/issues/2026-09-09-stdlib-exports-libc-names-with-incompatible-abi.md`,
  credited upstream as *"filed by samvada, reproduced and
  fixed"*). Through 6.6.1 an `object;` build exported `memchr`,
  `strchr`, `strstr`, `strlen`, `memcpy`, `memset`, `atoi` and
  `getenv` as **preemptible** globals, so a linked C library's
  calls rebound to Cyrius's implementations — and the contracts
  differ in both directions (Cyrius's `memchr` returns an offset
  or `-1`; C's returns a pointer or NULL). samvada's process hung
  inside `sd_bus_call_method`.

  **Verified on the pinned toolchain rather than taken from the
  changelog:**

  | | 6.6.1 | 6.6.2 |
  |---|---|---|
  | `readelf -sW` on `memchr` | `bind=GLOBAL vis=DEFAULT` | `bind=GLOBAL vis=HIDDEN` |
  | full consumer link, no `objcopy` | **hangs** | `samvada_init -> 0`, `take_device -> -13` |

  Note the fix is to **visibility**, not binding — `nm` reports
  `T` in both cases, so checking with `nm` alone would suggest
  nothing had changed. Upstream also re-derived the affected
  name list as **11 symbols, not the 8** in samvada's filing.

  `docs/guides/consumer-link.md` and `README.md` drop the step
  from the main recipe; it is retained in the guide, clearly
  scoped, for consumers pinned below 6.6.2.

### Changed
- **Toolchain pin** `cyrius.cyml [package].cyrius` bumped
  `6.6.1` → `6.6.2`. CI and release both read this pin.
- `samvada_version()` packed triple `(0,5,1)` → `(0,5,2)`; the
  version-triple pin in `tests/samvada.tcyr` updated lock-step.
- `dist/samvada.cyr` regenerated under 6.6.2 (332 lines, shape
  unchanged).

### Notes
- 6.6.2's headline repair is to `lib/tagged.cyr` (`tag()` and
  `is_tag()` had been silently redefined at unchanged arity in
  6.6.0). samvada declares `tagged` as a stdlib leaf but calls
  **none** of that API — verified by grep across `src/` and
  `tests/` — so it is a no-op here. `tagged` and `str` remain
  declared-but-unused, which the 0.5.1 audit filed as INFO.
- CI gates, FFI layout (11 slots / 88 bytes, `kind` at +64) and
  the public API are all unchanged. The C shim compiles clean in
  both modes under 6.6.2.

## [0.5.1] — 2026-09-09

**P(-1) hardening + security audit release.** Two CRITICAL, ten
MEDIUM and sixteen LOW findings fixed; the test suite grows
38 → 114 asserts; every repair is mutation-proven. Full report:
[`docs/audit/2026-09-09-audit.md`](docs/audit/2026-09-09-audit.md).

Both CRITICAL findings share one root cause: **no code path in
this repository had ever been executed against a real dbus daemon
or a real consumer link.** Everything was pinned structurally
against a mock table that could not fail in the ways that
mattered. Every gate was green while the product did not work.

### Security
- **CRIT-1 — `samvada_session_take_device()` could never succeed
  in any environment.** logind requires `TakeControl(b)` on the
  session before it will honour `TakeDevice`, bound to the same
  bus connection. samvada 0.2.0 through 0.5.0 never sent it, so
  every call returned `org.freedesktop.login1.NotInControl`.
  Reproduced live against `systemd-logind`: without `TakeControl`,
  *"You are not in control of this session"*; with it, the call
  advances past the control check. Two slots are appended after
  `kind` per ADR-0002 — `take_control` → +72, `release_control`
  → +80, `samvada_ffi_size()` 72 → 88, `kind` unmoved at +64.
  `samvada_init()` now takes control; `samvada_release()` drops
  it. A table whose `take_control` slot is null (a pre-0.5.1
  backend) is rejected with `-38` rather than proceeding into a
  guaranteed failure. **No public signature changed.**
- **MED-3 — the DRM-master fd leaked across `execve`.**
  `sb_take_device` used `dup()`, which **clears** `FD_CLOEXEC`,
  so the delegated master fd survived any `exec` the consumer
  performed and leaked master rights into unrelated children. Now
  `fcntl(fd, F_DUPFD_CLOEXEC, 0)`.
- **MED-5 — unbounded signal drain.** `sb_pump_signals` looped
  until the queue emptied; one call measured captive for **0.77 s**
  under an unprivileged local flood. Capped at 256 events per
  call. The frozen zero-argument signature forbids a parameter, so
  the cap lives in the C wrapper; residue drains on the next tick.
- **MED-9 — CI supply chain.** The toolchain installer was piped
  from a mutable branch into `sh`, in a job that had already run
  `actions/checkout` with `persist-credentials` — so the job's
  `GITHUB_TOKEN` sat on disk, readable, while upstream code ran
  with `contents: write`. Now: pinned commit + `sha256sum -c`;
  `contents: read` by default with write granted only to the
  publishing job; `persist-credentials: false` on every checkout.
- **MED-10 — the security scan could not fire.** It grepped for
  `sys_system` (which does not exist in the Cyrius stdlib) and two
  numeric literals the codebase never writes, while `sys_execve`,
  `sys_fork` and `syscall(SYS_EXECVE, …)` all passed unflagged.
  Proof-of-miss: `sys_execve("/usr/bin/id", …)` added to
  `src/main.cyr` passed **every** gate. Now matches symbol names,
  `SYS_*` constants and a widened numeric set under `grep -E`.
- **MED-11 — the C shim was scanned by nothing.** The scan covered
  `src/` only. `deps/samvada_main.c` — a released artifact, the
  only code touching raw pointers and fds — was excluded. Scope
  widened to `src/ tests/ deps/`, with C spawn patterns added.
- **MED-2 — `major`/`minor` were silently truncated** 64→32 with
  no range check at any layer, while `SECURITY.md` claimed they
  were "validated at C boundary". `devnum_ok()` now makes that
  claim true.
- **LOW-1**, open since 2026-05-01: `sb_get_session_path` now
  checks `path == NULL` after a successful read.
- **LOW-5** (was LOW-2), open since 2026-05-01:
  `samvada_release()` now zeroes both scratch buffers. **New
  angle**: `_samvada_outs` holds a raw `sd_bus *` that is
  *dangling* after `close_bus` — not merely "an fd index" as
  originally characterised.
- **LOW-4/LOW-7**: bounds check on `out_buf`/`out_buf_len` before
  the `(size_t)` cast a negative length would defeat;
  `sb_unsubscribe` rejects `slot_ <= 0` so a caller who skipped an
  error check cannot turn an errno into a wild pointer.

### Breaking
- **The C shim no longer defines `main()` by default.**

  `deps/samvada_main.c` defined `int main()` unconditionally.
  Every real consumer already owns `main()` — mabda's
  `deps/wgpu_main.c:435` does — so linking both gave
  `multiple definition of 'main'`. **The documented two-stage
  build could never have worked** (audit CRIT-2). samvada's own CI
  missed it because the shim link test used stub objects that
  deliberately omit `main()` — the one shape no real consumer has.

  **Migration.** Call `samvada_shim_init()` once from your own
  `main()`:

  ```c
  extern void _cyrius_init(void);
  extern long alloc_init(void);
  extern long samvada_shim_init(void);

  int main(void) {
      _cyrius_init();
      alloc_init();
      long rc = samvada_shim_init();   /* 0, or a negative sd-bus errno */
      if (rc < 0) { /* handle */ }
      /* ... your program ... */
  }
  ```

  For a standalone probe binary instead, compile the shim with
  `-DSAMVADA_STANDALONE_MAIN` and it supplies `main()` as before.
  Nothing else changes: the Cyrius public API is untouched and
  consumer `.cyr` code needs no edit. Pre-1.0, taking the clean
  shape beats carrying an unusable one into 1.0.

  **Two further reasons the old recipe could not work**, found
  while verifying the fix end to end — both now documented with
  executed commands in
  [`consumer-link.md`](docs/guides/consumer-link.md):
  - **`cyrius build … --emit-object` does not exist** (`error:
    unknown flag`). `cyrius build` emits a finished executable,
    not a relocatable. A linkable object needs the `object;`
    directive piped through `cycc` — so the documented recipe
    could not produce the object it then told you to link.
  - **`objcopy -L` symbol localization was never documented and
    is mandatory.** A Cyrius object exports its own `memcpy`,
    `memset`, `strlen`, `strchr`, `strstr`, `memchr` and `atoi`
    as global symbols; without localizing them, *libsystemd's*
    calls bind to Cyrius's. Measured on an otherwise-identical
    build: `samvada_shim_init()` returns **`-107`** without the
    `objcopy` step and **`0`** with it. The build succeeds either
    way and nothing in the failure points at symbol interposition.
  - **The pinned tag did not exist** (`tag = "v0.2.0"`; every
    samvada tag is unprefixed) and **`lib/samvada/deps/samvada_main.c`
    is not a path on any machine** — `cyrius deps` copies only the
    `modules` list into `lib/`, and the full checkout is cached at
    `~/.cyrius/deps/samvada/<tag>/`.
- **The fn-table is now `static`.** It was a stack local in
  `main()`. samvada *borrows* the pointer — `_samvada_slot()`
  re-reads `load64(table + off)` on every dispatch, it never
  copies — so under a library-style entry the frame would pop
  while the pointer stayed live. The comment justifying the stack
  table claimed `samvada_main()` "never returns until the process
  exits"; it returns immediately. Both that comment and a second
  one claiming the table "lives in C static memory" were wrong and
  are corrected; the borrow contract is now stated in
  `public-api.md`.

### Fixed
- **MED-4 — `samvada_session_release_device` returned `1`, not
  `0`, on success.** `sd_bus_call_method` returns a positive value
  on success and it was passed straight through, contradicting the
  documented `0 | -err` contract in four places. Normalised in
  both the C wrapper and the Cyrius fn.
- **MED-6 — `samvada_init` accepted any non-zero `kind`**, so a
  wrongly-shaped table whose +64 word happened to be non-zero was
  dispatched as function pointers instead of rejected. Now
  whitelists `LIBSYSTEMD` / `PURE_CYRIUS`.
- **MED-8 — `samvada_init` did not self-clean on late failure.** A
  failure after the bus opened returned the error but left
  `_samvada_table`/`_samvada_bus` set — leaking the `sd_bus` and
  leaving the public API armed on a half-initialised samvada, with
  the next `samvada_init` hitting `-EBUSY`. It now releases on
  every late-failure path.

### Added
- **A pure-Cyrius mock backend** in `tests/samvada.tcyr`. The
  long-standing claim that `take_device` / `release_device` /
  `pump_signals` could not be tested without hardware was false —
  the fn-table is just function pointers, and a mock exercises the
  whole dispatch path with no bus, no logind and no device.
- New CI gates: a link test reproducing the **real** consumer
  shape (consumer-owned `main()` + shim); a mechanical
  **C-`#define`-vs-Cyrius-slot cross-check** with an assertion
  that `kind` is still at +64 — ADR-0002 and `public-api.md` both
  *claimed* the test pin froze this contract and it never did, it
  only checked the Cyrius side; a **version-triple-vs-`VERSION`**
  check; `dist/samvada.deps` freshness; `CYRIUS_DCE=1` on the
  released binary (declared the CI default in CLAUDE.md, set by no
  workflow).
- [`docs/audit/2026-09-09-audit.md`](docs/audit/2026-09-09-audit.md)
  — the full report, including six findings **refuted** before
  admission.
- [`docs/adr/0003-native-cyrius-dbus.md`](docs/adr/0003-native-cyrius-dbus.md)
  — see below.
- **CI: the C-shim job no longer depends on apt sources samvada does
  not use.** The runner image ships third-party repos (Google
  Chrome, Microsoft prod), and `apt-get update` exits 100 if *any*
  configured source fails — even when it reports "they have been
  ignored" and every package we need resolved fine. A hash-sum
  mismatch in Google's Chrome index (a stale `Packages.gz` against
  a fresh `Release` on their CDN) failed the job on 2026-09-09 for
  a repo samvada never reads. Those sources are now removed before
  `apt-get update`, which also gains `Acquire::Retries=3` and a
  `pkg-config --modversion libsystemd` confirmation. Scoped
  deliberately: the Ubuntu archive is untouched, so a genuine
  failure to fetch `libsystemd-dev` still fails loudly rather than
  being masked with `|| true`.

### Changed
- **`docs/development/roadmap.md` is rewritten as *the road to
  Native DBus in Cyrius*.** ADR-0003 ends the A.1-vs-A.2 deferral
  and adopts native Cyrius dbus as the v1.0 path — partly on the
  merits, and partly because a backend nobody has committed to is
  a backend nobody tests, which is how CRIT-1 survived five
  releases. The roadmap now runs two lanes: an **N lane** (N0–N7)
  buildable with zero consumer involvement and zero special
  hardware, and a quarantined **CG lane** for the
  hardware-gated consumer e2e that never blocks an N milestone.
  All prior commitments are folded in explicitly — M0–M3, the old
  v1.0 checklist, M2's surface wishlist and the 2026-05-01 audit's
  "roadmap items" each land somewhere named, including where the
  disposition is "deferred past 1.0".
- **Test-suite quality, not just quantity.** Vacuous assertions
  removed: `test_init_rejects_null_table` passed with the guard
  deleted, and `"fresh slot is 0"` could not fail because the bump
  allocator hands out untouched pages. `samvada_ffi_set_slot`'s
  null guard was untested while `get_slot`'s was pinned — and
  `set_slot` is the *write*. There was no dispatch-wiring pin, so
  a misroute could return fd 0 (stdin) with the suite green.
  `samvada_main` had no test at all despite its return value
  becoming the process exit code.
- Documentation corrected against the code throughout:
  `SECURITY.md` (supported versions were six releases stale; the
  threat model had a row for a consumer-supplied-pid path that
  does not exist), `public-api.md` (undocumented table-lifetime
  contract, mis-attributed `-EBADF`, an unreachable
  `pump_signals` post-condition, the missing threading contract),
  `consumer-link.md` (rewritten around `samvada_shim_init`),
  `README.md`, and `dbus-marshalling.md` (which omitted the
  session-control handshake entirely — the specification mirrored
  the bug).

### Notes
- **Not fixed, and stated plainly.** Slots 48/56 are populated by
  the shim but dispatched by no Cyrius code, and no public API
  installs a match rule — so `PauseDevice`/`ResumeDevice` are
  **not delivered** and `PauseDeviceComplete` is unwired. Four
  documents claimed otherwise; they now tell the truth. Wiring it
  needs the signal-visibility contract decided first, because the
  frozen API gives `samvada_pump_signals()` a single integer
  return and no callback registration. That is roadmap **N0**.
- **`samvada_release()` invalidates outstanding device fds.**
  logind revokes every device taken via `TakeDevice` when session
  control is released. This was already true via the bus close;
  0.5.1 makes it explicit and documents it.
- **The fix is verified through the complete stack.** A full
  consumer binary — Cyrius object + C shim + consumer-owned
  `main()`, linked against libsystemd — was built and run against
  the live system bus:

  ```
  samvada_init (incl. TakeControl) -> 0
  take_device(226,1)               -> -13
  ```

  `samvada_init` returning **0** means bus open →
  `GetSessionByPID` → `TakeControl` all succeeded. The `-13`
  (`-EACCES`) is the *environment* — that probe ran from a
  `Seat=""` session, which can never own a DRM device — and
  crucially it is **not** `-22`, which is what `NotInControl`
  squashes to and what every pre-0.5.1 build returned.
- **What remains unverified**: whether `TakeControl` is
  *sufficient*, which needs an active **seated** session holding a
  DRM device. The audit host had none. This is the CG-lane gate
  and is now the single most valuable unverified thing in the
  project.

## [0.5.0] — 2026-09-09

Toolchain update release. The pinned Cyrius toolchain moves
from `6.2.6` to `6.6.1` — four minor lines within the 6.x
series, no major-line jump. The full local gate sweep (lint,
fmt --check, vet, distlib, build, C-shim compile-check, test,
bench) passes clean with no source-logic change. Minor bump
(0.4.1 → 0.5.0) rather than a patch: the pin moves four minor
lines and the move is *measurable* — `CYRIUS_DCE=1` eliminates
for the first time (the pass padded rather than eliminated
before cyrius 6.5.72), cutting the release binary 81 %, and
`ffi_alloc` halves. No new protocol surface and no public API
change: the exported symbol set in `dist/samvada.cyr` is
identical to 0.4.1 (26 fns, same names, same signatures, same
error-code contracts). `samvada_version()` packed triple bumps
`(0,5,0)`.

### Changed
- **Toolchain pin** `cyrius.cyml [package].cyrius` bumped
  `6.2.6` → `6.6.1`. CI and release both read this pin; no
  hardcoded version strings in YAML, so no workflow edits were
  needed.
- **Stdlib re-resolved** under 6.6.1 — `lib/` wiped and
  repopulated via `cyrius deps` from the same ten declared
  leaves (`string`, `fmt`, `alloc`, `io`, `vec`, `str`,
  `syscalls`, `assert`, `tagged`, `fnptr`). `[deps].stdlib` is
  unchanged; the vendored module bodies are 6.6.1's. samvada
  uses none of `Result` / `Option` / `Either`, so 6.6.0's
  value-form flip for those types is a no-op here.
- **Continuation-line reformat** — the 6.6.x `cyrfmt` enforces
  a canonical continuation indent (2 spaces per open paren, 4
  also accepted); the pre-6.6 tree wrapped continuations at the
  statement indent. `src/samvada.cyr` (2 call sites) and
  `tests/samvada.tcyr` (4 call sites) reformatted by
  `cyrius fmt`. Whitespace only — no token changed.
- `samvada_version()` packed triple `(0,4,1)` → `(0,5,0)` in
  `src/samvada.cyr`; the version-triple pin in
  `tests/samvada.tcyr` (`test_samvada_version`) updated
  lock-step.
- `dist/samvada.cyr` regenerated under 6.6.1's `cyrius distlib`
  emitter — 269 lines, unchanged shape. The only diffs are the
  version stamp, the `samvada_version()` triple, and the two
  reformatted continuation lines.

### Added
- `dist/samvada.deps` — 6.6.x's `cyrius distlib` emits a dep
  sidecar next to the bundle listing the stdlib leaves the fold
  needs in scope (the same ten from `[deps].stdlib`);
  `cyrius deps` consumes it downstream. **Tracked**, matching
  the sibling repos (yukti ships `dist/yukti.deps`, mabda
  `dist/mabda.deps`) — a `[deps.samvada]` consumer that fetches
  the release tag gets the sidecar with the bundle.

### Performance
- **`CYRIUS_DCE=1` now eliminates.** The dead-code pass NOP-ed
  and padded rather than compacting before cyrius 6.5.72; under
  6.6.1 the release build drops **80,904 B → 15,368 B
  (−81.0 %)** on the standalone smoke binary, with 362
  unreachable fns (63,814 B) removed. The default (non-DCE)
  build is unchanged at 80,904 B. CI's release path already
  sets `CYRIUS_DCE=1`, so this lands with no workflow edit.
- **CPU bench baselines improve on 6.6.1 codegen** (AMD Ryzen 7
  5800H, 1,000,000 iters, three runs — `ffi_alloc` measured
  28 / 28 / 29 ns, the other three identical across all three;
  deltas vs the last recorded row, `0.3.0` under cyrius
  6.0.40):
  `ffi_alloc` **63 ns → 28 ns (−55.6 %)**,
  `ffi_get_slot` **11 ns → 9 ns (−18.2 %)**,
  `init_reject_null` **7 ns → 6 ns**,
  `release_idempotent` **7 ns → 6 ns**.
  The last two are inside this host's documented jitter floor;
  `ffi_alloc` is not — it is a real codegen win on the
  `alloc(72)` + 9-`store64` zero-fill path. Appended to
  [`docs/benchmarks.md`](docs/benchmarks.md) as Run 4.

### Notes
- No source-logic change. 38 tcyr asserts pass (unchanged
  count); the live-bus scaffold still runs as the separate CI
  skip-path smoke and still takes the SKIP path. FFI slot
  offsets (9 slots / 72 bytes, kind pinned at +64) and the v0.x
  stability contract are untouched.
- `docs/benchmarks.md` gained no rows for 0.4.0 or 0.4.1
  despite the every-release cadence in CLAUDE.md. Rather than
  backfill numbers that were never captured, Run 4 states its
  deltas against Run 3 (`0.3.0`) and the gap is recorded in the
  doc.
- **Downstream not re-verified against 0.5.0.** mabda pins
  `[deps.samvada] tag = "0.4.1"` and resolves the bundle from
  the git tag, so a real 0.5.0 downstream build needs the tag
  to exist first. What *was* verified: mabda's smoke build is
  green, and the 0.5.0 bundle's exported symbol set is
  identical to the 0.4.1 bundle mabda vendors — mabda calls
  only `samvada_session_take_device` /
  `samvada_session_release_device`, both unchanged.

## [0.4.1] — 2026-06-14

Toolchain update release. The pinned Cyrius toolchain moves
from `6.0.40` to `6.2.6` — a minor-line bump within the 6.x
series (no major-line jump, no CLI-surface change), which the
full local gate sweep (lint, fmt --check, vet, distlib, build,
C-shim compile-check, test) passes clean against with no
source-logic change. Patch bump (0.4.0 → 0.4.1): toolchain
minor-line move, no new protocol surface and no public API
change — every exported symbol's signature and error-code
contract is unchanged from 0.4.0. `samvada_version()` packed
triple bumps `(0,4,1)`.

### Changed
- **Toolchain pin** `cyrius.cyml [package].cyrius` bumped
  `6.0.40` → `6.2.6`. CI and release both read this pin; no
  hardcoded version strings in YAML, so no workflow edits were
  needed.
- `samvada_version()` packed triple `(0,4,0)` → `(0,4,1)` in
  `src/samvada.cyr`; the version-triple pin in
  `tests/samvada.tcyr` (`test_samvada_version`) updated
  lock-step.
- `dist/samvada.cyr` regenerated under 6.2.6's `cyrius distlib`
  emitter — version stamp + the `samvada_version()` triple are
  the only changes (269 lines, unchanged shape). No API or
  symbol change.

### Notes
- No source-logic change. 38 tcyr asserts pass (unchanged
  count); the live-bus scaffold still runs as the separate CI
  skip-path smoke. FFI slot offsets and the v0.x stability
  contract are untouched.

## [0.4.0] — 2026-06-02

Road-to-v1.0 batch. No public API change — `samvada_version()`
bumps `(0,4,0)` and the consumer-facing surface
(`dist/samvada.cyr`) is byte-for-byte unchanged in shape. The
work advances three v1.0 criteria: a live-bus bench harness
scaffold lands, the public-API-freeze and CHANGELOG-complete
criteria are certified + closed, and the v1.0 pivot is fully
scoped in a proposal.

### Added
- `tests/samvada_live.bcyr` — HW-gated live-bus bench harness
  scaffold for the three v1.0-gate measurements (handshake
  latency, `TakeDevice` round-trip, signal-pump drain cost).
  `samvada_live_bench_run(table)` gates on the FFI backend
  `kind` and probes the bus, then SKIPs (exit 0) on any build
  without a libsystemd-backed table — so it runs on CI as a
  compile + skip-path smoke and is ready for a consumer C-shim
  build to capture real numbers. Not part of the public bundle
  (`[lib]` modules unchanged).
- `docs/proposals/0001-v1-dbus-backend-pivot.md` (+ proposals
  index) — scopes the v1.0 pivot named in ADR-0001 into a
  concrete plan: Path A.1 (pure-Cyrius marshaller) module map,
  ~650–1010 LoC estimate grounded in the wire format
  `dbus-marshalling.md` documents, a test strategy where codec
  round-trips / SASL / `SCM_RIGHTS` are all CI-green over
  `socketpair` (no dbus hardware), a risk register, and a
  1-session de-risking spike. Path A.2 (removal) scoped for
  comparison. The decision stays deferred to mabda v4.0; this
  makes it a short one.
- New CI step — runs the live-bus scaffold as a skip-path smoke
  (asserts the SKIP path holds on CI).

### Fixed
- `docs/architecture/public-api.md` documented the `-EBUSY`
  (`-16`) double-init reject that 0.2.2 actually shipped but the
  page never recorded (the 0.2.2 CHANGELOG claimed it "joins the
  error catalog" but the edit was never applied). Added to the
  `samvada_init` rc table, the error-code catalog, and the
  prose; added the `init rejects double-init without release`
  row to the test-coverage map. Surfaced by the 0.4.0
  public-API-freeze certification audit.

### Changed
- `samvada_version()` packed triple `(0,3,0)` → `(0,4,0)`;
  version-triple pin in `tests/samvada.tcyr` updated lock-step.
- `docs/development/roadmap.md` — two v1.0 criteria closed:
  **Public API frozen** (`[x]`, after the public-api.md audit
  above) and **CHANGELOG complete from v0.1.0 onward** (`[x]`,
  verified every released version parses under both the CI
  docs-gate and the release body extractor). The architectural-
  pivot criterion stays open but now links the scoping proposal.
- `docs/benchmarks.md` — the "harness does not yet exist" note
  replaced; the scaffold (`tests/samvada_live.bcyr`) now exists
  and the consumer-invocation recipe is documented.

### Notes
- No new runtime code on the public path — the live bench fns
  live in `tests/` and never enter `dist/samvada.cyr`, so the
  v0.x stability contract and the FFI slot offsets are
  untouched.
- The live-bus *numbers* (and the signal-pump synthetic flood
  generator) remain the v1.0/M1 gate work — gated on a consumer
  C-shim build with running dbus/logind on real hardware.

## [0.3.0] — 2026-06-02

Toolchain/language update release. The pinned Cyrius toolchain
moves from `5.7.48` to `6.0.40` — a major-line bump (5.7.x →
6.0.x) that the full local gate sweep (lint, fmt --check, vet,
distlib, build, C-shim compile-check, test, bench) passes
clean against with no source-logic change. The minor bump
(0.2.x → 0.3.0) reflects the toolchain major-line jump, not new
protocol surface; M2 ("generalize beyond logind") feature scope
in `docs/development/roadmap.md` stays unscoped pending a second
AGNOS consumer. `samvada_version()` packed triple bumps
`(0,3,0)`. No public API change — every exported symbol's
signature and error-code contract is unchanged from 0.2.2.

### Changed
- **Toolchain pin** `cyrius.cyml [package].cyrius` bumped
  `5.7.48` → `6.0.40`. CI and release both read this pin; no
  hardcoded version strings in YAML, so no workflow edits were
  needed. The 6.0.x codegen produces no measurable regression
  on the dispatch hot path (`ffi_get_slot` flat at 11 ns; see
  `docs/benchmarks.md` Run 3).
- `dist/samvada.cyr` regenerated under 6.0.40's `cyrius distlib`
  emitter, which collapses a duplicate blank line in the
  generated header (269 lines, was 270). Generated artifact
  only — no API or symbol change.
- `samvada_version()` packed triple `(0,2,2)` → `(0,3,0)` in
  `src/samvada.cyr`; the version-triple pin in
  `tests/samvada.tcyr` (`test_samvada_version`) updated
  lock-step.
- `CONTRIBUTING.md` prerequisite note now reads `6.0.40`.
- `docs/benchmarks.md` Run 3 appended (CPU baselines under
  6.0.40: `ffi_alloc` 63 ns, `ffi_get_slot` 11 ns,
  `init_reject_null` 7 ns, `release_idempotent` 7 ns). Deltas
  are within the documented per-iteration jitter floor.
- **CI/release toolchain install modernized** (`ci.yml` +
  `release.yml`). Both workflows now resolve the toolchain via
  the canonical upstream installer
  (`scripts/install.sh | CYRIUS_VERSION=<pin> sh`) instead of a
  manual tarball fetch + flat `cp` into `~/.cyrius/{bin,lib}`.
  The 6.0.x toolchain is version-aware — it resolves the
  `cyrius.cyml` pin against `~/.cyrius/versions/<pin>/lib`, a
  layout the old flat copy never produced, so `cyrius deps`
  would have failed under 6.0.40. The pin remains the single
  source of truth; no version is hardcoded in YAML. Mirrors the
  patra/yukti install pattern.
- **CI fmt gate fixed for 6.0.x** (`ci.yml`). `cyrius fmt`
  changed to file-before-flag (`cyrius fmt <file> --check`) and
  `--check` is now a pure exit-code check that emits nothing to
  stdout. The gate previously diffed that stdout against the
  committed file, which would report drift on every file under
  6.0.x; it now branches on the exit code.

### Notes
- Consumers pinning `[deps.samvada]` need no migration — the
  bundled API surface (`dist/samvada.cyr`) is unchanged in shape
  and the FFI slot offsets are frozen by the slot-offset pin.
- The C shim (`deps/samvada_main.c`) is unchanged and still
  compiles `-Wall -Wextra -Werror` clean against libsystemd 260;
  samvada itself does not link libsystemd, so the toolchain bump
  does not touch the consumer's link step.
- 38 tests pass (unchanged count); the only test edit is the
  version-triple value.

## [0.2.2] — 2026-05-01

P(-1) hardening pass on top of 0.2.1. One HIGH and one MEDIUM
correctness defect fixed, three new docs file the v1.0
preparatory references, audit doc lands the methodology used.
No public API change — `samvada_version()` packed triple bumps
`(0,2,2)` and the new `-EBUSY` (`-16`) return code is an
*addition* to the negative-errno catalog, not a behavior change
on any existing path.

### Added
- `docs/architecture/public-api.md` — canonical map of every
  exported symbol: signature, pre/post-conditions, full
  error-code table per fn, test-coverage map, and the v0.x
  stability contract. Closes one of the six open v1.0 criteria
  in `docs/development/roadmap.md` ("public API frozen — every
  exported symbol documented + tested").
- `docs/sources.md` — consolidated protocol citations [S-1]
  through [S-16]: D-Bus spec, logind interface,
  `sd_bus_*(3)` man pages, `unix(7)` /
  `recvmsg(2)` / `cmsg(3)` / `dup(2)` for fd-passing, DRM
  major number, errno header refs, cyrius `lib/fnptr.cyr` /
  `lib/syscalls_x86_64_linux.cyr`. The v1.0 pure-Cyrius
  marshaller has every reference in one place.
- `docs/benchmarks.md` — perf-history seed. Run 1 captured at
  commit `4c7ada9` against samvada 0.2.1: `ffi_alloc` 56 ns,
  `ffi_get_slot` 9 ns, `init_reject_null` 6 ns,
  `release_idempotent` 6 ns. Method, variance, and graduation
  criteria documented inline; each release appends a column.
  Live-bus rows (handshake latency, `TakeDevice` round-trip,
  signal-pump throughput) are the v1.0 gate work.
- `docs/audit/2026-05-01-hardening-review.md` — internal
  hardening review (NOT the formal v1.0 audit, which
  `SECURITY.md` §"Audit History" gates). Methodology, four
  findings (1 HIGH / 1 MED / 2 LOW), disposition for each, and
  scope notes on what the audit explicitly does *not* cover
  (live-bus behavior, signal callback safety, multi-thread,
  bus-pump DoS).
- `tests/samvada.tcyr` — new `test_init_rejects_double_init`
  group (6 asserts) pinning HIGH-1's fix: re-init without
  release returns `-EBUSY`; release clears the guard.

### Fixed
- **HIGH-1** — `samvada_init` is now double-init safe.
  Previously a second `samvada_init` without an intervening
  `samvada_release` overwrote `_samvada_table` / `_samvada_bus` /
  `_samvada_sess` / `_samvada_outs` without releasing the
  previous values, leaking the dbus connection + scratch bytes
  on every retry. Now: returns `-16` (`-EBUSY`) when
  `_samvada_table != 0`. The legitimate re-init-after-release
  path reuses the already-allocated scratch buffers (they
  survive `samvada_release` per the bump-allocator contract)
  rather than re-allocating, which would leak under any
  allocator that doesn't bump-pack identically.
- **MEDIUM-1** — `sb_take_device` now returns `-EBADF`
  explicitly when the message read succeeded but delivered a
  negative fd, instead of returning `-errno` from a syscall
  that was never made. Also captures `errno` *before*
  `sd_bus_message_unref` / `sd_bus_error_free` so a future
  libsystemd that touches errno on cleanup paths cannot clobber
  the dup-failure code. Reachability is narrow (libsystemd's
  `sd_bus_message_read("hb")` is documented to return `fd >= 0`
  on success), but the C-side defensive contract was wrong.

### Changed
- `CLAUDE.md` work-loop step 2 now points at
  `docs/benchmarks.md` for per-release row appends, replacing
  the placeholder note that history "arrives at the v1.0 gate."

### Notes
- The new `-EBUSY` return code joins the error catalog in
  `docs/architecture/public-api.md`. Consumers that ignored
  unknown negative returns (the documented "branch on `< 0`,
  log, abort" pattern) need no migration. Consumers that
  retried `samvada_init` on failure now hit a deterministic
  reject instead of silently leaking.
- The C-shim recompile passed strict-flag rebuild
  (`-Wall -Wextra -Werror -Wshadow -Wconversion -Wcast-qual
  -Wformat=2`) clean against libsystemd 260; the audit's
  posture check did not require code changes.

## [0.2.1] — 2026-04-30

Polish patch on top of 0.2.0. No public API change — every
addition is internal tooling, docs, or test scaffolding.
samvada_version() bumps `(0,2,1)` so consumer version-gates
can pin the exact tooling generation.

### Added
- `docs/adr/0001-c-shim-then-pivot.md` — formalizes the v0.x
  libsystemd-C-shim choice and the v1.0 retirement plan
  (pure-Cyrius marshaller or removal). Borrowed from vidya's
  `ship_now_swap_backend_later_pattern` field note; mirrors
  mabda's wgpu-native pattern.
- `docs/adr/0002-append-after-kind-ffi-invariant.md` —
  documents why `samvada_slot_kind` sits at offset 64 forever.
  Load-bearing for v0→v1 forward-compat across the C-shim
  retirement.
- `docs/adr/README.md` — index updated with both ADRs.
- `tests/samvada.bcyr` — real bench harness replacing the
  no-op `bench("noop", ...)` stub. Four measurements (CPU-only,
  no dbus): `ffi_alloc` (54 ns avg), `ffi_get_slot` (9 ns avg —
  the dispatch hot path), `init_reject_null` (6 ns avg),
  `release_idempotent` (7 ns avg). Numbers are
  developer-machine baseline; `docs/benchmarks.md` will
  capture proper history once v1.0's bench-history.sh shape
  lands.
- `CONTRIBUTING.md` — dev workflow, local gate sweep, FFI-slot
  addition recipe. Was missing from 0.2.0; the docs CI gate
  now requires it.
- `SECURITY.md` — threat model, supported versions, response
  timeline, banned-pattern policy enforced by CI.

### Changed
- `.github/workflows/ci.yml` — full rewrite to match yukti's
  quality bar. Toolchain step uses `curl -sfLO` (fail-fast on
  404) instead of silent download. Adds lint, fmt-check, vet,
  distlib-freshness, ELF magic, smoke-output regex check,
  bench harness smoke run, C shim compile + link test against
  `libsystemd-dev`, security scan (raw execve / fork /
  sys_system / writes-to-{etc,bin,sbin} / large stack
  buffers), docs check (required files + version-in-CHANGELOG).
  Smoke gate matches `ffi slots = N (N*8 bytes)` as a regex
  with cross-checked arithmetic so adding slots in v0.3+
  doesn't silently break.
- `.github/workflows/release.yml` — full rewrite. Accepts
  both `vX.Y.Z` and `X.Y.Z` tag styles. Gates on CI via
  `workflow_call`. Ships 5 artifacts (src tarball,
  `dist/samvada.cyr` renamed, smoke binary, C shim source,
  SHA256SUMS). Extracts the matching `## [VERSION]` block from
  CHANGELOG.md as the release body. 0.x tags ship as
  prereleases.
- `CLAUDE.md` — rewritten to align with agnosticos's
  `example_claude.md` template. Adds P(-1) scaffold-hardening,
  Closeout Pass, full Cyrius Conventions block (18 language
  gotchas), CI/Release section, Documentation Structure,
  reference `.gitignore`, CHANGELOG format. Volatile state
  delegated to `docs/development/state.md`.
- `.gitignore` — regrouped + commented to match the
  first-party template. Adds `cyrius-*.tar.gz`, `SHA256SUMS`,
  `Thumbs.db`. Explicit note that `dist/` stays tracked.
- `src/samvada.cyr` + `tests/samvada.tcyr` — applied
  `cyrius fmt`; minimum-indent on continuation lines (was
  aligned-with-paren). Behavior unchanged.

### Notes
- The three issues that landed during 0.2.0 work (stale dist
  bundle, missing CONTRIBUTING/SECURITY, fmt drift) are now
  hard CI gates; the original workflow would have caught none
  of them.
- mabda's e2e integration against `0.2.0` is the M1 closeout
  gate — `0.2.1` polish does not move M1's status.
- Bench numbers are developer-machine baseline (single laptop,
  not pinned hardware); CI runs `cyrius bench` as a smoke for
  harness wiring but does not gate on the numbers.

## [0.2.0] — 2026-04-30

### Added
- `src/samvada_ffi.cyr` — FFI fn-table layout (9 slots, 72 bytes,
  kind pinned at offset 64 forever per the append-after-kind
  invariant). Slot offsets exposed as fns to dodge the
  global-init-order silent-zero gotcha.
- `deps/samvada_main.c` — libsystemd C-shim entry point.
  `_cyrius_init` + `alloc_init` preamble, then populates the
  fn-table with `sd_bus_*`-backed wrappers and calls
  `samvada_main(table)`. Compiles clean under
  `cc -Wall -Wextra -Werror` against libsystemd 260. Coverage:
  open_system_bus, get_session_path (login1 GetSessionByPID),
  take_device (TakeDevice + dup'd fd), release_device,
  pump_signals (sd_bus_process loop), close_bus,
  subscribe_pause_resume (sd_bus_match_signal), unsubscribe.
- `src/samvada.cyr` graduated from placeholder to real public
  surface: `samvada_init` / `samvada_session_take_device` /
  `samvada_session_release_device` / `samvada_pump_signals` /
  `samvada_release` / `samvada_main`. All errors are negative
  sd-bus errnos so the C convention passes through unchanged.
- 7 new test groups (32 asserts) in `tests/samvada.tcyr`:
  slot-offset pin (freezes the C-shim contract), backend-kind
  pins, alloc/get/set round-trip, null-safety, init rejection
  paths, release idempotency, v0.2.0 version triple.
- `samvada_version()` bumped 0.1.0 -> 0.2.0 packed triple.

### Notes
- Live `sd_bus` calls are NOT exercised by `cyrius test` — they
  need a running system dbus + logind. CPU coverage is the
  structural contract + null-safety paths. The end-to-end
  validation gate is mabda's
  `_backend_native_surface_configure_logind` once that fills.
- samvada itself does not link libsystemd — the consumer builds
  `deps/samvada_main.c` and links libsystemd. See
  `docs/guides/consumer-link.md` for the build recipe.

## [0.1.0] — 2026-04-30

### Added
- Initial project scaffold via `cyrius init samvada`.
- Project identity + roadmap to v1.0 documented in `README.md`
  + `docs/development/roadmap.md`.
- `src/lib.cyr` include chain stub.
- `src/samvada.cyr` API surface placeholder — `samvada_version()`
  returns the 0.1.0 version triple as a u32 (signals the package
  shape exists; real API lands in v0.2.0).
- `cyrius.cyml` populated with description, repository,
  `${file:VERSION}` substitution, expanded stdlib deps for the
  v0.2.0 implementation work (`tagged` for Result types, `fnptr`
  for the fn-table dispatch pattern).
- `tests/samvada.tcyr` extended with a version-triple round-trip
  assertion so the smoke gate exercises the placeholder fn.

### Notes
- No protocol code, no C shim, no real dbus calls. v0.1.0 is the
  baseline-of-work commit so consumers (mabda v3.0) can already
  reference `[deps.samvada]` against a known package shape.
- Architectural strategy committed in `README.md`: C-shim era
  through v0.x mirroring mabda's wgpu-native pattern; both C-shim
  deps retire together at samvada v1.0 / mabda v4.0.
