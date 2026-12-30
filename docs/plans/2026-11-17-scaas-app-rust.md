# scaas-app: Rust app core, Matrix, Dioxus and Flutter: plan

Status: **PLANNED**. Nothing in this file is built. Everything cryptographic these tasks use is `UNAUDITED`.

This file is the reference for groups R (`app-core-rust`), M (`scaas-matrix`), X (`app-rust`, Dioxus) and F (`app-flutter`).
Groups R, M and X come from the Qt repository's plan, `scaas-qt-wallet-client/docs/superpowers/plans/2026-11-17-scaas-app-next.md`
(version 8), translated with their task ids and then updated by the owner's rulings below. Group F is new. Owner 2026-11-17: "Ok,
theo đề xuất, chuyển sang scaas-app" (OK, as proposed, move to scaas-app). The Qt plan keeps groups A (docs), B (`app-core-qt`, the
default build) and C (the `scaas` build of `app-core-qt`), and keeps a Vietnamese copy of R, M, X and F updated from this file
(owner: English is the reference; a Vietnamese copy, where one exists, is kept and brought up to date).

**Ids.** R1–R17, M1–M11, X0–X6, XC1–XC2, XM0–XM9, XP1, XN1 and F1–F5 are tasks of this file. "Qt plan B5" is task B5 of the Qt plan. R1–R10 of the Qt
repository's review spec (`docs/superpowers/specs/2026-11-17-scaas-app-review.md`, section 0) are owner rulings, not these tasks;
D1–D16 are the decisions of its `2026-11-17-scaas-app-three-frontends.md`, section 9. SCaaS tasks are named by their plan in the
SCaaS repository: "SDK T3" is task T3 of `docs/superpowers/plans/2026-11-17-scaas-sdk.md` (branch `scaas-sdk`), "pqvault V10" of
`docs/superpowers/plans/2026-11-17-pqvault.md` (branch `pqvault`), "ua-rs-native" the plan `2026-11-17-ua-rs-native.md` (branch
`ua-rs-native`). The contract is [`app-common/spec/app-core-contract.md`](../../app-common/spec/app-core-contract.md).

**2026-11-27 (owner, D17 to D20):** four front-ends, all built; the fourth, Tauri v2 with React, is group T of
[2026-11-27-scaas-app-tauri.md](2026-11-27-scaas-app-tauri.md). Its Rust side links `app-core-rust` whole as a crate, as
Dioxus does. Qt B9 and B10 are done; the view-model contract X2 and F2 read is
[`app-common/viewmodel/view-model-contract.md`](../../app-common/viewmodel/view-model-contract.md).

**2026-12-29 (owner, D35 to D37, recorded [below](#decisions-recorded-here)):** the view models and the Dioxus front-end
learn from the Status app; `app-rust` serves desktop and mobile; the web renders on the client only. The view-model
contract was completed (section 12, every SCaaS screen) and group X is written out in full against it and against
[the Dioxus spec](../specs/2026-12-29-app-rust-dioxus.md). **Code of groups X, VM and of the `scaas` screens starts only
after the SCaaS terminal UI runs on SCaaS `dev`** (the SCaaS L7 order's row 3): its view models are the first user of
the same names, and they have not been compiled against `dev` yet.

> **For the executing agent:** do the tasks of a group in order. Each task: a failing test first, the smallest change, the test
> green, then stop at the working tree. Commit only when the owner says. No push.

## Owner rulings applied (2026-11-17)

1. Groups R, M, X move to this repository; group F (Flutter) is added.
2. App cores sit above `scaas-sdk`. `app-core-rust` is the app's one Rust library, with the Cargo features `native-core` (on by
   default: the app core of contract sections 1 to 8), `scaas` (`scaas-sdk`, `ua-rs`), `pqchat` (`pqchat-core`, implies `scaas`) and
   `pqvault` (`pqvault-core`, implies `scaas`). Contract section 12.
3. The Rust and Flutter front-ends link it whole. The Qt front-end has two paths, chosen by the CMake option `SCAAS_QT_CORE`:
   `cpp` (the default), `app-core-qt` plus `app-core-rust` without `native-core`, with a build check that refuses a `native-core`
   symbol; `rust`, `app-core-rust` whole through its C ABI. One thin adapter serves both paths; CI runs the Qt UI's tests on both
   (Qt plan C8).
4. In the `scaas` build the SDK opens the vault (SDK spec Q-A1 (a)); the app core never holds the mnemonic there. `evm` and `hedera`
   go through the SDK's `EvmTx`; every other chain is encoded by backend (a) or (b) and signed by the SDK's guarded raw entry.
   `cosmos` and `gram` are an open point (contract section 10, point 11).
5. One runtime and one SDK instance per process; one Matrix client per open user profile (owner 2026-11-27, D33: each
   profile has its own login, session, store, keys and device id; switching profiles closes the current client first).
6. `pqchat-core` takes `scaas-matrix`'s live client. That replaces M7's former wording.

## Shared constraints

- A SCaaS kind (UA, `mtx*`, PQZ, Zether, PqChat) is never signed, derived or encoded in backend (a) or (b), in any build. Only
  `scaas-sdk` → `ua-rs`, behind the feature `scaas`.
- Exactly one backend per chain in a build.
- Build variants by Cargo features (CMake options on the Qt side) and compile-time constants. Nothing is generated to drop functions.
- The same mnemonic gives the same addresses in every build and every backend.
- Never edit a pin, a vector or a test to go green. Two backends disagree: stop and report both values.
- In the Qt repository (M6): do not read `src-backend-ignore/`; no port of Nim code.
- Qt, Trust Wallet Core and cargo builds run in the foreground, one at a time.
- New files carry `SPDX-License-Identifier: LicenseRef-Vegan-Community-1.0`. Learning from the Status app's source is the
  default and leaves no Status file here; a file that closely translates one is MPL-2.0, in a file of its own with its notice,
  and is named in its task (D35; none is named today). A file in the Qt repository that derives from Status keeps MPL-2.0 (D9).
  Never the Status name, logo or brand assets.
- No absolute machine path in a committed file.
- This repository: docs, code identifiers and commit messages in English.

## SCaaS-side dependencies

Only the features `scaas`, `pqchat` and `pqvault` wait for these. Everything else waits for nothing on the SCaaS side.
**State of SCaaS `dev` at `c54b7b65d`, read 2026-12-29** (each row checked in the tree or in `docs/clients/`); the SDK
and `scaas-qr` rows re-read 2026-12-30 at branch `sdk-client-calls`, `bf44cdb79`, which is being merged into `dev`. Everything
below is `UNAUDITED`.

| Id | What | State in `dev` today |
|---|---|---|
| G0 | `ua-rs-sign` merged | **Done.** Merged; the integration branch is now `dev` |
| ua-rs-native | Bitcoin, NEAR, Polkadot and the envelope calls | **Done** in `ua-rs` (`fam-btc`, `fam-near`, `fam-dot`, feature `wallet`); the SDK's `native-networks` reads them. Native DOT and BTC **sends** through the SDK are PLANNED there |
| SDK T3 | the bindings decision (Q-B1) | **Done:** UniFFI bindings exist for C++, C#, Python, Kotlin, Swift, Java and Go, FRB for Dart, wasm-bindgen for JS (`clients/scaas-sdk/bindings/`) |
| SDK T4 | `vault`: the SDK opens the vault v1 file | **Done** (BUILT) |
| SDK T11 | `wallet`: EVM native send (`EvmTx`) | **Done** (BUILT) |
| SDK T19 | native networks and the guarded raw entry | **Done:** features `native-networks`, `raw-native` |
| SDK T20 | the generated bindings over the whole surface | **Done** (BUILT) |
| SDK T21 | the `app_core` surface app cores use | **Done:** feature `app-core` |
| pqvault V10 | `pqvault-core` | **Done** (BUILT). Not built: `ItemSummary` / `ItemHandle` / `reveal` / `copy`, the TOTP code, offline reads |
| pqchat-core | the app core above the SDK | **Done** (BUILT: sessions, epochs, recovery from state, the stores, the two chains of a session). Tree mode and payment requests are SPECIFIED there |
| `scaas-matrix` (M1–M4) | the Matrix client crate | **Done** in `dev` (`matrix-sdk` 0.20.0): password login, restore, rooms, timeline, send, receipts, typing, emoji verification, recovery, key backup. **Not built:** SSO login, QR verification, the message features of M8–M11, the wasm32 build (CLI-MTX-0011) |
| `scaas-profile` | user profiles (D26, D32) | **Done** in `dev` (create, open, platform unlock, lock, hidden, export, import preview, settings, the Matrix store key). The browser's async core is PLANNED |
| `scaas-qr` | the QR format and its image layer (receive, pay-request, signed-op, link) | **Partly built** (`bf44cdb79`): the format core of a `pay-request`, every decode bounded. **Missing:** the `receive`, `signed-op` and `link` kinds and the image layer; Receive's SCaaS payload and the camera scanner wait for them |
| SDK `SignReview` | the review as a typed value with warnings and descriptors (CLI-SDK-0035) | **Missing:** SPECIFIED, nothing built. VM §12.1 uses `Prepared` / `ReviewField` / `SubmitQuote`, which are built |
| SDK client calls | the SDK plan `2026-12-28-sdk-client-calls.md`, Parts 1 to 6: pay-request carrier, the PQZ seller's invoice, the Zether invoice's offer, the view-key import notice (Zether), the reference string's progress, the OFFCHAIN verifier's review line | **Built** in `bf44cdb79` (CLI-SDK-0043 to 0047): `tax_invoice_read`, `tax_invoice_carrier`, `tax_invoice_request`, `pqz_tax_invoice`, `zether_invoice_offer`, `zether_anon_view_key_import_notice`, `zether_anon_reference`, the review field `verifier.learns`; and the PQZ pool's taxed payment (`pqz_anon_tax_*`). Not covered: `pqz_anon_request_auth` shows no terms before its signature |
| Gas-fee accounts | the payer lists (CLI-TUI-0033, 0034) | **Client work, nothing built** in any client. The SDK's paths already take a payer |
| The pools' group account, the second auditor's lines | — | **Missing**, by their own rulings; no screen until they exist |
| SCaaS terminal UI on `dev` | branch `scaas-tui` (its view models at `77e2733a2`) | **Not in `dev`.** Its step onto `dev` is the L7 order's row 3; code here starts after it |
| Non-EVM families' operations in the SDK | Soroban is built; the others | PLANNED after the freeze. The SCaaS screens are EVM and Soroban until then |

## Group R: `app-core-rust` (D14)

Starts when Qt plan A0 is done. Runs in parallel with Qt group B, reported apart. Location (D16, settled again by review ruling R8):
`app-core-rust/` in this repository, its own Cargo workspace, SCaaS SPDX, no Qt dependency.

| Task | Work | Depends on | Gate |
|---|---|---|---|
| R1 **[changed]** | Crate frame: `app-core-rust/Cargo.toml`, `crate-type = ["staticlib", "cdylib", "rlib"]`; always linked `scaas-profile` and `scaas-matrix`, pinned to a SCaaS commit (D31, D32); features `native-core` (default: vault, native derivation and signing, backends, endpoint lists), `scaas` (`scaas-sdk`, `ua-rs`; empty until the SDK exists), `pqchat` (`pqchat-core`, implies `scaas`), `pqvault` (`pqvault-core`, implies `scaas`); `rust-toolchain.toml` shared with Qt plan B4 step 1 | Qt A0, D16 | `cargo build`; `cargo build --no-default-features`; `cargo build --features scaas` (and `pqchat`, `pqvault`) fails with a clear message while the SDK or the app core is missing; a test that `pqchat` and `pqvault` each turn `scaas` on; `cargo clippy -- -D warnings` |
| R2 **[changed]** | C ABI: header generated by cbindgen, functions return the numbered error codes of contract section 7, one ABI-version function. No secret leaves; the caller holds handles. The `native-core` calls (vault, `derive`, `sign`, endpoint lists) compile only with that feature; the ABI version and the error mapping always | R1 | header drift test; a small C test calls `derive`; the header of a `--no-default-features` build holds no `native-core` call |
| R3 | Vault in the contract's format (D12): open, seal, one envelope per seed; KDF parameters outside the allowed set refused before the KDF runs. Feature `native-core` | R1, Qt B6 fixing the format | a vault written by `app-core-qt` opens here, and the reverse |
| R4 | Path table and chain-to-backend table from the contract, as constants; static check: one backend per chain. Feature `native-core` | R1, Qt B2, B3 | the address vector rows pass |
| R5 | Trust Wallet Core backend through TWC's C ABI; always passes the table's path. Feature `native-core` | R2, R4, Qt B4 step 1 | the vector rows of the chains at (b) pass |
| R6 | TxCodec backend through `cxx`, from `app-common/txcodec/`. Precondition: Qt B1b including its move step. Feature `native-core` | R2, R4, Qt B1b | the vector rows of the chains at (a) pass; no Qt symbol in the library |
| R7 | Endpoint lists by contract section 6 (storage format, failover for reads only). Feature `native-core` | R1, Qt B8 | the same tests as Qt B8, on a fake transport |
| R8 | Cross-check of the two cores, one CI job in the Qt repository: check out this repository at a pinned commit, build `app-core-rust` with `native-core`, read `app-common/vectors/` | R3–R6, Qt B5 | same mnemonic → same addresses; same unsigned transaction → same bytes (randomized schemes: signatures cross-verified); vault both ways; one negative row per chain. The two-path CI of Qt C8 adds to this gate; it does not replace it |
| R9 **[changed]** | flutter_rust_bridge over the library's surface; in a `scaas` build the SDK's generated surface (SDK T20) is part of the same library | R2; when group F starts | `dart test` on the Linux `.so` |
| R10a **[changed: R10 split]** | Feature `scaas`: `scaas-sdk` as a dependency, and through it `ua-rs` and `scaas-rpc`; one SDK instance per process, on the library's one runtime. The SDK opens the vault v1 file itself (Q-A1 (a)): under `scaas` the core's own seed-opening path is not compiled, and backends (a) and (b) get no `unlock`; they encode and assemble only. Backend (c) by contract section 4, rule 5: `evm` and `hedera` encoded and signed by the SDK's `EvmTx`; `bitcoin`, `near`, `solana`, `stellar`, `sui`, `aptos`, `polkadot`: the preimage built by (b) or (a), signed by the SDK's guarded raw entry, the transaction assembled by the backend. `cosmos` and `gram` are not mapped: open point 11 of contract section 10, a question for the SCaaS owner; the task stops there and never opens the seed in the core instead. Without `native-core` (the Qt `cpp` path) the feature links the SDK and its binding surface only; backend (c) is then `app-core-qt`'s (Qt C2) | G0, ua-rs-native, SDK T3, T4, T11, T19; R3–R6 | as Qt C1, C2: ABI version and feature bits checked at load, the `vectors` bit off; R8's rows pass through (c) for every mapped chain; a symbol test: no seed-opening call of the core in a `scaas` build; the preimage only from a transaction built in this process; the review shows the decoded transaction before signing; no raw path for an EVM key or a UA key |
| R10b **[new, from R10]** | Feature `pqchat` (implies `scaas`): `pqchat-core` as a dependency; it takes `scaas-matrix`'s live client (M7) and runs on the library's runtime | R10a, M7, pqchat-core, SDK T21 | one login serves Matrix chat and PqChat; `cargo tree` holds one `matrix-sdk`; without the feature, no `pqchat` symbol |
| R10c **[new, from R10]** | Feature `pqvault` (implies `scaas`): `pqvault-core` as a dependency. This is pqvault V11 | R10a, pqvault V10, SDK T21 | `cargo tree`: `pqvault-core` reaches keys and nodes only through `scaas-sdk`; one SDK instance shared with R10a and R10b; without the feature, no `pqvault` symbol |
| R11 **[new]** | The Qt-facing build: `cargo build --no-default-features` plus the features the Qt build asks for (none, `scaas`, `pqchat`, `pqvault`), one static library for Matrix, the SDK and the app cores. A check script (name proposed: `scripts/check-no-native-core.sh`) lists the library's symbols and refuses a `native-core` symbol: a C ABI name of R2's `native-core` calls, a Rust symbol under the crate's `native-core` module, a TxCodec or Trust Wallet Core symbol | R2, M5 | the check passes for each Qt-facing feature set; positive control: it fails on a default-features build, and that red run is recorded; Qt C8 runs it in the Qt build |

What changed in meaning against the Qt plan's version 8:

- **R1:** one feature `scaas` became the four features of contract section 12; `native-core` is on by default and can be switched off.
- **R2:** the `native-core` calls are behind that feature, so a Qt-facing build exports none of them.
- **R9:** the bridge covers the whole library, the SDK's surface included in a `scaas` build.
- **R10:** split into R10a (`scaas`), R10b (`pqchat`), R10c (`pqvault`). Backend (c) no longer means "`ua-rs` signs every native
  preimage after the core hands it the mnemonic": the SDK opens the vault, `EvmTx` takes `evm` and `hedera`, the guarded raw entry
  the rest, and `cosmos` and `gram` stay unmapped until the SCaaS owner answers. The dependencies moved from G2 and U1–U5 to SDK
  T3, T4, T11, T19 and `ua-rs-native`.
- **R11:** new; it is the build check of ruling 3.

### Added 2026-12-29: what the completed view-model contract needs from `app-core-rust`

None of these was planned. Each states required properties and their tests; signatures are the task's to choose.

| Task | Work (required properties) | Depends on | Gate |
|---|---|---|---|
| R12 **[new]** | Settings items of the user profile for the app's own lists (VM §5.3, §5.4, §12.9 `handled`, §12.14): hidden assets and their order, saved addresses, the gas-fee lists, the sellers' read marks, a PqChat session's last-read mark (VM §1.3, §12.12), the bridge's pairing and connected origins (VM §12.15; out of an export). Properties: one item kind each in `scaas-profile`'s settings store, versioned; no secret and no amount in any; the gas-fee lists and read marks are left out of a profile's export, the rest go in; a saved address's checks (unique name per environment, valid for its chain, not saved twice, not an own account) are the core's, not a front-end's | R2 | a test per check; an export holds what the rule says and nothing else; an older settings item still reads |
| R13 **[new]** | The Matrix error names in the app-core contract §7: `scaas-matrix`'s names that the view models use (`MatrixLogin`, `MatrixSession`, `MatrixStore`, `MatrixVerification`, `MatrixSend`, `MatrixRoom`, `MatrixRoomKind`, `MatrixProfileBusy`, `MatrixPushHidden`, `MatrixDeviceUnverified`, `MatrixArgument`) get numbers appended to the table, never renumbering 1 to 32; `scaas-profile`'s `Profile*` names the same way, and the bridge's `Bridge*` names of VM §12.15 | M5 | the header drift test; a two-way check between the crate's names and the contract's table |
| R14 **[new]** | The platform events of VM §2.2 as calls of the core: backgrounded (drop revealed secrets, start the lock clock on the monotonic clock), foregrounded (lock when the time away is over the setting), will-terminate. Properties: a clock set back by the user does not delay a lock; the lock rule of VM §2.2 (its five points): a proof holds the idle lock off up to `provingLockHoldMinutes` from its start; only the user's own lock ends it; a device lock is `appBackgrounded`; the idle clock starts afresh when the proof ends in front; a proof finished while away is kept until the bound and then dropped by name; after a signature a lock ends as the third outcome, never "nothing was signed"; nothing is decrypted or requested because of an event | R2 | a test with a fake clock: away under and over the setting; a proof ending one second before and after the bound; a proof ending in front with the last input older than `autoLockMinutes` (no lock at that instant); a lock after one of two registration writes was signed (the third outcome); a revealed value is gone after the first event |
| R15 **[new]** | Token rows for the default build (VM §5.2): per account and chain, the chain's coin and the tokens the user added by address, each with a named state for an unread or failed balance (never 0). Properties: a token's metadata is inert text; a token off the bundled list is `unlisted`; no price or fiat field (D40) | R4, R5 | a balance read that fails shows its name; a token whose symbol copies a listed one is still `unlisted` |
| R16 **[new]** | Activity's filter session (VM §8): filters applied by the core; a page asked under an older filter is dropped; `newRowsAvailable` and `incompleteHistory` come from the core | R6 | a late page after a filter change is not delivered; the empty filter equals no filter |
| R17 **[new]** | The driver's SCaaS half (with VM5): every action of VM §12 mapped to one SDK or app-core call, the SDK's codes passed through unchanged, the read kinds of VM §1.2 enforced in the driver (an `onRequest` or `onRequestClocked` read is never started by a timer, an event or an open; **an `openingRequest` is sent by the driver itself, once for each such read in one opening of the profile, at the clock's boundary**: the PQZ pool's `availability` and the Zether pool's `loadReference` are the two; **the 10-second clock is one per open user profile, shared by every view and every kind of clocked read**, CLI-TUI-0037 (3)) | R10a–R10c, VM5 | a test per screen: opening it and waiting makes no request, **but for the two opening requests, each sent exactly once, at the boundary, and not again when the view is opened a second time**; a clocked read in one view holds a control of another view and of another kind until the same boundary (a scan, then a page of a received list: the page's request starts at the boundary, never at the scan's return); an SDK event redraws and starts none; a code the driver does not know is shown by its name, not as `Internal` |

## Group M: Matrix chat (`scaas-matrix`, D5)

Does not wait for the SCaaS SDK. **Location (owner 2026-11-27, D31):** the crate is `scaas-matrix`, at `clients/scaas-matrix`
in the SCaaS repository (working name), not in this repository: one `matrix-rust-sdk` client and one login per open user profile (D33),
implementing `pqchat-core`'s transport trait; every front-end here, the default build included, and the SCaaS terminal UI
(which chats plain Matrix too) use it. M1–M4 and the trait side of M7 are therefore SCaaS-repository work; they stay
listed here until the SCaaS plan takes them, and their commits land there. `app-core-rust` depends on the crate pinned to a
SCaaS commit. M5 is this repository's, M6 the Qt repository's. Contract: section 11.

| Task | Work | Depends on | Gate |
|---|---|---|---|
| M1 **[changed; SCaaS repository, D31]** | Crate frame `scaas-matrix` (`scaas:clients/scaas-matrix`; was `app-matrix` here): `matrix-sdk` pinned to exactly one stable version with `=` (check the current one when the task runs), feature `e2e-encryption` and the SQLite store; `crate-type = ["rlib"]`: a binary links it only through `app-core-rust` (one library per app; two static libraries would be two clients); the shared `rust-toolchain.toml` | Qt A0 | `cargo build`, `cargo clippy -- -D warnings`, `cargo deny` for licences |
| M2 | Login and session: homeserver (`https` only, `.well-known` discovery), password or SSO; one session per open user profile, none shared between profiles (D33); the session restored when the profile opens; switching profiles closes the current client before the next opens (a test); logout deletes the store. The store key, 32 random bytes, is a sealed item of the user profile (owner 2026-11-27, D26; contract §11.4), held by `scaas-profile` in every build (D32); the Matrix password is not stored | M1 | test against a fake homeserver in the process, or a local container with a memory cap; no token in a log or an error |
| M3 | Rooms, timeline, send: room list, paged timeline, incoming messages, send text; a new 1:1 room is encrypted; an unencrypted room carries a flag for the UI to label | M2 | two clients in a test send and receive one encrypted message; a message that cannot be decrypted shows that state, never empty |
| M4 | Verification and key backup: cross-signing, device verification by SAS (emoji) and QR, a recovery key shown once, optional server-side key backup; an unverified device carries a flag | M3 | two test devices verify each other; history restored with the recovery key |
| M5 **[changed]** | C ABI of `scaas-matrix` (cbindgen), one event callback, error codes by the contract; exported from `app-core-rust`'s library in every feature set, `--no-default-features` included. `app-core-rust` depends on `scaas-matrix` always and owns the one tokio runtime the client runs on | M2, R2 | header drift test; the Matrix calls are present in a `--no-default-features` build |
| M6 **[changed]** | Qt (Qt repository): `src/chat/ChatController.*` and the C++ model over M5's C ABI; callbacks reach the GUI thread by queued signal; the fork's chat screen wired by the view-model contract. The default build links `app-core-rust` built without `native-core` (R11) for Matrix, not `scaas-matrix` on its own; check F-13 | M5, R11, Qt B9, B10 | `tst_chat_controller` with a fake core; the default build links together with TWC and `sr25519_ffi`; R11's check passes; QML holds no token |
| M7 **[changed; D31]** | The PqChat attachment: `scaas-matrix` implements `pqchat-core`'s transport trait; `pqchat-core`, an app core above the SDK, takes `scaas-matrix`'s live client inside `app-core-rust` with the feature `pqchat` (contract section 11.2, SDK spec section 12.1). `scaas-matrix` hands out the client, delivers every `net.scaas.pqchat.v1` event to the attached `pqchat-core`, and at logout lets it release first. The attachment, its release, the shared runtime and events that arrive while a seed is locked are `pqchat-core`'s rules. In the default build an event of that type shows as "needs the SCaaS build", never as an ordinary message | M3, pqchat-core | `pqchat` build: one login serves both; `cargo tree` holds one `matrix-sdk`; logout waits for the release (a test); the default build has no `pqchat` symbol |

What changed in meaning:

- **M1:** no static library of its own; only `app-core-rust` is linked into a binary.
- **M5:** the C ABI ships inside `app-core-rust`'s library, with `native-core` on or off; the runtime belongs to that library.
- **M6:** the Qt default build links `app-core-rust` without `native-core`, not `scaas-matrix`.
- **M7:** was "`app-matrix` lets `pqchat-core` send and receive `net.scaas.pqchat.v1` events through the same client"; now
  `pqchat-core` takes the live client and owns the attachment rules. Its dependency G3 (`pqchat-core` plus an SDK module `chat`)
  became `pqchat-core` alone: the SDK has no `chat` module.

### Added 2026-12-29: message features of `scaas-matrix` (SCaaS repository, D31)

VM §11.5 marks these PLANNED: the crate in `dev` sends and reads text. They are SCaaS-repository work, listed here until
its plan takes them. Each row of VM §11.5 lands with its task.

| Task | Work (required properties) | Depends on | Gate |
|---|---|---|---|
| M8 **[new]** | Reply, edit and delete: an item names the event it answers with that event's preview state (present, deleted, not loaded, undecryptable); an edit replaces the body and marks the item edited, only the sender's own; a deletion leaves a tombstone. The local echo keeps its place when the server's event arrives | M3 | two clients: each action seen by the other; an edit of another user's message is refused before a request |
| M9 **[new]** | Reactions and pins: reactions grouped by key with their senders, a failed send rolled back; pinned events as a second list, by the room's power levels | M8 | two clients; a refused pin leaves the list unchanged |
| M10 **[new]** | Mentions, formatted bodies and members: a mention names a Matrix user id; a body is delivered as spans of plain kinds (text, emphasis, code, link, mention), **never HTML**; the member list with role and membership; SSO login and QR verification, if the owner wants them (question Q6) | M3 | a body with markup, a script tag and a look-alike link comes out as spans of text; nothing is fetched for a link |
| M11 **[new]** | Search in loaded history, attachments (encrypted upload and download, size limits, a file never opened by the app), mute and unread marks kept in account data | M8 | an attachment round-trips between two clients; the plain file never reaches the homeserver |

## Group X: `app-rust` (Dioxus, D3; desktop and mobile, D36)

In this repository, directory `app-rust/`. After group R: it links `app-core-rust` as a crate. **Desktop (Linux, Windows,
macOS) and mobile (Android, iOS) are equal targets** with one set of view models (D36; this replaces "desktop first;
mobile is Flutter's"). Spec: [the Dioxus spec](../specs/2026-12-29-app-rust-dioxus.md) ("spec §n"); screens:
[the view-model contract](../../app-common/viewmodel/view-model-contract.md) ("VM §n").

**For every screen task (X2, X5, X6):** files are `app-rust/src/screens/<name>.rs` (under `screens/scaas/` for X6), its
texts in `assets/i18n/{en,vi}.ftl`, its render tests in `app-rust/tests/<name>.rs`. Interfaces are the task's to choose;
the properties below and their tests are what is required. **The common gate**, not repeated in the rows: (1) every
fixture state of the screen renders to markup with every role VM lists for it and an accessible name on every control,
and **in a real engine** (headless, spec §20 "Layout") at a **wide** (1280 px) and a **narrow** (360 px) size every
one of those roles is visible or reachable and not covered, "reject", confirm and the detail pane by name; (2) the screen names no platform, no window size and no `app-core-rust`
item (only `bridge/`); (3) every error, warning, state and mark name of its VM section has an English and a Vietnamese
text; (4) text from another party is drawn by `text::inert`; (5) keyboard-only use on a desktop and touch-only use at the
narrow size both reach every action; (6) no secret in a signal or a snapshot (the canary test of spec §20).
What the layout was learned from, per screen, is spec §7; no task copies a file (D35).

### Frame, components

| Task | Work (required properties) | Depends on | Gate |
|---|---|---|---|
| X0 **[new]** | The spike on the pinned Dioxus, before any screen (spec §2, §4, §11): which content-security policy the interpreter runs under and exactly what it needs; how edits reach the WebView and, if by a loopback socket, how it is bound and keyed; that the library's tokio runtime can be the process's one runtime; whether an element-visibility event exists; the open defects of spec §2 reproduced or not on Linux and on the Android emulator (`onclick` on Android first); the Android WebView's version floor. Builds no screen | — | a report in `docs/` with the pinned versions, each finding, and the policy string; a finding that blocks (no run without `'unsafe-eval'`, taps not delivered on Android) goes to the owner with what was seen before X1 |
| X1 **[changed]** | Crate frame: `dioxus` pinned with `=` (0.7.10 is the library's current stable on 2026-12-29; check again when the task runs), no alpha, `default-features = false` in the release profile so that `devtools` is out; a path dependency on `app-core-rust`, whole; the features of spec §8 forwarded; the layout of spec §3; the process's one tokio runtime is the library's; the bridge of spec §4 with one writer | X0, R1, R2 | `cargo build`, `cargo clippy -- -D warnings`, `cargo deny` for licences and advisories; a window opens on Linux; a test that no core future is polled off the library's runtime; a release build's feature list holds no `devtools`; a source check: only `bridge/` names the core, only `js/` holds script |
| XC1 **[new]** | Tokens, icons, shell: `tokens.css` (light, dark), the icon set pinned with its licence file (spec §22), the wide and narrow layouts by a container query at 760 px, the rail and the bottom bar, list-and-detail, dialog-or-sheet, the one `back` function wired to Esc, Alt+Left, the mouse's back button and the header (spec §5); insets and the keyboard variable | X1, VM3 (navigation fixtures) | the navigation fixtures replay at both sizes; `back` gives the same order at both; the layouts hold at 320 px and at 200 % text; no file of the Status app and no asset of its brand is in the tree (a check over file hashes of the upstream checkout's assets is the task's to design) |
| XC2 **[new]** | The shared components of spec §6, one file each, **before any screen**: `ListItem`, `AmountInput`, `AddressInput` / `RecipientPicker`, `AccountPicker`, `TokenPicker`, `ChainPicker`, `MessageBubble`, `Composer`, `Dialog` / `Sheet`, `NavBar`, `Toast`, `EmptyState` / `LoadingState`, `Button`, `TextField` / `SecretField`, `SeedWordsInput`, `SeedWordsReveal`, `QrImage`, `Menu`, `Tabs`, `SearchField`, `Badge`, `DateSeparator` / `UnreadLine`, `Avatar`, `ReviewDocument`. Each with the states and the keyboard, pointer and touch behaviour of spec §6 | XC1 | a render test per component and state; `AmountInput` refuses what it does not take instead of dropping it; `SecretField` and `SeedWordsInput` have no key or input handler and their values are in no signal (a source check and the canary test); `Composer` ignores keys during composition; `Dialog` traps and returns focus; `ReviewDocument` reports the lines drawn and has no default-focused confirm; a gallery page (debug builds only) shows every component in every state at both sizes |

### Native screens (every build)

| Task | Screen (VM) | Required properties beyond the common gate | Depends on | Gate |
|---|---|---|---|---|
| X2a | Onboarding and unlock (§4), user profiles (§12.2) | the words are typed into password fields and read once, with no suggestion and no per-key check (the answer marks the positions that are not words); the four (or the core's) positions are typed back before the seed is kept; a hidden profile is opened by a typed name, never listed or completed; switching locks first | XC2, R3, R12, VM3 | the fixtures; the canary test; `ProfileUnknown` reads the same for a wrong name and a wrong passphrase |
| X2b | Accounts (§3, §5.1), assets (§5.2), hidden assets (§5.3), saved addresses (§5.4) | an unread balance is its state's name, never 0; the order is the list's; `unlisted` is a word | X2a, R4, R5, R12, R15 | the same test mnemonic gives the same addresses as the Qt front-end |
| X2c | Receive (§7) | the address whole; a per-chain warning; the QR is the address until `scaas-qr` exists | X2b | the fixtures |
| X2d | Send and review (§6) | a change of the form voids the quote; confirm is live only after every line was drawn and the settle time; no signing call other than `sign(chain, unsignedTx)` | X2b, R6, VM2 | VM2's fixtures at both sizes; a click during the settle time does nothing |
| X2e | Activity (§8) | filters are the core's; new rows do not move the list; in flight is not an end | X2d, R16 | the fixtures |
| X2f | Settings (§9): endpoints, app, seeds, chains; backup (§10) | an endpoint is a row of a list with its policy; a weakening change asks the passphrase; the words are shown only while held open and gone at `appBackgrounded` | X2a, R7, R14 | the fixtures; the canary test |
| X3 **[changed]** | Desktop key storage (spec §12): the platform secret of a profile in the Secret Service, Credential Manager with Windows Hello, the macOS Keychain with access control; never the passphrase or a seed. Verifies what the `keyring` crate covers per platform | X1, R2 | stored, read, refused after a cancelled prompt, deleted when the option is turned off; without a Secret Service the option is not offered; **a second process of the same user reads the item** on Linux and on Windows, and the test records that it can: the switch's text must say so (spec §12), off by default; a vault written here opens in the Qt front-end |
| X4 **[changed]** | Each WebView: the hardening table of spec §11, no autofill or save offer on a secret field (spec §10) and the Vietnamese matrix of spec §14 (Telex and VNI, the window moved first on Windows), on WebKitGTK, WebView2, WKWebView | X2d | results per WebView and input method in the spike report (Qt C7); a failed row is a finding, not a skipped row |

### Chat (every build)

| Task | Screen (VM) | Required properties beyond the common gate | Depends on | Gate |
|---|---|---|---|---|
| X5a | Login, recovery, verification (§11.1, §11.4) | no token and no recovery key in a signal; the emoji are the system's | XC2, M2, M4, M5, R13 | the fixtures; the canary test |
| X5b | Room list (§11.2) | an unencrypted room is labelled; unread and mentions apart | X5a, M3 | the fixtures |
| X5c | Conversation (§11.3) | the list is windowed; the echo keeps its place; an undecryptable message is shown as such; a link is a span that opens only through the confirmation of spec §11; Enter sends on a desktop and breaks the line with a software keyboard | X5b | M3's two-client test through this layer; a message with markup and a `javascript:` link is inert |
| X5d | Reply, edit, delete, reactions, pins, mentions, members, search, attachments (§11.5) | each lands with its `scaas-matrix` task and is absent before it | X5c, M8–M11 | the fixtures of each |

### SCaaS screens (`scaas` build)

Each lands behind its feature; a build without it has no symbol of the screen. Each waits for R17 and VM8's fixtures of
its directory.

| Task | Screen (VM) | Required properties beyond the common gate | Waits for (SCaaS) | Gate |
|---|---|---|---|---|
| X6a | The operation: review, quote, confirm, job state (§12.1) | every named field as a line; the fee shown when 0; a changed payer, path or quote empties what was shown; in flight is never drawn as an end and offers wait, resend, cancel lane; a refusal by name with its figures | built | VM8 `review`; a test that no key press confirms by default |
| X6b | UA accounts and registration (§12.3) | the whole registration is reviewed unsigned, then each write on its own; a `delegated` row is never a payer; an `unverified` row shows no id | built | the fixtures, the split registration included |
| X6c | Tokens: transfer, pay, the token's and wallets' entries (§12.4) | one field per named field; no field takes calldata | built (EVM, Soroban) | the fixtures |
| X6d | Gas-fee accounts (§12.14) | optional; the order and the default as the rule says; one payer an operation; no field differs for a test chain; the lists in the profile's settings and out of its export | R12 | the fixtures; a refused quote does not move to a second payer |
| X6e | Zether balance (§12.5) | read only on request; nothing follows from the amount; dropped at lock | built | opening the screen and waiting makes no request |
| X6f | PQZ balance (§12.6) | as X6e, sharing no model with it | built | as X6e; a type test that the two share nothing |
| X6g | Zether pool: receive, deposit, withdraw, exit, view key (§12.7) | the twelve properties; one figure, read from the presenter and never summed here; a scan only on its action; no notification; the view key in no field and its targets per spec §13 | built; XM0's answer | VM8 `zether-pool`; a synchronised target is refused on each platform that marks one |
| X6h | PQZ pool (§12.8) | as X6g, sharing no model with it; a note held `apart` in its own group and out of the figure; owed steps drawn as owed | built; XM0's answer | VM8 `pqz-pool` |
| X6i | Taxed payment and invoice, four routes (§12.9) | no default selection; an unsigned invoice's own step; an invoice makes no request; a bound never as one figure; one payment id | built (the carrier as text); `scaas-qr`'s image layer for the camera | VM8 `tax`; taking an invoice makes no request (a listener test) |
| X6j | DEX (§12.10) | the gateway's answers as bounded inert lines; no quote for an order; no cancel-all | built | the fixtures |
| X6k | Token administration (§12.11) | the form is built from the entries' table; a creation waits for its preview | built; the entries' descriptions: `SignReview` | the table equals the SDK's, both ways |
| X6l | PqChat (§12.12) | never mixed with Matrix rooms; pending until accepted with no request before; two chain fields, the second following the first until set; state or SSTORE2 stores only; no test-chain warning | built; tree mode and payment requests as `pqchat-core` builds them | VM8 `pqchat`; the default build shows "needs the SCaaS build" |
| X6m | PqVault (§12.13) | a secret field is a placeholder until its reveal, 30 s, hidden at `appBackgrounded`; pending vaults offer accept and decline only | built; `ItemHandle` / `reveal` / `copy` | VM8 `pqvault`; the canary test |
| X6n **[new]** | The browser bridge's screens (§12.15): pairing, connected origins, the pending-request notice, the typed-data review | off by default; none of an origin's accounts pre-selected; the two first lines of the review; a request never replaces a flow | PLANNED in the contract: the section is reviewed first, the SDK's typed-data call named | VM8 `bridge` (a new fixture directory); the refusals by name |

### Mobile shells and platform parts (D36)

| Task | Work (required properties) | Depends on | Gate | Runs on |
|---|---|---|---|---|
| XM1 **[new]** | The Android shell: our own `AndroidManifest.xml` and `MainActivity` (spec §13's manifest: no backup, `adjustResize`); the back button and gesture reach `back`; `Suspended` / `Resumed` reach R14's calls; safe areas and the keyboard inset reach CSS; the WebView's version read and the floor enforced; geolocation off; debugging off in release | X1, XC1, R14 | the app starts on the emulator; the navigation fixtures replay by instrumented taps; background and return lock by the clock; the WebView is not listed for inspection in a release build | this Linux machine (the Android SDK, NDK and an x86-64 emulator are installed) |
| XM2 **[new]** | The iOS shell: `Info.plist` and entitlements of spec §13; the edge swipe reaches `back`; lifecycle, insets and the keyboard as XM1; the cover drawn at "will resign active"; the profile's files excluded from backup | X1, XC1, R14 | as XM1 on the simulator, then on one device | **needs a Mac** with Xcode. If the pinned `tao` cannot start under the current iOS SDK (the open defect of spec §2), that is reported with the versions; no workaround by an alpha |
| XM0 **[new; early]** | **Whether a proof fits a phone, measured before any pool screen is written:** a test binary with no screen links the SDK (`zether`, `zether-anon`, `pqz` at the build's set) and runs each proving operation, a scan over a stated number of notes and the profile's key derivation, in the release profile, on one mid-range Android phone and one iPhone | XM1 for Android, XM2 for iOS; nothing of X2 to X6 | a run summary with device, system version, time and peak memory per operation, and whether each ends inside the platform's foreground time. **An operation that does not fit goes to the SCaaS owner with the numbers before X6e to X6h start.** Timing runs are asked for first | physical phones; the emulator gives no usable figure |
| XM3 **[new]** | Text on the mobile WebViews: the secret fields' attributes really stop prediction and learning (Gboard, the iOS keyboard); **the platform's autofill makes no save offer and no suggestion** on a passphrase or a seed word (spec §10); "show what I type" on a password field; Vietnamese Telex and VNI (Gboard, Laban Key, the iOS keyboards) through spec §14's rules | XM1, XM2, X2a | spec §14's table per keyboard, in the spike report | Android here; iOS on a Mac and a device |
| XM4 **[new]** | The Android key gate (spec §12): one Kotlin file; a Keystore key that requires authentication wraps the profile's platform secret; `BiometricPrompt` bound to it; invalidated by a new enrolment | XM1, R2 | stored and read after the prompt; refused after a cancel; refused after a new fingerprint is enrolled; nothing readable without the prompt (a test that calls the unwrap directly) | the emulator's simulated fingerprint here; StrongBox and a real sensor need a phone |
| XM5 **[new]** | The iOS key gate: the Keychain item with `biometryCurrentSet`, this device only; first try the `keyring` crate, else one Swift or Objective-C file | XM2, R2 | as XM4 | **needs a Mac**; Face ID's real path needs a device |
| XM6 **[new]** | Proving and scanning on a phone, **the second pass** (the first is XM0, before the screens): the measurements again through the finished screens, with the release profile, on one mid-range Android phone and one iPhone; the short foreground service on Android (question Q-X2) and the background task on iOS | XM1, XM2, X6e–X6h | a run summary with device, system version, time and peak memory per operation; an operation that does not fit is a finding with numbers for the SCaaS owner. **Timing runs are asked for first** | physical phones |
| XM7 **[new]** | The secure screen (spec §13): `FLAG_SECURE` while a screen is marked secret and app-wide on the user's choice; the iOS cover and capture warning; the desktop equivalents where they exist | XM1, XM2, X2f | a screenshot taken by the emulator of a reveal screen is blank; the switcher's picture is blank | Android here; iOS on a Mac |
| XM8 **[new]** | Camera QR, deep links, share, files (spec §13): the scanner by the fixed script and `scaas-qr`'s decoder; the `scaas:` scheme delivered as data that fills a form and requests nothing; share-out of public values; reading a picked file; **writing a secret file only to a local target, a synchronised provider refused** | XM1, XM2; `scaas-qr` | a link opens the form and a listener sees no request; a link while locked shows nothing before the unlock and then one notice; a link during a review leaves the review untouched; a second link while one is pending is dropped; a link over 4 KiB is dropped before parsing; a cloud provider's URI is refused on Android; iOS offers only the app's local folder | the emulator's virtual camera here; a real camera needs a phone |
| XM9 **[new]** | The device and emulator suite (spec §20): lifecycle (short and long away, a kill, a proof interrupted, a proof longer than `autoLockMinutes` in front and away **with the screen locked** (it finishes; held up to the bound, then locked and dropped by name), a manual lock of the app during a proof (`droppedByLock`), a scan interrupted and not started again, rotation in a flow), hardening on the Android WebView, TalkBack and VoiceOver passes, the end-to-end flow on a local chain | XM1–XM8 | a summary per platform; the Android half in CI on an emulator | Android here; iOS and VoiceOver on a Mac; WebView2 and Narrator on Windows |
| XP1 **[new]** | Packaging (spec §21), in two parts that do not wait for each other: **XP1-desktop** (Linux, Windows, macOS; after X2 to X4) and **XP1-mobile** (after XM9): build and verify scripts per platform; pinned tools; no signing secret in the repository or in `Dioxus.toml`; **nothing built is published on GitHub**; the licence page | XM9 | the verify script rebuilds a tagged source and reports which hashes match; a scan finds no keystore, password or built artefact in the tree or in CI's uploads | Linux and Android bundles here; Apple bundles on a Mac; Windows bundles on Windows |
| XN1 **[new]** | The native-messaging host for the browser extension's bridge mode (CLI-SDK-0037 (I5); spec §11): the host binary, its manifest with the one extension id, the user's own local socket with owner-only rights, one pairing confirmed in the app, requests bounded and one pending, the review in this app's window whose first line says the origin is claimed and not proven, the refusals of (I3) and (I4), every method off VM §12.15's table refused by name. Desktop only (Linux, Windows, macOS) | X6a, **XP1-desktop only** (the package installs the manifest), VM §12.15 written and reviewed (X6n); `scaas` build only (I2); no mobile task. The Tauri plan's WT8a is the extension's side | a test client speaks the protocol: a typed EIP-712 request shows the review with the origin; `eth_sign`, `personal_sign`, a UA key and a subframe are each refused by name with no review (each test fails if the refusal is removed); a second request while one is pending is refused; a client of another user cannot open the socket; **a client of the same user that speaks to the socket directly, without the host binary**: before pairing it gets `BridgeUnavailable` and no account or connected list, and with a stolen pairing key its request still shows "claimed, not proven" (the test records the residual, it does not pretend to close it); an unconnected origin gets the same one name whether the app is locked or not | Linux here; the other two on their machines |

**Gaps in Dioxus 0.7 on phones, and the smallest native piece for each** (spec §12, §13): an authentication-bound key
store (one Kotlin file; one Swift or Objective-C file if `keyring` is not enough), the secure-screen flag (one call),
share-out (a few lines each), a foreground service during a proof (one small service class), the keyboard and safe-area
insets if the WebView does not report them (one inset read), delivery of a deep link on Android if the event does not
arrive (a few lines in `MainActivity`), push (not built). Camera capture is missing on Linux's WebView only, where the
scanner takes an image file.

What changed in meaning: **X1** takes X0's findings and drops `devtools` from a release; **X2** is six screen tasks
behind the shared components; **X3** stores a profile's platform secret, not "the vault file and the KEK"; **X4** adds
the hardening rows. The mirrors in the Tauri plan (T4a ↔ X2, T5 ↔ X3, T6 ↔ X4) keep their meaning.

## Group F: `app-flutter` (Flutter front-end) [new]

In this repository, directory `app-flutter/`. A mobile front-end (D2). **D36 does not remove it:** Dioxus now serves phones too, and this group stays planned as it is; whether both ship is not decided here (question Q7). F5's screens are VM §12's, written out like X6 when F3 and F4 land. It reaches `app-core-rust`, linked whole, through
flutter_rust_bridge (R9). A frame: each task is written out in full when its dependencies land.

| Task | Work | Depends on | Gate |
|---|---|---|---|
| F1 | Project frame over FRB: Flutter stable and FRB each pinned to one version (FRB the one of R9); the library loaded, its ABI version and feature bits checked at load (`AbiMismatch`), the `vectors` bit off in a release; Linux desktop first, then Android, then iOS | R9 | `flutter test` on Linux; the app starts on Linux; the Android build of the library recorded (D2: Flutter must show FRB builds for Android and iOS) |
| F2 | The view model: Dart models, actions, events and flow states by `app-common/viewmodel/view-model-contract.md` | F1, Qt B10 | one test per screen's flow over a fake core; no name outside the contract |
| F3 | Screens for the vault (create, import with the `short_seed` warning, unlock, lock), accounts and receive, send with review (the decoded transaction shown before `sign`) | F2, R3–R7 | the same test mnemonic gives the same addresses as the Qt front-end; a vault written here opens in the Qt front-end; no signing call other than `sign(chain, unsignedTx)`; Telex and VNI on a real device (D2), recorded in Qt C7's spike report |
| F4 | Chat over `scaas-matrix`, through R9: login, room list, timeline, send, device verification, recovery key (contract section 11.6); an unencrypted room labelled; a Matrix conversation never shown as post-quantum | F2, M2–M5 | M3's two-client test through the Flutter layer; an undecryptable message shown as such |
| F5 | The `scaas` build's screens: UA accounts, `mtx*` review with named fields and job state, PqChat (1:1 first), PqVault, Zether and PQZ balances as two separate fields | F3, F4, R10a–R10c, SDK T20 | a build without `scaas` has no SCaaS symbol; each screen lands with its SDK module's task |

## Group VM: `app-viewmodel` (view-model types, presenter, flow fixtures) [new]

Owner 2026-11-27 (D24, D25, D30; the direction of the SCaaS research `docs/research/2026-11-27-viewmodel-codegen.md` §7):
one Rust crate turns the view-model contract into types and a shared presenter for the flows, so the four front-ends and
the SCaaS terminal UI do not drift apart. In this repository, `app-common/viewmodel/` (toolkit-free). The presenter calls
nothing and holds no key: every effect is run by a driver through the app core or `scaas-sdk`, and the core keeps its own
refusals, so the presenter is never the only guard. X2, F2 and the Tauri plan's T3 build on VM4's generated types once
they exist. **Aligned with the contract of 2026-12-29:** VM3 covers its sections 2 to 11, VM8 its section 12, VM7 replays
every fixture at a wide and a narrow size (contract section 13).

| Task | Work | Depends on | Gate |
|---|---|---|---|
| VM1 | Crate frame `app-viewmodel`: the type rules (amounts and wide integers as strings, no bytes, internally tagged struct variants, `null` never skipped, no secret field); `VM_VERSION: u32`, `vm_features() -> u64` (bits for `scaas`, `pqchat`, `pqvault`, the chat screens, and a test bit a release never has); `vm_load_check(expect_version, need_features)` returning `AbiMismatch` | Qt B10 | `cargo test`, `cargo clippy -- -D warnings`; a type-rule test over every type; a load-check test that fails on a version or bit difference; a two-way name check: the roles, actions, parameters, errors and states parsed from `view-model-contract.md` equal the crate's, a name on one side only fails |
| VM2 | Presenter and fixtures for Send and review: the flow of contract section 6 as a state machine over inputs (actions, effect results, events) and effects; fixtures in `flows/send/*.json` (canonical JSON, a bless variable to record, reviewed in the diff), with the refusal rows (sign before review refused, a field changed after review returns to compose, `Rejected` is not failed) | VM1 | every fixture replays in `cargo test`; mutants on the refusal rows by the mutant-guard rule (ARCH-POS-23), each turns its row red; no secret canary typed during recording appears in a fixture |
| VM3 **[changed]** | The other screens of VM §2 to §11: navigation and back (one fixture set for both form factors: `selection`, `open`, `canGoBack`, no window size), onboarding and unlock, accounts, assets with groups, hidden assets, saved addresses, receive, activity with filters, settings, endpoints, chains, backup, chat (login, room list, conversation, verification) | VM2 | as VM2, per screen; a fixture that holds a size or a pane's visibility fails |
| VM8 **[new]** | The SCaaS screens of VM §12, one fixture directory each (`flows/review`, `profiles`, `ua`, `tokens`, `zether`, `pqz`, `zether-pool`, `pqz-pool`, `tax`, `dex`, `admin`, `pqchat`, `pqvault`, `fee-accounts`, `bridge`), behind the crate's feature bits. Required rows: in flight never an end; a changed payer or quote empties what was shown; **the pools' one figure is computed here and nowhere else: `Spendable`, `liveValue` a `Value`, and for PQZ `apart` none** (mutant fixtures: a `Spendable` note held apart, a `SpendableOlderRoot` note, an `Unverified` amount, a partial spend whose `value` exceeds `liveValue`: each must leave the figure unchanged or lower, and each mutant of the rule turns its fixture red); no default choice of a tax class; a scan only as an action; no notification field in a pool's or a payment's model (a type test); the two pools and the two balances share no type; a view key in no field. The admin entries' table is held here until the SDK lists them, with a both-ways test against the SDK | VM3, R17 | as VM2; mutants on each required row |
| VM4 | Generators and drift check: ts-rs for TypeScript (Tauri and the web), flutter_rust_bridge for Dart, cbindgen for the C header (errors, version, function pointers) with values as named-field JSON text for Qt (D25: the C ABI and JSON, no cxx-qt); Rust directly for Dioxus and the SCaaS terminal UI. One view-model change is one commit: contract text, crate, fixtures, regenerated TypeScript, Dart and header, the version bump | VM1 | CI regenerates and fails on any difference; a version bump test: a serialized change without a bump fails |
| VM5 | The driver in `app-core-rust`: runs the presenter's effects against the app core (and, in the `scaas` build, the SDK) and feeds results back | VM2, R2–R7 | the fixtures replay through the driver over a fake core; no signing call other than `sign(chain, unsignedTx)` |
| VM6 | Replay at the binding level, per transport: Dart through FRB (`dart test`), the C ABI from a QtTest in the Qt repository, the wasm build under `node --test`, the Tauri command handler in a Rust test; the JSON that comes back compared byte for byte | VM4, VM5, R9; Tauri T2 | each harness replays every fixture; a positive control: one altered field in a fixture turns its harness red, recorded |
| VM7 | Replay at the rendering level, per toolkit: Qt (each model's role names equal the generated list; a generic keyed-diff list adapter), Flutter (a widget test per state), React (a Testing Library test per state), Dioxus (a render to text per state). **Each fixture state is rendered at a wide and at a narrow size** | VM6; Qt M6, X2, F3, Tauri T4a | for every fixture state, at both sizes, the screen shows every role the contract lists for it |

The SCaaS terminal UI replays the same fixtures from the SCaaS repository at a pinned `scaas-app` commit (D24): a data
dependency, no Cargo dependency of SCaaS on this repository (D31). That task is planned on the SCaaS side, not here.

## Order and dependencies

```mermaid
flowchart LR
  subgraph QT["Qt plan (Qt repository)"]
    A0; B1b; B2; B3; B4["B4 step 1"]; B5; B6; B8; B9; B10; C4; C7; C8
  end
  subgraph SC["SCaaS"]
    G0["G0: ua-rs-sign merged"]
    NAT["ua-rs-native merged"]
    T3["SDK T3"]; T4["SDK T4"]; T11["SDK T11"]; T19["SDK T19"]; T20["SDK T20"]; T21["SDK T21"]
    V10["pqvault V10"]; PQC["pqchat-core"]
  end
  A0 --> R1 --> R2
  R1 --> R3
  R1 --> R4
  R1 --> R7
  B6 --> R3
  B2 --> R4
  B3 --> R4
  R2 --> R5
  R4 --> R5
  B4 --> R5
  R2 --> R6
  R4 --> R6
  B1b --> R6
  B8 --> R7
  R3 --> R8
  R6 --> R8
  B5 --> R8
  R2 --> R9
  G0 --> R10a
  NAT --> R10a
  T3 --> R10a
  T4 --> R10a
  T11 --> R10a
  T19 --> R10a
  R6 --> R10a
  R10a --> R10b
  R10a --> R10c
  M7 --> R10b
  PQC --> R10b
  T21 --> R10b
  T21 --> R10c
  V10 --> R10c
  R2 --> R11
  M5 --> R11
  A0 --> M1 --> M2 --> M3 --> M4
  M2 --> M5
  R2 --> M5
  M5 --> M6
  R11 --> M6
  B9 --> M6
  B10 --> M6
  M3 --> M7
  PQC --> M7
  X0 --> X1
  R2 --> X1 --> XC1 --> XC2 --> X2
  X1 --> X3
  R6 --> X2
  B10 --> X2
  X2 --> X4
  X2 --> X5
  X2 --> X6
  X1 --> XM1 --> XM9
  X1 --> XM2 --> XM9
  XM1 --> XM0
  XM2 --> XM0
  XM0 --> X6
  X6 --> XM6
  X4 --> XPD["XP1-desktop"] --> XN1
  X6 --> XN1
  XM9 --> XP1
  R9 --> F1 --> F2 --> F3
  B10 --> F2
  R7 --> F3
  F2 --> F4
  M5 --> F4
  F3 --> F5
  F4 --> F5
  R10b --> F5
  R10c --> F5
  T20 --> F5
  R11 --> C8
  R8 --> C8
  M7 --> C4
  X4 --> C7
```

- Nothing in R1–R9, R11–R16, M1–M6, X0–X5, XC1–XC2, XM1–XM5 and F1–F4 waits for SCaaS. R1 and M1 start as soon as Qt A0 is done (its first version is
  written); R3–R7 each wait for the Qt B task that fixes their contract section.
- M1–M4 do not wait for group R; M5 waits for R2, so that the Matrix C ABI ships in the one library.
- X waits for group R (X0 waits for nothing and may run first: it builds no screen). F waits for R9 and Qt B10.
- X5 waits for M2–M5; each part of X6 for the SCaaS row it names and for R17. XM1 and XM2 follow X1; every screen
  task's gate includes the narrow layout from the start, so the mobile shells add platform parts, not screens.
- No code of X, VM or the `scaas` screens before the SCaaS terminal UI runs on SCaaS `dev`.
- R10a, R10b, R10c, M7 and F5 wait for the SCaaS tasks named in their rows. Of those, SDK T3 decides how C++ reaches the SDK
  (Q-B1), which Qt C1 and C8 follow.
- Qt C8 (the two Qt paths) waits for R2–R7 and R11 here; Qt C4 (PqChat in Qt) waits for M7 and R10b.
- Group T (Tauri) waits for R1, R2 and R3–R7 the way group X does; its order is in its own plan.
- Group VM: VM1 waits only for Qt B10 (done) and starts at once; VM5 waits for R2–R7; VM6 and VM7 wait for each
  front-end's binding and screens.

## Decisions recorded here

D1 to D34 are in the Qt repository's `2026-11-17-scaas-app-three-frontends.md`, section 9, which this branch does not
write. These rows are recorded here until that table takes them (and its Vietnamese copy with it).

| Id | Decision (owner 2026-12-29 unless the row says otherwise) | Supersedes | Where it is applied |
|---|---|---|---|
| <a id="d35"></a>D35 | **The view models and the Dioxus front-end are taken or learned from the Status desktop and mobile app** (the Qt fork's upstream, MPL-2.0), read as source, never from screenshots. The contract's text stays in our own words and free of any toolkit, and records per screen which source files it was learned from. Learning (behaviour and structure written again) is the default. A file that a front-end or a crate copies or closely translates stays MPL-2.0, in a file of its own with its notice and attribution, and the plan names it. The Status name, logo, icons, illustrations and other brand assets are never taken | the contract's earlier line "no Status file, text or translation"; it widens D9 and D20 beyond the Qt repository | the contract's Appendix A; the Dioxus spec §6, §7, §13, §22; XC1, XC2 |
| <a id="d36"></a>D36 | **`app-rust` (Dioxus) serves desktop and mobile**: Linux, Windows, macOS, Android and iOS are equal targets of one crate, with one set of view models for both form factors. What is selected and what is open belongs to the contract; which pane is visible belongs to the layout. **Group F (Flutter) is not dropped by this ruling** | "desktop first; mobile is Flutter's" in this plan's group X and in the root README; the part of D2 and D3 that kept Dioxus to the desktop | the contract §2.1, §2.2, §13; the Dioxus spec; XM1–XM9; every screen task's gate |
| <a id="d37"></a>D37 | **The web app renders on the client only; no server-side rendering.** It is a static single-page app: files only, no Node server, no server components, no hydration, no pre-rendering of anything about a user. Nothing the app shows passes through a server of ours. D18 stands (the web and the extension are the React UI's) | nothing; it closes a choice the Tauri plan had left open | [the Tauri plan](2026-11-27-scaas-app-tauri.md) |
| <a id="d38"></a>D38 | **(owner 2026-12-30) The web target and the browser extension come before the Tauri desktop package.** Dioxus covers the desktop (D36), so the React UI is built first for the web and the extension; the Tauri package follows. D17 stands: four front-ends, all built | the order of the Tauri plan's tasks; it closes that plan's question Q-W1 | [the Tauri plan](2026-11-27-scaas-app-tauri.md#order-and-dependencies) |
| <a id="d39"></a>D39 | **(owner 2026-12-30) The end-user dApp moves to scaas-app's React UI.** Screens 1 to 15 of the SCaaS repository's `docs/clients/app.md` are no longer built there; the SCaaS repository keeps only the node console (its screens 16 to 26). In scaas-app every signature goes through the SDK, as on every other screen | the dApp half of `docs/clients/app.md`; it closes the Tauri plan's question Q-W2 | the Tauri plan's overlap table and task T18 |
| <a id="d40"></a>D40 | **(owner 2026-12-30) No fiat value of assets for now: no price source.** The view models carry no price, fiat value or change field | it closes question Q1 below | the contract §5.2; R15 |

## Open questions for the owner

Each has a default that the texts already follow; none blocks a task that is not named.

| Id | Question | Default | Blocks |
|---|---|---|---|
| Q1 | A price source for fiat values (VM §5.2)? | **Closed 2026-12-30 by D40:** none | — |
| Q2 | Fee levels on a native send (VM §6): offered, or one estimate with a cap? | one estimate with the cap | nothing |
| Q3 | Watch-only native accounts (VM §5.1)? | not in this version | nothing |
| Q4 | Public topics screens in the app (the terminal UI has their view models)? | later, written from the terminal UI's names | nothing |
| Q5 | Port the Status app's message-formatting parser (about 1,850 lines of C++, MPL-2.0) for formatted bodies, or write a smaller one? | write our own; port nothing | M10 |
| Q6 | SSO login and QR verification in `scaas-matrix`? | no: password login and emoji verification | M10 |
| Q7 | With Dioxus on phones (D36), do Dioxus and Flutter both ship on mobile, and which is built first? | both stay planned; Dioxus's mobile shells first, since its screens are shared with the desktop | the order of XM and F only |
| Q9 | Does the bridge answer `eth_sendTransaction` for a native EOA (a section 12.1 operation, only for a call the SDK decodes), beside typed data? CLI-SDK-0037 (I3) rules messages only | **no** in the first version: `BridgeMethodRefused` | VM §12.15's table |
| Q8 | Distribution channels per platform (the Dioxus spec §21) | build from source only until a channel is named | XP1's channel part |

The Dioxus spec's own questions (Q-X1 to Q-X5) are in its section 23; the web's are in the Tauri plan.

## Self-check

- D14 → group R, R8 (the cross-check of the two cores); the two Qt paths → R11 and Qt C8.
- D5 / review ruling R10 → group M (Matrix chat in the default build), M7, R10b and Qt C4 (PqChat through the same client).
- Ruling 2 (the four features) → R1, R10a–R10c; ruling 4 (the SDK opens the vault) → R10a; ruling 5 (one runtime, one client,
  one SDK) → M5, R10a–R10c, X1; ruling 6 → M7.
- No task puts a SCaaS kind in backend (a) or (b), and no task opens the seed in the core in a `scaas` build.
- D38, D39 → the Tauri plan (order, overlap table, T18). D40 → the contract §5.2 and R15: no fiat field anywhere.
- D35 → the contract's Appendix A, the Dioxus spec's sections 6, 7, 13 and 22, XC1, XC2. D36 → group X (every screen gate has
  both layouts), XM1–XM9; group F unchanged. D37 → the Tauri plan.
- Every screen of the contract's sections 3 to 12 has a task in group X; every PLANNED mark in the contract names what is
  missing, and that thing is a row of the dependencies table or a task R12–R17 or M8–M11.
