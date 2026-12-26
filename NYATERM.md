# NyaTerm fork notes

## Upstream synchronization (2026-12-20, sspi-rs)

Rebased the nyaterm patches onto Devolutions/sspi-rs@9cb5b4fd1952d7072d76ece4fa0ecdbeaf07e924.
The previous tip 805b48a3bbdf093856f528341e2f08462a9d383b is preserved at backup/nyaterm-20261220-805b48a3.

Use stable Picky 7.0.1 in SSPI 0.24, WinSCard and FFI with matching ASN.1
types and the upstream 0.13 Kerberos line. Upstream handles stable RSA.

Linux x86_64, Rust 1.99.1. SSPI and WinSCard library tests passed (696
and 54 respectively) with scard and network_client. Library Clippy and
workspace formatting passed with warnings. No live KDC or reader tested.

## Upstream synchronization (2026-11-25)

- Upstream base: `2cecf7f2da2e6a18cb4c38fe2cba18f7b9eb3dc2` (Devolutions/sspi-rs, master).
- Previous published head: `df7ce588457cad66e6f3d0a46b3e35a86eec281b`.
- Preserved remote backup: `backup/nyaterm-20261125-df7ce588`.

Retain stable RSA/Picky dependencies and upstream KDC certificate checks. Keep the new optional base64 dependency in the FFI crate while preserving Picky rc29.

Linux x86_64, Rust 1.99.1: cargo test -p sspi --lib passed 504 tests; package library Clippy and workspace formatting checks passed. Real KDC and Windows/macOS authentication were not exercised.

## Current upstream sync (2026-11-14)

- Upstream base: `2f447436fe6ff696aab9284bd18ab5f6410de5c1` (`https://github.com/Devolutions/sspi-rs`, `master`).
- Previous published revision: `582bd37e355d710a0888faded5f4f6da4667c3c8`.
- Preserved backup: `backup/nyaterm-20261114`; branch: `nyaterm`.

Retain the ASN.1 minimums and drop the obsolete lock-only patch already superseded upstream. Upgrade Picky to rc29 and RSA/PKCS1 to stable releases so current russh remains on its hardened crypto graph. Adapt winscard key names. Pin Picky and all three ASN.1 crates together in the root patch table; external consumers must carry these same patches. The standalone consumer CI copies this patch table.

Windows, Rust 1.99.1: cargo test -p sspi -p winscard --lib passed (499 SSPI and 14 winscard tests) with the compatible Picky sources. Standalone Git-source check and an external default-features=false consumer with a single stable aes-gcm 0.11 passed. Combined NyaTerm workspace check passed. Real NLA/smartcard endpoints and other operating systems remain untested.

Earlier dated sections below describe historical revisions and validation.


This branch follows upstream SSPI 0.23.1 with a consumer dependency
compatibility patch and fork CI.

- Fork: <https://github.com/nyakang/sspi-rs>
- Upstream: <https://github.com/Devolutions/sspi-rs>
- Base revision: `1cd2febae1efebf5d7337e17ca410bee94ff97df` (fixed upstream target, 2026-11-03)
- Branch: `nyaterm`

NyaTerm's IronRDP fork consumes `sspi = "0.23"` and retains its fallible
`TsRequest::buffer_len` handling. Details of previous releases below are
historical; the 2026-10-13 section records current validation.

## Current upstream sync (2026-11-03)

Use upstream SSPI 0.23.1, picky 7.0.0-rc.27 and picky-krb 0.13.1. Upstream supersedes the older picky-krb minimum; retain picky-asn1-der 0.5.7 and picky-asn1-x509 0.15.5 minimums for existing consumer locks. The lockfile follows the new upstream crypto graph rather than retaining obsolete 0.13.0 entries.

Windows: 451 library tests, package check and workspace fmt check passed. An external default-features=false consumer with stable aes-gcm 0.11 passed check and duplicate-graph inspection. Real NLA servers and macOS/Linux authentication were not exercised.

Previous published revision: `d2b04e63ca9a72f2a70b456186e2472b27f0d45d`. Backup: `backup/nyaterm-20261103`. Older dated validation sections below describe historical baselines.

## Patches

Require non-yanked picky-krb 0.13 and the ASN.1 minimum API versions needed
when resolving an existing consumer lockfile. Preserve upstream GSS validation.

## Not carried here

Three patches were dropped over two rebases:

- `deps: move the picky pin to 7.0.0-rc.26` and
  `deps: use released dalek crates on Apple targets` — upstream's `847304f` did
  the same work, and went further: it dropped the dalek pins outright rather than
  moving them to released versions. Only `pkcs1 = "=0.8.0-rc.4"` remains, which
  the NyaTerm graph already resolves. The same commit removed `crates/dpapi`'s
  `curve25519-dalek "=5.0.0-rc.1"` pin, so `cargo check -p sspi` works at the
  workspace root again.
- `chore: publish 0.21.4's contents under version 0.21.0` — it existed only to
  satisfy an exact dependency in the older IronRDP baseline. Both upstream SSPI
  and NyaTerm's IronRDP fork now use the released 0.22 API.

## Validation

On Windows 11, with the toolchain `rust-toolchain.toml` pins (1.97.1):

```sh
cargo check -p sspi   # clean
```

and, the way NyaTerm actually consumes it — an external package that
path-depends on this checkout alongside a stable `aes-gcm`:

```toml
[dependencies]
sspi = { path = "path/to/sspi-rs", default-features = false }
aes-gcm = "0.11"
```

`cargo check` on that package succeeds and its lock holds one version each of
`aes-gcm` (0.11.x), `picky` (7.0.0-rc.26) and `sspi` (0.22.0), which is the point
of pointing at this branch at all. `.github/workflows/nyaterm.yml` runs exactly
that check.

Windows and macOS helper builds plus a manual NLA test remain part of the
release matrix.

## 2026-10-01 upstream merge

Merged upstream 0.22.1 without conflicts; this fork still carries no library
patch. The update includes Kerberos clock-skew/DER fixes and NTLM sealing-state
preservation. Windows validation: `cargo check -p sspi` and
`cargo test -p sspi --lib` (282 passed). The external consumer with a stable
`aes-gcm = "0.11"` passed `cargo check`; its lockfile contains exactly one
`aes-gcm` (0.11.1), `picky` (7.0.0-rc.26), and `sspi` (0.22.1). Upstream emits
two existing unreachable-public-item warnings in `src/secret.rs`.

## 2026-10-13 upstream rebase

Upstream `master` is fixed at `d87a57a7042cbefd1f794a9c3657b33d3cee8037`.
Previous published NyaTerm head: `37afc5f400193a219fdd1cf4c9d83f1fedac650c`.
The previous branch is retained locally as `backup/nyaterm-20261013`.

Replay commits before this documentation update:

- `c99270bc58c3255674bc68e0e7cb248915f56cca` ci: resolve sspi as an external dependency on the nyaterm branch
- `5c3fe5418838a228e36d2336de48adbd1cf2881f` docs: record the NyaTerm fork baseline and patch set
- `753d698bd41a0c5846d2a2f2b5d83dd34ce7913a` docs: update the NyaTerm fork baseline
- `e3856089c937a10858bb3feaa180893ab42e5a41` docs(fork): record SSPI baseline and validation
- `e20f58f883af70a5ea10768df1cb375e84c3d1dc` build(deps): require non-yanked GSS-compatible crypto APIs

SSPI is now 0.23.0. The previous crypto-release/SSPI compatibility decisions
remain in force. One new dependency patch requires the non-yanked picky-krb
0.13 release and minimum picky-asn1-der 0.5.7 / picky-asn1-x509 0.15.5 APIs.
Upstream references InvalidMechanismOid, which 0.12.4 lacks; 0.12.5 contains
it but is yanked. The 0.13 minimum dependencies otherwise allow versions missing
Length and iakerb5 when an existing application's lock is retained. This patch
keeps the upstream fail-closed GSS validation and updates requirements instead.

Windows: SSPI library tests (283), workspace fmt, the external consumer alongside
stable aes-gcm 0.11, and IronRDP client/connector/acceptor/VMConnect checks passed.
An old-lock NyaTerm workspace check also passed after targeted ASN.1 updates.
The consumer resolves one each of aes-gcm 0.11.1, picky rc.26 and SSPI 0.23.0.


Validation is on Windows; native macOS/Linux checks are delegated to the
branch workflow. Interactive GUI/file-drop and real-server authentication
checks were not performed by this update. Their outcomes must not be inferred
from scripted peers or compile checks.

## 2026-12-26 upstream synchronization

Branch nyaterm follows upstream 77d42adb829cef72181215d8b7ea013182dabecc.
Previous head 5529a05500f9aff7bedc2f7b2372f092a9ff0c8d is retained at backup/nyaterm-sync-20261226-5529a05500f9.

Include upstream FFI and DPAPI updates while retaining the matching Picky 7.0.1 dependencies.

Validation on Linux x86_64 with Rust 1.100.1. SSPI and WinSCard library tests with scard and network_client (756 passed), FFI library tests (154 passed), library Clippy and workspace formatting passed.
