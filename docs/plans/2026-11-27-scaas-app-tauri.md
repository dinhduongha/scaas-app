# scaas-app: Tauri with React front-end: plan

Status: **PLANNED**. Nothing in this file is built. Everything cryptographic these tasks use is `UNAUDITED`.

Group T: the fourth front-end, Tauri v2 with a React + TypeScript UI, and the later web and browser-extension targets of
the same UI. Owner rulings 2026-11-27, recorded as D17 to D20 in the Qt repository's
`docs/superpowers/specs/2026-11-17-scaas-app-three-frontends.md`, section 9:

- **D17:** four front-ends, all built: Qt, Flutter, Dioxus, Tauri with React. Tauri's native side calls `app-core-rust`
  directly (Tauri commands and events), as Dioxus does.
- **D18:** the same React UI also targets the web and a browser extension (Manifest V3) over the SDK's wasm build. That
  path needs an async core with an IndexedDB store (the SCaaS user-profiles spec, `docs/superpowers/specs/2026-11-27-user-profiles.md`
  §5, §7.2 and §13, marks the browser row PLANNED for that reason) and passkey / WebAuthn PRF instead of an OS keychain.
  Those are dependencies; this plan does not build them.
- **D20:** the UI is written from the view-model contract and our own design; no Status file is translated into it.

Ids: T1–T7 are tasks of this file; R, M, X and F are tasks of [2026-11-17-scaas-app-rust.md](2026-11-17-scaas-app-rust.md);
"Qt B10" is task B10 of the Qt repository's plan. The contracts are [`app-common/spec/app-core-contract.md`](../../app-common/spec/app-core-contract.md)
and [`app-common/viewmodel/view-model-contract.md`](../../app-common/viewmodel/view-model-contract.md).

> **For the executing agent:** do the tasks in order. Each task: a failing test first, the smallest change, the test
> green, then stop at the working tree. Commit only when the owner says. No push.

## Shared constraints

- Everything of the group R constraints holds: no SCaaS kind in backend (a) or (b); one backend per chain; variants by
  Cargo features only; the same mnemonic gives the same addresses in every front-end; never edit a pin, a vector or a test
  to go green.
- Directory `app-tauri/` (name proposed): `app-tauri/src-tauri/` (the Rust side, a crate of its own) and `app-tauri/ui/`
  (React + TypeScript). New files carry `SPDX-License-Identifier: LicenseRef-Vegan-Community-1.0`.
- **Pinned versions, each at least 14 days old when pinned:** Tauri v2 crates with `=` in `Cargo.toml`, the Tauri CLI,
  every npm package at an exact version with a committed lockfile and `npm ci`; checked when the task runs (the SCaaS
  research recorded Tauri 2.12.6 of 2026-11-16, old enough from 2026-11-30). No pre-release.
- **The webview is a renderer, not a holder of secrets.** It never receives a key, a seed or a vault passphrase after the
  command that takes it returns; the mnemonic reaches it only to be shown in the backup and creation flows (view-model
  contract section 10) and is dropped from its state when the flow ends. A strict content-security policy: no remote
  script, no remote frame, no `eval`; the app loads only its own bundled assets. Tauri capabilities grant each window
  only the commands and plugins it uses.
- **Named fields across the bridge.** Every command takes one object with named fields and returns one with named
  fields; no packed bytes holding several fields; byte strings `0x` hex, amounts decimal strings, as in the contract.
- **Errors:** each command ends in success or one error name of contract §7 (number and name); the UI maps the name.
- No absolute machine path in a committed file. Docs, identifiers and commit messages in English.
- Rust and npm builds run in the foreground through the memory cap, one at a time.

## Group T

| Task | Work | Depends on | Gate |
|---|---|---|---|
| T1 | Scaffold: `app-tauri/` with Tauri v2, React and TypeScript (Vite as the bundler), versions pinned as above; `src-tauri` depends on `app-core-rust` by path, whole (`native-core` on), and forwards the features `scaas`, `pqchat`, `pqvault`; the process's one tokio runtime is the library's (Tauri's async runtime set to it); the shared `rust-toolchain.toml` | R1, R2 | `cargo build`, `cargo clippy --all-targets -- -D warnings`, `cargo deny` for licences; `npm ci`, `npm run build`, `npm test` (unit test runner, one smoke test); a window opens on Linux (WebKitGTK); the CSP and the capability file are checked by a test that fails on a remote origin or an unused permission |
| T2 | The command bridge over `app-core-rust`: one Tauri command per action of the view-model contract and one Tauri event per contract event, named as the contract names them; TypeScript types generated from the Rust types (a generator such as `specta` or `ts-rs`, pinned) and committed; at load, the library's ABI version and feature bits are checked (`AbiMismatch` refuses to start), the `vectors` bit must be off in a release build | T1, R2 | Rust tests per command over a fake core; a drift test fails when the generated TypeScript differs from the committed file; a command given an unknown or missing field ends in `TxField` or `Argument`, never a default; a release build with the `vectors` bit on refuses to start (a test that can fail: run once with the bit on, red recorded) |
| T3 | The view model in TypeScript by `app-common/viewmodel/view-model-contract.md`: one store per screen, each flow as an explicit state machine with the contract's state names; no screen calls a command except through its store | T2, Qt B10 | one test per screen's flow over a fake bridge, every state and transition of the contract reached; a check that every list role, action, event and state name in the stores is a name of the contract (and the reverse for the native sections) |
| T4 | Native screens: onboarding and unlock (create, import with the `short_seed` warning, unlock, lock), accounts, receive, send with review (the decoded transaction shown before `sign`), activity, settings with the endpoint lists, backup | T3, R3–R7 | the same test mnemonic gives the same addresses as the Qt front-end; a vault written here opens in the Qt front-end and the reverse; no signing call other than `sign(chain, unsignedTx)`; an end-to-end test on Linux through the webview's WebDriver (`tauri-driver`) for create, unlock, receive and send-to-review |
| T5 | Secure storage and the biometric gate: the vault file in the app's data directory; the key-encryption key behind the OS: the OS keychain from the Rust side (`keyring-rs`) or the Tauri stronghold plugin on desktop; the Tauri biometric plugin where it exists (Android, iOS, macOS), else the keychain's own prompt. The vault passphrase is never stored in clear | T1, T4 | a vault written here opens in the Qt front-end; a failed or cancelled biometric check leaves the vault locked; no passphrase or key bytes in any file the app writes (a test scans the data directory after a session) |
| T6 | The webview input test: WebKitGTK (Linux), WebView2 (Windows), WKWebView (macOS), and Android WebView when mobile is opened; Telex and VNI through the OS input method (IBus; the Windows and macOS Vietnamese keyboards; Gboard and Laban Key) in the send form's memo, an account name and the chat composer | T4 | results per webview and input method written to the spike report of Qt C7 |
| T7 | Web and extension spike: the same React UI built for a browser page and for a Manifest V3 extension over the SDK's wasm build. **Blocked** on the async core with an IndexedDB store and on passkey / WebAuthn PRF unlock (D18). The spike records: which native backend runs in wasm32 (Trust Wallet Core's wasm build or the codec compiled to wasm; neither is checked), the extension's service-worker lifecycle against a locked vault, the MV3 no-remote-code rule against the CSP of T1, and the endpoint lists from a page origin (CORS) | the async core, the IndexedDB store, WebAuthn PRF, the SDK's wasm build | a written spike report; no shipped web or extension build until the owner rules on it |

Chat (as the Rust plan's F4: login, room list, timeline, verification, recovery over `app-matrix`) and the `scaas` build's
screens (as F5) are written out in full when T4 lands; they follow sections 11 and 12 of the view-model contract.
Mobile for Tauri is not in this plan: Flutter is the mobile front-end (D2).

## Order and dependencies

```mermaid
flowchart LR
  R1 --> T1
  R2 --> T1
  T1 --> T2 --> T3 --> T4
  R2 --> T2
  B10["Qt B10"] --> T3
  R3R7["R3–R7"] --> T4
  T1 --> T5
  T4 --> T5
  T4 --> T6
  ASYNC["async core + IndexedDB store"] --> T7
  PRF["WebAuthn PRF unlock"] --> T7
  WASM["SDK wasm build"] --> T7
  T6 --> C7["Qt C7 spike report"]
```

- T1–T6 wait for nothing on the SCaaS side. T1 and T2 wait for R1 and R2; T4 for R3–R7, as X2 and F3 do.
- T7 waits for three things that do not exist yet; it stays a spike until they do.

## Self-check

- D17 → T1–T6 (Tauri's Rust side links `app-core-rust` as a crate, commands and events in T2).
- D18 → T7 and its three dependencies; nothing here builds the async core, the IndexedDB store or the PRF unlock.
- D20 → T3, T4: built from the view-model contract; no Status file in this repository.
- Mirrors: T1 ↔ X1 / F1, T3 ↔ F2, T4 ↔ X2 / F3, T5 ↔ X3, T6 ↔ X4.
