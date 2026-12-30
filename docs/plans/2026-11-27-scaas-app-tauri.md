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
- **D35, D36, D37 (owner 2026-12-29;** recorded in [the Rust plan](2026-11-17-scaas-app-rust.md#decisions-recorded-here)**):**
  layouts and behaviour are learned from the Status app's source, written again (D35; D20 stands: no file is
  translated here); Dioxus serves desktop and phones (D36); the web renders on the client only, with no server-side rendering (D37).
- **D38, D39 (owner 2026-12-30;** recorded in the same table**):** the web target and the extension come **before**
  the Tauri desktop package; the end-user dApp of the SCaaS repository's `docs/clients/app.md` (its screens 1 to 15)
  moves to this React UI, and the SCaaS repository keeps only the node console.

Ids: T1–T6 (T4 split into T4a and T4b), T8–T18, WT0–WT9 (WT8 split into WT8a and WT8b), WS1, WS2 and WE1 are tasks of
this file (T7, the web spike, is replaced by them); R, M, X and F are tasks of [2026-11-17-scaas-app-rust.md](2026-11-17-scaas-app-rust.md);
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
  every npm package at an exact version with a committed lockfile and `npm ci --ignore-scripts` (a package that needs an install script is named and reviewed); checked when the task runs (the SCaaS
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
| T2 | The command bridge over `app-core-rust`: one Tauri command per action of the view-model contract and one Tauri event per contract event, named as the contract names them; TypeScript types generated by ts-rs from the `app-viewmodel` crate (owner 2026-11-27, D30; the Rust plan's VM4) and committed; at load, the library's ABI version and feature bits are checked (`AbiMismatch` refuses to start), the `vectors` bit must be off in a release build | T1, R2 | Rust tests per command over a fake core; a drift test fails when the generated TypeScript differs from the committed file; a command given an unknown or missing field ends in `TxField` or `Argument`, never a default; a release build with the `vectors` bit on refuses to start (a test that can fail: run once with the bit on, red recorded) |
| T3 | The view model in TypeScript by `app-common/viewmodel/view-model-contract.md`: one store per screen over the shared presenter's generated types (D30), each flow as the presenter's state machine with the contract's state names; no screen calls a command except through its store; the flow fixtures replayed (the Rust plan's VM6, VM7) | T2, Qt B10, VM4 | one test per screen's flow over a fake bridge, every state and transition of the contract reached; a check that every list role, action, event and state name in the stores is a name of the contract (and the reverse for the native sections) |
| T4a **[T4 split]** | Native screens (React, shared by the Tauri package and the web, so **before WT2**): onboarding and unlock (create, import with the `short_seed` warning, unlock, lock), accounts, receive, send with review (the decoded transaction shown before `sign`), activity, settings with the endpoint lists, backup | T3, T8; R3–R7 for the Tauri bridge, WE1 for the web's default build | the same test mnemonic gives the same addresses as the Qt front-end; a vault written here opens in the Qt front-end and the reverse; no signing call other than `sign(chain, unsignedTx)`; the common gate of the screens below |
| T4b **[T4 split; after the web, D38]** | The Tauri package's end-to-end run of T4a's screens | T4a, T5 | an end-to-end test on Linux through the webview's WebDriver (`tauri-driver`) for create, unlock, receive and send-to-review |
| T5 | Secure storage and the biometric gate, as the Rust plan's X3: what the OS holds is one random platform secret per user profile (the Dioxus spec §12; CLI-UPR-0023), never the passphrase, a seed or a vault key; the profile's files in the app's data directory; the platform secret behind the OS: the OS keychain from the Rust side (`keyring-rs`) or the Tauri stronghold plugin on desktop; the Tauri biometric plugin where it exists (Android, iOS, macOS), else the keychain's own prompt. The vault passphrase is never stored in clear. The option is off by default, and where the store is not bound to its prompt (Linux, Windows) the switch says what the Dioxus spec §12 says: any program of the user's session can then open the profile | T1, T4a | a vault written here opens in the Qt front-end; a failed or cancelled biometric check leaves the vault locked; no passphrase or key bytes in any file the app writes (a test scans the data directory after a session) |
| T6 | The webview input test: WebKitGTK (Linux), WebView2 (Windows), WKWebView (macOS), and Android WebView when mobile is opened; Telex and VNI through the OS input method (IBus; the Windows and macOS Vietnamese keyboards; Gboard and Laban Key) in the send form's memo, an account name and the chat composer | T4 | results per webview and input method written to the spike report of Qt C7 |

Mobile for Tauri is not in this plan: phones are Dioxus's (D36) and Flutter's (group F).

### Chat and SCaaS screens (written out 2026-12-29 from the completed contract)

Files: `app-tauri/ui/src/screens/<name>/` (the store of T3, the React components, their tests); no new command beyond
T2's rule (one per contract action). **The common gate of every row:** every fixture state of the screen renders, in a
Testing Library test, with every role the contract lists and an accessible name on each control (jsdom computes no
layout, so this proves the roles exist); and **in a real engine** (a Playwright component test in headless Chromium and
WebKit) at a **wide** (1280 px) and a **narrow** (360 px) viewport every one of those roles is visible or reachable
and not covered, "reject", confirm and the detail pane by name; every name of the section has an English and a Vietnamese text; text from
another party is rendered as a text node (no `dangerouslySetInnerHTML` anywhere, a lint rule); no secret in a store
(the canary test). The window of a desktop app can be narrow, and the web target runs on phones, so both sizes are
required here too. The layout rules are the Dioxus spec's section 5 (one threshold, list-and-detail, dialog or sheet,
one `back`); the shared components are its section 6, written in React.

| Task | Screen (contract) | Required properties beyond the common gate | Depends on | Gate |
|---|---|---|---|---|
| T8 **[new]** | Shared components and shell, **before T4a's screens are finished and before any row below**: the list of the Dioxus spec §6 in React; the rail and the bottom bar; our own tokens and icons (the same set and licence as `app-rust`) | as the Rust plan's XC1 and XC2 | T3 | a test per component and state; a story page for each (development builds only) |
| T9 **[new]** | Chat: login, recovery, verification (§11.1, §11.4); room list (§11.2); conversation (§11.3) | no token or recovery key in a store; an unencrypted room labelled; the list windowed; an undecryptable message shown as such; a link opens only through the confirmation that shows the whole URL, by the Rust side; Enter sends on a desktop and breaks the line with a software keyboard; no key acts during composition | T8, M2–M5, R13 | M3's two-client test through this layer; a message with markup and a `javascript:` link is inert |
| T10 **[new]** | Chat's message features (§11.5) | each lands with its `scaas-matrix` task (M8–M11) and is absent before | T9 | the fixtures of each |
| T11 **[new]** | User profiles (§12.2); the operation: review, quote, confirm, job state (§12.1) | a hidden profile opened by a typed name only; every named field a line; a fee of 0 shown; a changed payer or quote empties what was shown; in flight never an end; no key confirms by default | T8, R12, R17, VM8 | VM8 `profiles`, `review` |
| T12 **[new]** | UA accounts and registration (§12.3); tokens (§12.4); gas-fee accounts (§12.14) | as the Rust plan's X6b, X6c, X6d | T11 | their fixtures |
| T13 **[new]** | Zether balance (§12.5); PQZ balance (§12.6) | read only on request; two stores that share no type; nothing follows from an amount | T11 | opening and waiting makes no command call (a bridge spy) |
| T14 **[new]** | The Zether pool (§12.7); the PQZ pool (§12.8) | the twelve properties each; one figure; a scan only on its action; no notification; the view key in no store and never through the webview: the Rust side writes the file | T13; WS1's answer | VM8 `zether-pool`, `pqz-pool` |
| T15 **[new]** | Taxed payment and invoice (§12.9) | no default selection; an invoice makes no request; a bound never as one figure | T14; `scaas-qr`'s image layer for the camera | VM8 `tax` |
| T16 **[new]** | DEX (§12.10); token administration (§12.11) | as X6j, X6k | T11 | their fixtures |
| T18 **[new; D39]** | What the moved dApp has and the view-model contract lacks, **the contract first**: a token catalogue browser (factory versions and a token's views), the passkey and recoverable-account flows (create a `webauthn-p256` UA or a `SmartKeyAccount`, add a key or an origin, guardian, backup status, "find my account"), the minimal approvers (`msig`) registration, funding a meta account. Each becomes a section of the contract (written by its writer, reviewed), then a screen here and in group X | each is the SDK's call and its review; nothing signs outside the SDK; a passkey's relying-party id is the deployment's, never a constant | T11, T12; the contract's new sections | their fixtures, both sizes |
| T17 **[new]** | PqChat (§12.12); PqVault (§12.13) | as X6l, X6m: never mixed with Matrix rooms; two chain fields; a secret field a placeholder until its reveal | T9, T11, R10b, R10c | VM8 `pqchat`, `pqvault`; the canary test |

## The web target (D18, D37): tasks in place of the spike T7

**D37 (owner 2026-12-29):** the web app renders on the client only. It is a **static single-page app**: a set of
files. No Node server, no server components, no hydration, no pre-rendering of anything about a user; nothing the app
shows passes through a server of ours. The files can be served by any static host, from a local folder, or packed into
the extension. D18 stands: the web and the extension are this React UI over the SDK's wasm build.

### What exists in SCaaS (`dev` at `c54b7b65d`, read 2026-12-29; the SDK re-read 2026-12-30 at `sdk-client-calls` `bf44cdb79`; all `UNAUDITED`)

| Piece | State |
|---|---|
| The SDK's wasm binding | **BUILT**: feature `wasm` (wasm-bindgen over the async API), `clients/scaas-sdk/src/wasm.rs`, `bindings/js` with the package entry `bindings/js/web/index.js` |
| Custody of both pools' secrets in the browser | **BUILT** for the Zether pool and the PQZ pool (`src/wasm/custody.rs`; the SDK doc's "pool secrets in the browser") |
| `pqchat-transport` on wasm32 | **Builds** (CLI-MTX-0011 says so); it is the trait and its conformance test, no Matrix crate |
| The browser rules for signing | **SPECIFIED** (CLI-SDK-0037): the web build and the extension sign only through the SDK; the extension's key host; re-opening from a session key in `storage.session` on Firefox and Safari; the accepted passkey residual |
| KDF bounds in a browser | **SPECIFIED**: the profile's Argon2id memory is bounded to 256 MiB on mobile and in a browser |

### What is missing, who owns it, in order

| # | Missing piece | Owner component | Why it is needed | Order |
|---|---|---|---|---|
| W-a | An async core of `scaas-profile` with an IndexedDB store (the native one is synchronous over files and an OS lock) | SCaaS: `scaas-profile` / the SDK's `user-profile` (PLANNED there) | profiles, seeds, settings and the Matrix store key in a browser | 1 |
| W-b | Passkey / WebAuthn PRF unlock of a profile, with the passphrase always as the other way | SCaaS: `scaas-profile` + the SDK (the vault's PRF unlock of a seed is built natively; the profile's browser path is not) | no OS keychain in a browser | 2, with W-a |
| W-c | The SDK's browser store and the one-holder rule without an OS lock (Web Locks) | SCaaS: `scaas-sdk` (PLANNED) | two tabs over one profile | 2 |
| W-d | `scaas-matrix` on wasm32: `matrix-sdk` with `js` and `indexeddb`, its store opened with the profile's store key | SCaaS: `scaas-matrix` (CLI-MTX-0011, PLANNED) | chat on the web | 3 |
| W-e | A native-chain backend on wasm32 for the default build's accounts (the transaction codec or Trust Wallet Core compiled to wasm; neither is checked) | this repository: `app-core-rust` / `app-common`; **task WE1** | native accounts without the `scaas` build | 3; not needed by a `scaas`-only web build, where the SDK signs |
| W-f | `pqchat-core` and `pqvault-core` on wasm32 | SCaaS: each core (not checked in `dev`) | PqChat and PqVault on the web | 4 |
| W-g | CORS on the endpoints of a chain profile's lists: a page can only read a node, a gateway or a homeserver that allows its origin | each endpoint's operator; the node's and the gateway's CORS rule is SCaaS's (`docs/node/gateway.md`); a public RPC that refuses is simply not usable from a page | every read and send | checked in WT1, per endpoint |
| W-h | The view-model crate's presenter on wasm32 and a driver over the SDK's JS binding instead of `app-core-rust` | this repository: `app-viewmodel` (VM4 gives the types; the driver is new); **task WT0** | the same flows without Tauri commands | 1 |

### Tasks

| Task | Work (required properties) | Depends on | Gate |
|---|---|---|---|
| WT0 **[new; was W-h]** | The presenter on wasm32 and the web driver: `app-viewmodel` built for wasm32; a driver that runs its effects against the SDK's JS binding (and WE1's backend in the default build) in place of `app-core-rust`, enforcing the read kinds and the one clock a profile exactly as R17 does | VM2, VM4, VM5 (the same effect list) | the fixtures replay through it under `node --test`; R17's clock test passes against it |
| WE1 **[new; was W-e]** | Native accounts on wasm32 for the default build's web: first a written check of which backend compiles to wasm32 and passes the vectors (the transaction codec, or Trust Wallet Core's wasm build), then that backend behind the app-core contract's calls | R3–R6 | the contract's vectors pass in wasm32 under `node --test`; the same mnemonic gives the same addresses as the Qt front-end. A `scaas`-only web build does not wait for it |
| WS1 **[new; early spike]** | **Whether a proof fits a browser, measured before any pool screen:** a page with no UI loads the built wasm binding in a dedicated worker and runs each proving operation, a scan over a stated number of notes and the profile's key derivation, in Chromium, Firefox and Safari, on a desktop and on a phone's browser | WT1's build only (the binding is built; test fixtures give the keys) | a run summary with browser, device, time and peak memory per operation; **an operation that does not fit wasm32 goes to the SCaaS owner with the numbers before T13, T14 and WT3**. Timing runs are asked for first |
| WS2 **[new; early spike]** | **Where the SDK lives in the extension:** an MV3 service worker is stopped by the browser after a short time and, in Chromium, cannot start a dedicated worker. The spike tries the SDK in an extension page and in an offscreen document, with the re-open of CLI-SDK-0037 (I1) on Firefox and Safari | WS1 | a written answer per browser with a transfer proved in the chosen host; WT8b follows it |
| WT1 **[replaces T7's first half]** | The static build: the same React UI built by Vite into files only (`app-tauri/ui` with a `web` target). Properties: no server code in the tree; no network request at load other than the app's own files; a bridge with the same command names as T2, backed by the wasm driver (WT0); integrity on what the page loads: the `integrity` attribute on every script and style of the first document, and for what that attribute does not reach (a worker's script, the wasm a script fetches) a `fetch` with an `integrity` value before use; a strict CSP whose one exception is `'wasm-unsafe-eval'` (needed to compile the wasm), in a meta tag and in a headers file for hosts that take one. A meta tag cannot set `frame-ancestors`: where no header is possible the boot's frame check refuses to run inside a frame. **The files and their wasm are never served from GitHub Pages or a release asset** (ARCH-POS-0027); the CORS answer of every endpoint in the bundled lists recorded | T2, T3, WT0 | the build output holds only static files (a test lists them); loading the page with the network recorded shows only same-origin requests; the fixtures replay through the wasm driver under `node --test` (VM6) |
| WT2 | Profiles in the browser: W-a and W-b behind the same view-model names (§12.2), with `unlockKind` `passkey`. Properties: the passphrase always works; nothing secret in `localStorage`, `sessionStorage`, a cookie or the Cache API; IndexedDB holds only sealed items; the page asks for persistent storage and says what was answered | WT1, W-a, W-b | a profile made, locked, opened by passkey and by passphrase in a headless browser; a scan of every store after a session finds no canary |
| WT3 | **Proving in a Web Worker**: every proof, key derivation and scan runs in a dedicated worker with the SDK's wasm; the page stays responsive; the secret stays in the worker that holds the SDK and is never posted to the page. Properties: one SDK instance per profile, in one worker; `proving` cannot be cancelled and reports no invented progress; the memory a proof needs in wasm32 (a 4 GiB address space, less on phones) was measured first by WS1 and is measured again here through the app | WT2, WS1 | a transfer of each family proves in the worker in Chromium, Firefox and Safari; a run summary with time and peak memory; an operation that does not fit is a finding with numbers |
| WT4 | **The web's lifecycle; a tab closed or put to sleep during a proof or a scan.** Properties: `visibilitychange` to hidden and `pagehide` are `appBackgrounded` (revealed secrets dropped at once, the lock clock started), visible again is `appForegrounded` (locks when the time away is over the setting; a running proof holds it off up to `provingLockHoldMinutes`, a manual lock wins and ends the flow in `droppedByLock`); the idle lock runs in the worker that holds the SDK, so a throttled page timer cannot delay it; nothing was signed before the proof ended, so a closed tab loses only the work; a signed operation's send is resumed by the SDK at the next open and is never drawn as failed; a scan is not started again by the app at return; a `beforeunload` notice only while `proving` or `sending`; a frozen background tab's state on return is what the SDK kept | WT3 | a hidden tab past the setting is locked on return, and one mid-proof is not until the bound; a headless test closes the page mid-proof and mid-send: after reopening, no operation is shown that was not signed, and the signed one is `inFlight` |
| WT5 | **Two tabs over one profile.** Properties: one holder a profile (a Web Lock named by the profile id; `ProfileBusy` in the second tab, with "use the other tab"); no shared worker that would let two pages drive one SDK; a tab that crashed releases the lock | WT2, W-c | two pages in one browser context: the second gets `ProfileBusy`; after the first closes, the second opens |
| WT6 | **Storage evicted or cleared.** Properties: the app says at every open whether storage is persistent; a missing profile is reported as missing, never as a first run that silently makes a new one over a remembered name. **Lost for good without the user's own backup:** every seed and imported key (so every account and every fund they control), the pools' secrets that are not derived from a seed, the Matrix session and its keys (messages unreadable without the recovery key), the app's lists and settings, the sellers' read marks. **Restored from chain state after the words are typed again:** UA accounts and their registrations, token and confidential balances, the pools' notes by a scan on the user's request (where the note's secrets derive from the seed or the user kept the opening), PqChat sessions and messages (state-only recovery), PqVault vaults and items. The backup flow and the profile's export are offered before the first value is received | WT2 | a test clears the origin's storage: the next open reports the loss and offers import and restore, and creates nothing by itself |
| WT7 | Chat, PqChat and PqVault on the web: W-d, then W-f, behind T9, T10 and T17's screens | WT2, W-d, W-f | M3's two-client test in two browser contexts |
| WT8a **[replaces T7's second half; bridge mode first, CLI-SDK-0037 (I5)]** | The extension (Manifest V3) **without keys**: it injects the provider in the top frame only and forwards each request to the installed desktop app by native messaging; the keys stay in the native SDK. Properties, each with a test that fails when the refusal is removed: `eth_sign` and `personal_sign` are refused (I3); a UA key is never asked to sign a message a page chose (I3); a native EOA signs typed EIP-712 data only, with a decoded review; no provider in a subframe (I4); the asking origin is set by the extension and is the first line of the review; the review is drawn in the desktop app's window, never in the page; no remote code ; the screens, the methods answered and every refusal's name are the contract's section 12.15; the extension id is fixed by a key in its own manifest | **the contract's section 12.15 (reviewed), the Dioxus desktop app with the Rust plan's XN1** (its native-messaging host), so X6a and XP1 there; not the Tauri package | the extension loads unpacked in Chromium and Firefox against a running desktop app: a typed request from a test page shows the review with the origin; the four refusals each tested; an origin the user has not connected, and every origin before pairing, gets the one name `BridgeUnavailable` whether the app is not running, locked or open, and nothing is queued |
| WT8b **[after WT8a]** | The wasm key host in the extension: the same static files packed, the SDK in the host WS2 chose (an extension page or an offscreen document, never the service worker alone), re-open after suspension by (I1); the review and the other screens of the contract's section 12.15 (pairing is then the extension's own unlock; connected origins, the pending notice) in the extension's own window. WT8a's properties and tests hold unchanged | WT8a, WT1–WT5, WS2 | a transfer is proved inside the extension in Chromium and Firefox; the four refusals; the host being stopped mid-review signs nothing; after a suspension the re-open asks for no passphrase before the idle lock and for it after |
| WT9 | The web's own layout pass: every screen at the narrow size in a phone's browser, with the software keyboard, Telex and VNI (Gboard, the iOS keyboards), safe areas | T8–T17, WT1 | the Dioxus spec §14's table for the mobile browsers, in the spike report |

No shipped web or extension build until the owner rules on it (D18's standing condition), and none of WT2 to WT8b starts
before its SCaaS piece exists.

### What a web page that holds keys can and cannot promise

Said plainly, because users will be told this on the page itself.

- **A static host still delivers the code at every load.** Whoever controls the host, its account, its DNS or a TLS
  certificate for its name can serve changed JavaScript to one user, once, and take the passphrase and the keys at the
  next unlock. Nothing in the page can detect that, because the page is what was replaced. This is the standing
  weakness of every web wallet and it is not removed by anything below.
- **A strict CSP** stops injected markup or a compromised dependency from loading or sending to another origin. It does
  nothing against a changed file from our own origin.
- **Subresource integrity** pins the scripts and styles the first document names. It does not cover a worker's script
  or the wasm a script fetches: those are fetched with an `integrity` value by our own code, which is only as good as
  the script that does it. The first document itself has no integrity check: whoever replaces it replaces the hashes
  too.
- **Reproducible builds and published hashes** let anyone verify that a given set of files is the build of the tagged
  source, and let a careful user or a watcher compare what the host serves with it. They protect only those who check,
  and only at the moment they check. Reproducibility of this build is an aim and is **unmeasured**.
- **A service worker** that pins the files after the first load would narrow the window to the first visit and to
  updates, at the cost of a second thing that can be wrong; it is not in D37's "files only" in spirit unless the owner
  says so (question Q-W3; default: none).
- **Self-hosting and the local file:** the same files served by the user's own host, or opened from disk where the
  browser allows the needed APIs, move the trust to the user. The verify script is the tool for that.
- **The extension improves this in one respect:** its code is installed once, as a package the store signed and the
  browser pins until an update, and MV3 forbids remote code. A hostile update is still possible (through the store
  account), but it is one event for everyone, visible and reviewable, not a silent per-user swap. The extension does
  not help against a hostile other extension with host permissions over a page (the residual CLI-SDK-0037 accepts).
- **The desktop and phone apps** are stronger still: installed code, the operating system's key store, no page origin.
  The web page should say so and offer them for larger values.
- Not affected by any of this: the contracts check every write themselves. A changed page can steal keys and sign as
  the user; it cannot make a relayer forge or alter a signed operation.

### Overlap with the SCaaS repository's app (`docs/clients/app.md`)

That document specifies a React single-page app, "console and dApp" (CLI-APP-0001 to CLI-APP-0028; **SPECIFIED, not
built**): screens 1 to 15 are the end-user dApp over `clientkeys` and extension wallets, screens 16 to 26 the node
console over the admin API. **D39: screens 1 to 15 move here; the SCaaS repository keeps 16 to 26.** Where each moved
screen lands, and what is still to write:

| # in `app.md` | Screen | Lands in (contract section, task) | Still to write, or not carried over |
|---|---|---|---|
| 1 | Home, chain and signer picker | yes: destinations, chain profiles (§2, §12.3) | scaas-app has no extension-wallet signer: keys are the profile's, through the SDK |
| 2 | Wallet | yes (§5, §12.3) | — |
| 3 | Send / Pay | yes (§6, §12.4, §12.1) | the review is the SDK's field list |
| 4 | Intent status | yes: the job's state (§12.1) and Activity | — |
| 5 | Accounts and keys | yes (§12.2, §12.3) | passkey UA and `SmartKeyAccount` creation, guardians, "find my account": the smart account's entries are §12.4; **the passkey and recoverable-account flows are T18** |
| 6 | Token catalogue | partly: listed and `unlisted` tokens (§5.2) | **the catalogue browser is T18** |
| 7 | Create token | yes, as an admin entry (§12.11) | — |
| 8 | Wrap / unwrap | yes (§12.4) | — |
| 9 | Rate and guardian | yes, as admin entries (§12.11) | the Safe JSON export is not carried over: the review and the SDK's signature replace it |
| 10 | Sui coin type enable | waits | non-EVM operations are PLANNED in the SDK; the screen is written when they exist |
| 11 | Fund meta account | partly (`wrapToUa`, §12.4) | the rest is T18; the non-EVM rows wait for the SDK |
| 12, 13 | DEX markets, market | yes (§12.10) | cancel-all and the polling of depth are not carried over (no signature without a review; reads are the user's) |
| 14 | Zether | yes (§12.5), and the pools and taxed payments, which `app.md` does not have | — |
| 15 | Settings | yes (§9) | — |
| 16 to 26 | Console (login, overview, chains, tokens, lanes, namespaces, jobs, peers, policy, gossip, DEX homes, API keys, users, audit, metrics) | **not moved**: an operator's tool over the admin API | stays in the SCaaS repository |

**Not carried over, by this repository's rules:** the extension-wallet signers (EIP-6963, Keplr, Freighter and the
others) and the `clientkeys` family adapters as a second signing path: here keys are the user profile's and every
signature is the SDK's. `clientkeys` stays the JS reference for vectors. The dApp's guards that do not depend on its
signer (the URL guard, the frame check, the chain identity checks, the lookalike check on a recipient) are properties
of WT1 and of the SDK's chain profiles.

Not in `app.md` and in scaas-app: user profiles, native accounts of other chains, PQZ, both pools, taxed payment,
PqChat, PqVault, Matrix chat, gas-fee accounts.

## Open questions for the owner (this plan)

Q-W1 (the web before the Tauri package) and Q-W2 (the dApp moves here) were answered on 2026-12-30: D38 and D39.

| Id | Question | Default | Changes if answered otherwise |
|---|---|---|---|
| Q-W3 | A service worker that pins the app's files after the first load? | no | WT1 |
| Q-W4 | Where the static files are hosted and who controls that host's account and DNS | not chosen; nothing is hosted until it is. Fixed already: never GitHub Pages or a release asset (ARCH-POS-0027) | any shipped web build |

## Order and dependencies

```mermaid
flowchart LR
  R1 --> T1
  R2 --> T1
  T1 --> T2 --> T3 --> T4a --> T4b
  R2 --> T2
  B10["Qt B10"] --> T3
  R3R7["R3–R7"] --> T4a
  T3 --> T8 --> T9 --> T10
  T8 --> T11 --> T12
  T11 --> T13 --> T14 --> T15
  T11 --> T16
  T9 --> T17
  T11 --> T17
  T1 --> T5
  T4a --> T5 --> T4b
  T4a --> T6
  T3 --> WT1 --> WT2 --> WT3 --> WT4
  WT0 --> WT1
  WT1 --> WS1 --> WS2
  WS1 --> WT3
  WS1 --> T13
  T4a --> WT2
  WE1 -. "the web's default build only" .-> T4a
  WT2 --> WT5
  WT2 --> WT6
  WT2 --> WT7
  XN1["Rust plan XN1: native-messaging host in the Dioxus desktop app"] --> WT8a --> WT8b
  WT5 --> WT8b
  WS2 --> WT8b
  WT1 --> WT9
  WT8a -. "D38: the package after the web" .-> T5
  T12 --> T18
  WA["W-a, W-b: async profile core, IndexedDB, PRF"] --> WT2
  WD["W-d, W-f: scaas-matrix and the app cores on wasm32"] --> WT7
  T6 --> C7["Qt C7 spike report"]
```

- **Order (D38):** T1–T3 and T8 (the scaffold, the bridge, the stores, the shared components), WT0, WT1 and the two
  spikes WS1 and WS2; then T4a and the screens T9–T18 with the web target WT2–WT7 and WT9 as their pieces allow; then
  the Tauri desktop package: T5, T4b, T6. The screens are one React code base; what waits is the package, its key
  storage and its WebView tests.
- **The extension and CLI-SDK-0037 (I5).** Bridge mode comes first, and it needs an installed native app. That app is
  the **Dioxus desktop app** (group X with XN1), which exists before the Tauri package, so D38's order holds: WT8a
  (the extension without keys) follows the Dioxus desktop app and precedes the Tauri package; WT8b (keys in the
  extension's wasm) comes after WT8a. What D38 cannot mean is an extension before any desktop app exists: the web
  **page** (WT1–WT7) can come first, the extension cannot.
- T1–T6 and T8–T10 wait for nothing on the SCaaS side beyond `scaas-matrix`, which is built. T1 and T2 wait for R1 and
  R2; T4a for R3–R7, as X2 and F3 do. T11–T17 wait for R17 and VM8 and for the SCaaS rows their tasks name.
- WT1 waits only for this repository's WT0. WT2 onward wait for SCaaS pieces that do not exist yet.
- As everywhere in this repository: no code before the SCaaS terminal UI runs on SCaaS `dev`.

## Self-check

- D17 → T1–T6 (Tauri's Rust side links `app-core-rust` as a crate, commands and events in T2).
- D18 → WT0–WT9, WS1, WS2, WE1 and the SCaaS pieces W-a to W-g, each with its owner; nothing here builds the async core, the IndexedDB store
  or the PRF unlock.
- D20, D35 → T3, T4a, T8: built from the view-model contract and the layouts learned from the Status app; no Status file
  and no brand asset in this repository.
- D37 → WT1 (files only) and the section on what a web page can promise.
- Every screen of the contract's sections 11 and 12 has a task (T9–T17), each with both sizes in its gate.
- D38 → the order above: T1–T3, T8, the web, then T5, T4b, T6. CLI-SDK-0037 (I5) → WT8a before WT8b, on the Dioxus
  desktop app's XN1; (I3), (I4) → WT8a's refusals; (I1) → WS2, WT8b. D39 → the overlap table and T18.
- Mirrors: T1 ↔ X1 / F1, T3 ↔ F2, T4a ↔ X2 / F3, T5 ↔ X3, T6 ↔ X4, T8 ↔ XC1 / XC2, T9 ↔ X5, T11–T17 ↔ X6.
