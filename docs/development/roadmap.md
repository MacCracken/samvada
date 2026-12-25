# samvada — roadmap

**Where samvada is.** v1.1.3. It speaks dbus natively, in Cyrius,
over a raw unix socket — no libsystemd, no C shim, no
`pkg-config`, nothing for a consumer to link. The native road
(ADR-0003) and the audit lanes behind it are finished; what is left
is below.

**This file is forward-facing.** It says what is *left*. Completed
milestones live in [`CHANGELOG.md`](../../CHANGELOG.md), which is
where the detail belongs; the table below is a one-line index so
nobody has to reconstruct the order. Current state — versions,
test counts, layout, dep gaps — is in [`state.md`](state.md).

---

## Shipped

| | Version | |
|---|---|---|
| M0 — scaffold | 0.1.0 | |
| M1 — libsystemd C shim + logind subset | 0.2.0 | shipped **not correct**; `TakeDevice` could never succeed (audit CRIT-1) |
| P(-1) audit | 0.5.1 | 2 CRITICAL, 10 MEDIUM, 16 LOW |
| N0–N7 — native Cyrius dbus | 0.6.0 → 1.0.0 | signal contract, `SCM_RIGHTS`, byte corpus, transport/auth/framing, codec, session layer, cutover, audit |
| Pre-1.0 audit + reply forgery | 1.0.0 | AUDIT-1..4; forgery closed; provenance check, send-time watermark, wall-clock timeouts |
| A lane — the dimensions 1.0.0 missed | 1.0.1 | ten defects; public surface frozen mechanically |
| Toolchain patch — cyrius 6.6.2 → 6.6.20 | 1.0.2 | no source-logic change; the 6.6.5 / 6.6.6 pin-move checklists worked through and retired |
| Toolchain minor — cyrius 6.6.20 → 6.7.18, CI on Ubuntu 26.04 | 1.1.0 | no native aarch64 syscall numbers left (stdlib names; CI-gated); consumer floor cyrius 6.6.5; every action at its latest major; took the 1.1.0 number the shim retirement had held |
| A lane, closed — A-1, A-2, A-4, A-6 | 1.1.1 | sd-bus error parity; disconnect reported; stray reply fds closed; zero heap per call; 128 MiB cap; private-by-default bundle; reproducible `dist/`; tag signing left to the maintainer |
| P(-1) pass | 1.1.2 | 1 HIGH (a bus peer could choose `TakeDevice`'s descriptor), 5 MEDIUM; descriptors attributed by stream position, reads bounded to one message; deadline-only calls; devices held by number; gates rebuilt on a comment-aware lexer, each with positive controls |
| Toolchain patch — cyrius 6.7.18 → 6.7.24 | 1.1.3 | samvada keeps nothing on the consumer's heap, so an allocation scope or a heap reset no longer breaks it; the EINTR retries tested; three ways past the security scan closed, but for two shapes around `#ifdef` (§ Open); consumer floor cyrius 6.7.22 |

---

## Next: v1.2.0 — retire the C shim

The one deliberately deferred item from N7. `deps/samvada_main.c`
still ships as a fallback and as `tools/differential/`'s reference
backend.

**Its gate has cleared** (§ The seated run below): the native path has
taken a real card on a seated session, which is what the shim was kept
for. Not started. Deleting the shim also removes the differential
harness, which caught a genuine `pump_signals` defect at 0.11.0, so
run the seated check on the release before it: 1.1.3 has had only the
unseated one.

Consumers lose nothing by waiting: `samvada_native_init()` already
gives a zero-libsystemd build today. What 1.2.0 buys is the
tidiness of a native-only tree.

- [ ] `deps/samvada_main.c` deleted; `consumer-link.md` drops the
      two-stage recipe.
- [ ] `tools/differential/` retired or re-pointed (decide which —
      CI never runs it; since 1.1.2 `tools/shim_slot_check.c` gates
      the shim's wrapper *wiring*, and goes with the shim).
- [ ] The `LIBSYSTEMD` backend kind retired from `samvada_init`'s
      backend-kind whitelist, or kept as a reserved value.
      **ADR-0002's append-after-kind invariant holds either way.**
- [ ] `tests/samvada_live.bcyr` re-pointed at the native backend or
      retired: `samvada_live_bench_run` benches only a
      `kind = LIBSYSTEMD` table, so without the shim it can only SKIP.

---

## The seated run

The CG lane ("consumer green"), which gated 1.0.0, then 1.1.0, then
1.2.0, asked for mabda's live-bus test from a seated session and a
`TakeDevice` that returns a real descriptor. Both have happened, from a
text console with the display manager stopped. The test is mabda's
`programs/native_present_logind_e2e.cyr`, built `-D MABDA_LOGIND`,
which uses `samvada_native_init` and no shim. It takes the DRM card
from logind, checks that it holds DRM master, presents 120 frames,
gives the card back, takes it again and presents 30 more.

| Date | samvada | Card | Result |
|---|---|---|---|
| 2026-11-16 | 1.0.1 | NVIDIA (nouveau) | both phases passed |
| 2026-11-17 | 1.1.2 | AMD (amdgpu) and NVIDIA (nouveau) | both phases passed on each |
| 2026-12-07 | 1.1.2 | AMD (amdgpu) | both phases passed, and a refused configure gave the card back |

mabda records them in its CHANGELOG, 4.4.0 and 4.5.3; the samvada
version is what it states there or what it pinned at the time.

What it does not show: an input device taken from logind, a VT switch
while a device is held, or anything about 1.1.3, which has run only
unseated.

---

## Open — samvada's own work

- [ ] **Sign release tags** (the last A-2 item). After the first
  resolve, a consumer's fetch is authenticated only by `cyrius.lock`;
  on a first resolve, only by the release's `SHA256SUMS`, which comes
  from the same host. A signed annotated tag is a second authority and
  needs only the maintainer's key — procedure in `CONTRIBUTING.md`
  § Releasing. Once tags are signed and the key is published,
  `release.yml` refuses an unsigned tag. Turning on GitHub's
  *immutable releases* for the repository is the companion setting.
- [ ] **aarch64 `MSG_CTRUNC` on hardware.** Under `qemu-aarch64` user
  mode the truncation flag never reaches the guest, so five asserts fail
  there, all on this one cause: three in `tests/dbus_sys.tcyr` (the
  truncation is reported; nothing left open; 100 truncations reported)
  and two in `tests/dbus_session.tcyr` (a truncated set is refused; its
  descriptors closed). The bytes and the descriptors that fit do arrive.
  Probably qemu's ancillary-data emulation (1.1.1 saw the same cause in
  two asserts); settle it on real aarch64 hardware before calling the
  truncated-set refusal aarch64-proven.
- [ ] **Two shapes `tools/security_scan.py` misreads.** It reads every
  arm of a conditional region, where the compiler reads only the one it
  takes. 1.1.2's scan missed both as well, and no file in the repo has
  either.
  - A path split by `+` with a conditional directive between its pieces.
    `"/e" +`, then `"zz" +` inside a false `#ifdef`, then `"tc/hostname"`
    compiles to `/etc/hostname` on 6.7.24 and scans clean; so does
    `"/e" +` followed by `"zz"` in the false arm and `"tc/hostname"` in
    the `#else` arm. Repair: make a `+` join that crosses a conditional
    directive a finding.
  - A module-scope `var b[N]` of 8,192 to 65,535 words (64 KB to just
    under 512 KB) after a fn that has a `{` too many when every arm is
    read: both arms of an `#ifdef` / `#else` open the same `if`, or a
    false arm opens one. The scan finds no end to that fn, takes the rest
    of the file for its body and counts the array in bytes. A typed
    `var b: i64[N]` there is counted right. Repair: when the closing
    brace is not found, count what follows as module scope.

  Each repair needs its shape as a control in `--self-test`.

**Standing rule for audit work: every item closes with evidence,
never with "the code was reviewed".** AUDIT-4 survived five releases
and 400-plus passing tests because every test that could have caught
it took the error branch; three of 1.1.1's defects sat next to passing
tests that could not see them. Ask which branch actually executed.

---

## Deferred past 1.0 — the wishlist

All still gated on a **second AGNOS consumer**. One consumer
cannot tell you which generalisation is the right one, and
widening the surface early enlarges exactly what a future pivot
would have to re-implement (ADR-0001 §Neutral).

- `org.freedesktop.DBus.Properties` Get/Set/GetAll.
- `org.freedesktop.DBus.Introspectable`.
- Session bus (per-user, `DBUS_SESSION_BUS_ADDRESS`, abstract
  sockets in `$XDG_RUNTIME_DIR`).
- Generic `dbus_call_method(dst, path, iface, member, …)`.
- Async / non-blocking variants for consumers with their own event
  loops.
- Big-endian decode. The framer is endian-aware; the unmarshaller
  is little-endian only, so a big-endian message is discarded, its
  descriptors with it, and a BE peer's call times out rather than
  misreading. That is *safe* only since 1.1.2: until then such a
  message's descriptors stayed queued for the next `TakeDevice`
  (P1-1). Both target arches are little-endian.
- Thread safety. samvada is single-threaded by design; module
  scope state has no locking and consumers must serialize. The
  connection, the receive buffer and the descriptor queue are all
  single module-scope arrays, so this is a redesign, not a lock.

---

## Out of scope

- **Windows / macOS portability.** dbus is Linux-shape.
- **DBus 1.x → KDBus migration.** KDBus was never merged.

---

## Contingency

The graded kill-ladder that governed the N lane retired with it —
rungs 1–4 named failures that can no longer occur, since the
native backend shipped and reached parity. One rung is still live:

| Evidence | Fallback | What it still buys |
|---|---|---|
| AGNOS standardizes on a different session-management primitive | **A.2 (removal)**, per [ADR-0003](../adr/0003-native-cyrius-dbus.md)'s retained contingency | Surface is 8 fns with 1 consumer — migration is hours |

---

## Decisions in force

- [ADR-0002](../adr/0002-append-after-kind-ffi-invariant.md) — append
  after `kind`; the FFI layout never reorders.
- [ADR-0003](../adr/0003-native-cyrius-dbus.md) — native Cyrius dbus;
  removal (A.2) retained only as the contingency above.
- [ADR-0004](../adr/0004-session-control-lifecycle-and-signal-visibility.md)
  — session control scoped to device ownership; session signals not
  surfaced.
- **A toolchain bump runs the seated-host path as well as the unseated
  one.** Not met at 1.0.2, 1.1.0 or 1.1.3. mabda's test (§ The seated
  run) is how: it needs a text console with the display manager stopped,
  so the maintainer runs it.

The history of how each was reached is in the CHANGELOG and the ADRs.
