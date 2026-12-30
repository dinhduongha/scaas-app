# View-model contract

What each kept screen of scaas-app shows and does, the same for every front-end: Qt, Flutter, Dioxus, and Tauri with
React (and, later, that React UI on the web and in a browser extension), on a desktop and on a phone alike. A front-end
has "done a screen" when it shows every role of the screen's lists and values, offers every action, handles every event
and follows the flow's states as written here. Nothing below names a toolkit type: a **list** is an ordered collection of
records, each record has named **roles**; a **value** is one named field; an **action** takes named parameters and ends
in a result or one error name; an **event** arrives from the core without being asked for.

Status: **SPECIFIED** (task B10 of the Qt repository's plan, completed 2026-12-29 by the Rust plan's group VM text).
No front-end implements it yet. Every section carries its own tag: **SPECIFIED** (the core or SDK call it stands on
exists or is specified by its own contract), **PLANNED** (something below it is missing; the section says what).
Nothing is BUILT. Everything cryptographic behind it is `UNAUDITED`.

**Sources.**

- Byte formats, error names and rules of the native half are those of [the app-core contract](../spec/app-core-contract.md)
  (cited as "contract §n"); this text adds no format of its own except the account list of section 3.
- The SCaaS half (section 12) names calls of `scaas-sdk`, `pqchat-core`, `pqvault-core`, `scaas-matrix` and
  `scaas-profile` as they are in the SCaaS repository: the SDK and `scaas-qr` at branch `sdk-client-calls`, commit
  `bf44cdb79` (read 2026-12-30, being merged into `dev`), the other crates at `dev` `c54b7b65d` (read 2026-12-29); and
  the rules of its `docs/decisions/` (cited by id, for example `CLI-TUI-0035`). "In `dev`" below means in those trees.
  A name that is in neither is marked PLANNED with what is missing.
- Screen scope is decision D4 of the Qt repository's spec `2026-11-17-scaas-app-three-frontends.md`.
- **The Status desktop app** (MPL-2.0), read as source at upstream commit `0c1b85ece5`, which is also the commit the Qt
  fork branched from; the fork changed none of the files read. Owner 2026-12-29 (D35, recorded in
  [the Rust plan](../../docs/plans/2026-11-17-scaas-app-rust.md#decisions-recorded-here)): the view models are taken or
  learned from that app, which already has chat and asset management. This text stays in our own words and names no
  toolkit; [Appendix A](#appendix-a-what-was-learned-from-the-status-app) records per screen the source files it was
  learned from, what was taken and what was left out and why. Where a front-end or the crate would copy or closely
  translate a file, that file stays MPL-2.0 in a file of its own with its notice (Appendix A.3). No Status name, logo
  or brand asset is used anywhere. Screenshots were not used.
- The SCaaS terminal UI's view models (`clients/scaas-tui/src/vm/`, branch `scaas-tui` at `77e2733a2`, not compiled
  against `dev` yet): [Appendix B](#appendix-b-the-terminal-uis-view-models) lists where the names agree and where
  they differ.

## 1. Conventions — SPECIFIED

- **Ids.** Chains, environments and error names are the contract's (contract §1, §7). A seed is named by its `seedId`
  (contract §2.1 `id`), an account by its `accountId` (section 3). In the `scaas` build a chain is also named by the
  SDK's chain-profile key (`chainProfile`), an account row by the SDK's `AccountInfo.id`, an operation by its `op` id.
- **Names.** Roles, values, actions, events and states are camelCase here. A binding may spell them in its language's
  convention (`payNo` ↔ `pay_no`); the words are the same.
- **Amounts** are decimal strings in the smallest unit, as in the contract (§5.1). A front-end formats them for display
  by placing the decimal point on the string; it never computes with floating point and never sends a formatted string
  back to the core. An amount that is not known is a named state, never `0` and never an empty string.
- **Errors.** Every action ends in success or exactly one error name: contract §7 for the native half, the SDK's or an
  app core's code (`code()`, CLI-SDK-0013) in section 12. A front-end maps each name to a message; it never shows the
  raw text of a lower layer except a node's `detail`, framed as text from the node and shown only on the user's
  request. No message shows a secret, a mnemonic word, a passphrase, a URL credential or a token.
- **Warnings** come back beside a success and must be shown where this text says: `short_seed` (contract §2.3), the
  non-ASCII BIP-39 passphrase warning (contract §2.3), the unencrypted-room label and "Matrix encryption is not
  post-quantum" (contract §11.1), "pending, not failed" (contract §6.5), `imported_key` (CLI-SDK-0013).
- **Lock.** "Locked" means every seed is locked (contract §2.4). While locked, `derive` and `sign` end in `Locked`;
  screens that need them show the unlock screen first and return to where they were after it. A view model that holds
  something decrypted for the user (a balance, a note, a vault item, a revealed word) drops it when its seed or its
  user profile locks; nothing decrypted outlives the lock in any model.
- **Build marks.** A section or row marked **`scaas` build only** exists only when the build has the SCaaS feature; a
  default build has no such screen, no hidden entry to it and no stub of it. `pqchat`, `pqvault`, `zether`, `pqz`,
  `dex` and `admin` are marked the same way where a `scaas` build may leave one out.
- **Environment.** One value for the whole app, `mainnet` or `testnet` (contract §1). Switching it reloads every list
  below; it never changes a seed or an account record.
- **Named parameters.** Every action takes named parameters and returns named fields. No action takes packed bytes
  holding several fields, a digest to sign or calldata. The only byte values are one crypto object each (a key, a
  proof, a ciphertext, a signature), and none of those is a role of a list.
- **A fee of 0 is a normal value**, shown as `0`, never hidden and never replaced.
- **No EIP-7702.** No screen offers a delegation; an account whose code is a delegation designator carries the mark
  `delegated` and its warning (section 12.3).

### 1.1 Text the app did not write — SPECIFIED

A room name, a message body, a token's name and symbol, an invoice's reference, a node's `detail`, a vault item's
title, a member's display name: all are another party's text. A view model carries such a value as **inert text**: a
front-end draws it as plain text (no markup, no link made live, no HTML), bounded in length, with control characters
and bidirectional overrides shown as visible escapes, so that it changes no other line of the screen. A role that may
carry formatted text says so by name (`bodyFormatted`, section 11.3) and is then a list of typed spans, never HTML.

### 1.2 Reads the user asks for — SPECIFIED

Four kinds of read exist, and a view model says which each of its reads is:

| Kind | When it runs | Examples |
|---|---|---|
| `auto` | when the view opens, on a core event, or on a bounded interval | native balances, the room list, an operation's state |
| `onRequest` | only on the user's action on that screen; never at open, on an interval, on an event or in the background | a breach check, a DEX read, an admin read |
| `onRequestClocked` | as `onRequest`, and the next control that asks a node becomes live on the profile's 10-second clock, never at the read's return (CLI-TUI-0037) | every read of the pools' and the taxed payment's views that asks a node and that the user can repeat or continue (CLI-TUI-0037 (1)): a pool's scan, replay and view scan; the import of an opening; a page of a sent list; a page of a received list; the read of what is owed and of its next step; the PQZ pool's availability. By this contract's own choice also the read of a confidential balance (sections 12.5, 12.6), whose duration follows the amount |
| `openingRequest` | **made by a view when it opens, at most once for each such read in one opening of the user profile**; sent at the profile's clock boundary (below), never at once while a clocked step is running; never repeated by a timer, an event or a second opening of the view. The same read asked again by the user is `onRequestClocked` | the PQZ pool's `availability` (section 12.8); the Zether pool's `loadReference` at the first opening of the pool's screens of a chain (section 12.7; the SDK also holds it to once a process) |

For `onRequestClocked` the view model carries `nextRequestAt` (a monotonic-clock time, a multiple of 10 s from the
read's request) and `waitingSeconds`; a control that asks no node, cancel and leaving the view are live at once.
**There is one clock for the open user profile**, shared by every view and every kind of clocked read: while the step
of one clocked read is running, every control of every view whose act asks a node waits for the same boundary (the
next page, the same read again, another clocked read, an operation's preparation), and so does a view's own opening
request. An `openingRequest` is the one request a client sends at the boundary by itself (CLI-TUI-0037 (5)); it starts
a step of the same clock like any clocked read. Every action of sections 12.5 to 12.9 that asks a node says which
kind it is; one that names none is a defect of this text, not `auto`.

### 1.3 Nothing follows from a decrypted value — SPECIFIED

**Scope:** the two anonymity pools, the two confidential balances, the taxed confidential payment and PqVault (sections
12.5 to 12.9 and 12.13): values that another party chose or that the chain holds encrypted.

There, no view model has a field that a scan's result, an imported opening, a match or a decrypted value fills and that
a service outside the device reads, and no action is started by one: no request, write, message, receipt, notification,
badge, sound, log line that leaves the device, or timer (ARCH-POS-0013; CLI-TUI-0035 (4), CLI-TUI-0036 (6)). What
follows a decrypted value is always the user's own act.

**Chat has its own rule, and it is not this one.** A chat exists to show that a message came:

- **Matrix** (section 11): `unread`, `mentions` and the destination's badge are counts inside the app. A read receipt
  is sent only by the user's act of reading with public receipts on (`setPublicReceipts`); a push only as section 11
  and CLI-MTX-0008 allow.
- **PqChat** (section 12.12; CLI-PQC-0019): a session row carries `unread`, a count kept on the device only; **no
  receipt of any kind is written for a PqChat message**, on a chain or in a room; the count joins the in-app badge;
  a push only on the user's opt-in, `event_id_only`, with no sender and no session name. Nothing is decrypted before
  the session is accepted and the seed is unlocked, so a pending session and a locked seed show no count.

## 2. Navigation, panes and back — SPECIFIED

Top-level destinations, in this order: **Accounts**, **Activity**, **Chat**, **Settings**. Onboarding replaces them
until the vault holds at least one seed. Send, Receive and Backup open from Accounts and Settings as flows over the
current screen. The destinations and their order are fixed; where they are drawn (a side bar, a drawer, a bottom bar) is
the layout's. In the `scaas` build the SCaaS screens open from an account row (section 12), not from a fifth
destination. Every screen of the Status app outside D4 (communities, browser, market, home page, ENS, stickers,
keycard, swap, buy, collectibles, traffic dashboards) is absent; nothing links to it.

### 2.1 One contract for both form factors — SPECIFIED

Owner 2026-12-29 (D36): one view model serves the desktop and the phone. There is no second view model of a screen for
a narrow window. The contract holds **what is selected and what is open**; a layout decides **what is visible**.

| Belongs to the contract (the same on every form factor, replayed by the fixtures) | Belongs to a layout only |
|---|---|
| `destination` (one of the four, or `onboarding`) | whether the destinations are a side bar, a drawer or a bottom bar |
| per destination, `selection`: the selected account, room, session, vault, seed, activity row, by id | which pane of list and detail is on screen; split widths; a swipe position |
| `open`: the ordered stack of what is open over the destination (a detail, a flow, a dialog), each entry a named state of its screen | whether an open entry is drawn as a side pane, a pushed page, a centred dialog, a bottom sheet or a full-screen page |
| `canGoBack` and the action `back` | the gesture or key that asks for it (the system back button, a swipe from the edge, Esc, a header button) |
| a flow's state (section 6: `compose`, `quote`, `review`, …) | the progress indicator's shape |
| `layoutClass`: never. The core does not know the window's size | `narrow` or `wide`, safe-area insets, the keyboard's inset, touch sizes |

- **Selection is by id, never by index**, and survives a list that is read again or reordered. A selection whose row is
  gone is cleared.
- **`back`** pops the last entry of `open`; with `open` empty it clears the destination's `selection` (the detail closes,
  the list stays); with nothing selected it does nothing in the view model, and the layout may then leave the app as the
  platform expects. `back` out of a flow before `signing` is `cancel` (section 6); during `signing` and `broadcast` it is
  refused (`canGoBack` false). A dialog that holds a secret field is closed by `back` and its field is cleared.
- A wide layout that shows list and detail side by side still has the same `selection`; a narrow layout shows the
  detail when `selection` is set and the list when it is not. Neither writes a "which pane" value into the view model.
- A layout never changes shared state as a side effect of a gesture. (The Status app clears a shared "members list
  shown" preference when a pane is swiped away on a phone; that mixing is not taken.)
- **Dialogs** are entries of `open` like any other. Whether one is drawn as a sheet from the bottom edge is the layout's
  rule over the window's size, never a value of the contract.

### 2.2 Platform events the view model takes — SPECIFIED

The core receives three inputs from every platform's shell, the same on all: `appBackgrounded`, `appForegrounded`
(with the monotonic time away) and `appWillTerminate`. What follows is one rule for every front-end:

- `appBackgrounded` starts the auto-lock timer (section 9.2) and marks every screen that shows a secret
  (section 10 `reveal`, a revealed vault field, the recovery key) as closed: the secret is dropped at once, not at
  return.
- `appForegrounded` locks if the time away exceeds `autoLockMinutes`, and the event `locked` follows.
- A proof, a scan or a key derivation that the platform interrupts ends in its own error or stays in flight as the SDK
  says (section 12.1); no view model invents an end for it.

<a id="lock-and-proof"></a>**A lock and a running operation** (the one statement of this rule; the front-end specs link here):

1. **A running proof holds off the idle lock, up to `provingLockHoldMinutes`** (a constant of the build, not a setting:
   30, a placeholder until the phone measurement of the Rust plan's XM0), counted from the proof's start. While a flow
   is in `proving`, neither idle time nor time in the background locks the profile before that bound.
2. **Only the user's own lock of the app** (`lockProfile`, `switchProfile`) ends a running proof, at once.
3. **A lock of the device is `appBackgrounded`, not a lock of the profile:** every revealed secret and every typed
   secret drops at once and the cover is drawn; what the proof needs stays until the proof ends or the bound is
   reached. The system's lock screen guards the app meanwhile.
4. **When the proof ends** in front, the idle clock starts afresh from that moment (`autoLockMinutes` from the end,
   not from the last input before it). When it ends while the app is away or the device is locked, the finished
   operation waits at its review, behind the device's unlock, **until the bound of rule 1 counted from the proof's
   start**; if the user has not returned by then, the profile locks and the operation is dropped (rule 5).
5. **What a lock of the profile drops, by name.** Where the flow carried no signature (a lock in `proving`, in
   `review`, or at the bound), the prepared operation is dropped: the flow ends in the note `droppedByLock`, shown
   after the unlock on the screen the flow started from, saying that nothing was signed; the form is empty (it could
   hold a plaintext amount). **Once a signature exists** (a registration's per-write review, a pool plan's later
   step, a signed write not yet sent) a lock never reads "nothing was signed": the flow ends as section 12.3's third
   outcome, with the signatures made, the writes sent and their states, and the writes dropped; a pool's step that
   was owed stays owed, as the SDK keeps it, and is started again by the user. An operation already sent is a job and
   is not touched by a lock.

## 3. Account list — SPECIFIED

Owner 2026-11-27 (D22; contract §10 point 6): the accounts that exist are not secret and are not in the vault. They live in `accounts.json` beside
`vault.json`, written with the same write rule (temporary file, `fsync`, rename, `fsync` of the directory; mode `0600`).

```json
{
  "format": "scaas-app.accounts",
  "v": 1,
  "accounts": [
    {"id": "<uuid>", "seedId": "<uuid>", "chain": "evm", "index": 0, "name": "Main"},
    {"id": "<uuid>", "seedId": "<uuid>", "chain": "bitcoin", "index": 0, "type": "p2wpkh", "name": "Savings"},
    {"id": "<uuid>", "seedId": "<uuid>", "chain": "polkadot", "index": 0, "substrateChain": "polkadot", "junction": "", "name": "Dot"}
  ]
}
```

| Field | Rule |
|---|---|
| `format`, `v` | exactly `"scaas-app.accounts"` and `1`; anything else `VaultVersion` (the vault's error names serve this file too) |
| `id` | UUID, lower case, unique, never reused |
| `seedId` | the `id` of a seed in `vault.json`; an account whose seed is gone is listed as "seed removed" and can only be deleted |
| `chain`, `index` | contract §1 and §3; an index a chain does not allow is `IndexUnsupported` |
| `type` | `bitcoin` only: `p2wpkh` (BIP-84, the default) or `p2tr` (BIP-86) |
| `substrateChain`, `junction` | `polkadot` only: the Substrate chain whose SS58 prefix the address uses (contract §3.1 step 7), and the optional junction path, empty by default |
| `name` | 1 to 64 Unicode scalar values, NFC, no control characters |

An unknown field is `VaultFormat`. The file holds no address: addresses are derived again at unlock and compared with
nothing stored, so a wrong BIP-39 passphrase simply shows other addresses (contract §2.3). Environment is not a field: an
account exists in both environments. **The order of `accounts` is the order shown**; `moveAccount` (section 5.1)
rewrites the array, so the order needs no field.

In the `scaas` build the SDK's keystore names the accounts (`account accounts`, `AccountInfo`); section 12.3 says how
the two lists meet in one screen.

## 4. Onboarding and unlock — SPECIFIED

The first screen while the vault has no seed, and the unlock screen after.

**Values:** `vaultExists` (bool), `seeds` (list, below), `environment`.

**List `seeds`:** `seedId`, `label`, `words` (12 to 24), `shortSeed` (bool), `locked` (bool), `backupPending` (bool: the
words were never confirmed, section 10).

**Actions:**

| Action | Parameters | Result | Errors |
|---|---|---|---|
| `generateMnemonic` | — | 24 words, held by the core; the front-end receives them only to show them once (section 10) | `Internal` |
| `createSeed` | `label`, `vaultPassphrase`, `confirmedWords` (the words the user typed back, section 10) | `seedId` | `VaultFormat` (label), `VaultIo`, `MnemonicInvalid` (a typed-back word wrong) |
| `importSeed` | `label`, `mnemonic`, `vaultPassphrase` | `seedId`, warning `short_seed` for 12 to 21 words | `MnemonicInvalid`, `VaultFormat`, `VaultIo` |
| `unlock` | `seedId`, `vaultPassphrase`, `bip39Passphrase` (may be empty) | nothing; warning when `bip39Passphrase` is not ASCII | `VaultOpen`, `VaultParams`, `VaultVersion`, `VaultFormat`, `VaultIo` |
| `unlockAll` | `vaultPassphrase`, `bip39Passphrase` | the `seedId`s it opened; the others stay locked | as `unlock`, per seed |
| `lock` | — | nothing | — |
| `passphraseHint` | `vaultPassphrase` | `length` ok or not, and `score` 0 to 4 as a hint that blocks nothing. Called by the user's act (leaving the field, or submit), never per key | — |

**Events:** `locked` (the core locked every seed: the user asked, or the idle or background rule of section 2.2 fired).

**Flow states:** `start` → (`create` | `import` | `unlock`).
`create`: `chooseLabel` → `setPassphrase` (typed twice, a strength hint) → `showWords` → `confirmWords` → `done`.
`import`: `chooseLabel` → `enterWords` (the `short_seed` warning shown before continuing) → `setPassphrase` → `done`.
`unlock`: `chooseSeed` (or "all") → `enterPassphrase` → optional `bip39Passphrase` (a separate, plainly labelled field:
"an empty one opens your main accounts; another opens a different set") → `done`.
Any state can go `back` to the previous one; `cancel` returns to `start` and the core forgets every word it holds for the
flow. A wrong vault passphrase stays in `enterPassphrase` with `VaultOpen`. After `done` the app shows Accounts.

Rules:

- `enterWords` takes one field per word; a pasted phrase is split over the fields. **The words reach the view model
  once, with the action**: no role holds a word, a prefix or a per-word state while they are typed, and the action's
  answer names the positions that are not words of the list. Suggestions from the BIP-39 list are a front-end's own,
  allowed only where its field can offer them without the typed value entering its view-model state or its bridge
  (a native field's completer); a WebView front-end offers none.
  The words are never suggested by, learned by or sent to the platform's keyboard: the fields are marked as secret
  input where the platform has such a mark.
- The passphrase rule is a minimum length and equality of the two entries; composition (upper, lower, digit, symbol) is a
  hint only and blocks nothing.
- Creation asks for the words back before the seed exists (`confirmWords`); a seed made elsewhere and imported has
  `backupPending` false.

The platform biometric gate (a key-encryption key behind the OS) is a front-end option over `unlock`: it never stores the
vault passphrase in clear and never replaces the `VaultOpen` check (the per-toolkit table of the Qt repository's spec, section 5).
A stale platform key fails as a wrong passphrase does and falls back to typing it.

## 5. Accounts and assets

### 5.1 Accounts — SPECIFIED

**List `accounts`** (section 3, plus derived roles): `accountId`, `seedId`, `seedLabel`, `chain`, `name`, `address`,
`balance` (decimal string, smallest unit, **or absent** before the first good read: never `0` for unknown), `symbol`, `decimals`, `balanceState` (`loading` | `fresh` | `stale` | `failed`),
`balanceError` (an error name when `failed`), `balanceAsOf` (the block or time of the last good read, shown when
`stale`), `shortSeed` (from the seed), `seedRemoved` (bool), `canSign` (false while its seed is locked or removed).

**Values:** `environment`, `locked`, `filter` (`chains`, `seedIds`, `query`: a substring of the name or address).

**Actions:**

| Action | Parameters | Result | Errors |
|---|---|---|---|
| `addAccount` | `seedId`, `chain`, `index`, `name`; `type` (`bitcoin`), `substrateChain` and `junction` (`polkadot`) | `accountId` and its address | `Locked`, `ChainUnknown`, `IndexUnsupported`, `JunctionInvalid`, `BackendUnavailable`, `VaultIo` |
| `renameAccount` | `accountId`, `name` | nothing | `VaultFormat`, `VaultIo` |
| `removeAccount` | `accountId` | nothing; the seed is untouched | `VaultIo` |
| `moveAccount` | `accountId`, `position` | nothing; the array of section 3 is rewritten | `VaultIo` |
| `refreshBalances` | `accountId` or all | nothing; results arrive as events | — |
| `copyAddress` | `accountId` | the address string, for the clipboard | `Locked` |
| `setFilter` | the filter values | nothing | — |

**Events:** `balanceUpdated` (`accountId`, `balance` or absent, `balanceState`, `balanceError`), `accountsChanged`. A first
read that fails gives `failed` with `balance` absent (a fixture of VM3).

A balance read goes through the chain's endpoint list (contract §6). `EndpointAllFailed` or `EndpointNoMajority` shows the
last known balance as `stale` with the error named and `balanceAsOf`, never as zero. A balance that arrives for an
account the list does not hold yet is kept and applied when the account appears.

### 5.2 Assets of an account — PLANNED (default build), SPECIFIED (`scaas` build, EVM)

The tokens an account holds on its chain, beside its native balance.

**List `assets`** (for one `accountId`, or for a group of accounts the filter names): `assetKey`, `groupKey`, `chain`,
`tokenId` (the token's address or id on that chain; empty for the chain's coin), `symbol`, `name` (both inert text,
section 1.1), `decimals`, `amount` (decimal string, or absent), `amountState` (`loading` | `fresh` | `stale` |
`unknown` | `failed`), `amountError`, `marks` (list of `native`, `unlisted`), `hidden` (bool), `position`.

**List `assetGroups`** (the same token over several chains, shown as one row that opens into its per-chain rows):
`groupKey`, `symbol`, `name`, `decimals`, `total` (the sum of its `fresh` rows as a decimal string, present only when
every row has the same `decimals` and none is `unknown` or `failed`; otherwise absent and the rows are shown apart),
`rows` (the `assetKey`s, one per chain and account).

**Values:** `sort` (`name` | `amount` | `position`), `sortOrder`, `showHidden` (bool), `asOfBlock` per chain.

**Actions:** `refreshAssets` (`accountId`), `setSort` (`sort`, `sortOrder`), `openAsset` (`assetKey`: its detail, with
the token's id whole and its mark).

**Events:** `assetsChanged` (`accountId`, `chain`).

Rules:

- **`assetKey`** is (`chain`, `tokenId`, `accountId`). **`groupKey`** is the cross-chain id the app's pinned token data
  gives a token, else the `assetKey`'s own (`chain`, `tokenId`): a token is never grouped by its symbol, which anyone
  can copy.
- **`unlisted`** marks a token that is not on the reviewed list of the app's pinned data for that chain (fail closed:
  no list, every token is `unlisted`). An unlisted token is drawn with its mark before its name, never with a logo of a
  listed token, and is hidden by default (section 5.3).
- A token whose amount could not be read is `unknown` with the reason, never `0`. Placeholder rows are shown only
  before the first answer.
- The chain's coin is the first row of its chain and cannot be hidden.

What stands below it:

| Build | Reads | State |
|---|---|---|
| `scaas`, an EVM chain profile | the SDK's `wallet balances` (`Balances`: `block`, `native`, `tokens`) and `wallet tokens` (`TokenInfo`: `address`, `name`, `symbol`, `decimals`, `listed`, `display`), the factory's index where the chain profile has one | in `dev`; the terminal UI's `balances` view model is this section for one account and one chain |
| `scaas`, another family | the SDK's reads of that family (`soroban`, `solana`, `near`, `algorand`, `aptos`, `sui` features) | reads in `dev`; no token list shape common to the families yet: **PLANNED** |
| default | nothing: the app-core contract has native balances only ("a token list per chain is a later row") | **PLANNED**: contract rows for a token list per chain (pinned data with a reviewed list and cross-chain ids), a token balance read per family, and a token transfer shape in contract §5.1 |

**No fiat value** (owner 2026-12-30, D40 of [the Rust plan](../../docs/plans/2026-11-17-scaas-app-rust.md#decisions-recorded-here)):
the app has no price source. No role holds a price, a fiat value or a change, and no screen shows a total in a currency.
Reason: a price request tells a third party which tokens a user holds, and no price source is among the app's endpoint
lists. Should a later ruling add one, it enters as its own endpoint list with the roles `fiatValue` and `fiatState`
(`unavailable` is a state, never a value of 0: the Status app cannot tell an unknown price from a price of 0, which is
the defect to avoid).

### 5.3 Asset preferences: hidden tokens and order — PLANNED

**Values and actions:** `setAssetHidden` (`groupKey`, `hidden`), `moveAsset` (`groupKey`, `position`), `setShowUnlisted`
(bool, default false), `resetAssetPreferences`. **List `hiddenAssets`:** as `assetGroups`.

Rules: a preference is per user profile and per environment, holds no amount, and is kept in the profile's settings
(`scaas-profile`), not in `accounts.json`. The default for a token never seen is: visible if listed, hidden if
`unlisted`, last position. There is no spam verdict of the app's own: the reviewed list is the only signal, and hiding
is the user's. Missing below it: a named settings item for these preferences in `scaas-profile` (PLANNED, the Rust
plan's R12).

### 5.4 Saved addresses — PLANNED

**List `savedAddresses`:** `savedId`, `name`, `chain`, `address`, `environment`, `note` (inert text).

**Actions:**

| Action | Parameters | Errors |
|---|---|---|
| `saveAddress` | `name`, `chain`, `address`, `note` | `AddressInvalid` (not an address of that chain and environment), `Argument` (the name taken in this environment; the address saved already; the address is one of the user's own accounts) |
| `updateSavedAddress` | `savedId`, `name`, `note` (the address is fixed once saved) | `Argument` |
| `removeSavedAddress` | `savedId` | — |

Rules: a name is 1 to 24 scalar values, unique within an environment; the list is bounded (256 rows). In the `scaas`
build a saved address may be a UA id (`chain` = `ua`). A saved address is a label for the user's eyes: it is never a
reason to skip the review of a send. Kept per user profile in the profile's settings; missing below it as in 5.3.

## 6. Send and review — SPECIFIED

A flow from an account. The review shows the transaction **decoded from the bytes the core will sign**, never from the form.

**Flow states:** `compose` → `quote` → `review` → `signing` → `broadcast` → (`pending` | `included` | `final` |
`failed` | `rejected`), with `back` from `quote` and `review` to `compose`, and `cancel` before `signing`.

**Values in `compose`:** `fromAccountId`, `to`, `amount` (decimal string), `memo` (`cosmos` only), and per chain the
options of the contract's unsigned transaction a user may set: `createAccount` (`stellar`), `bounce` (`gram`). A
`bitcoin` send always returns change to a `change = 1` address of the same account; the user does not choose it.

**List `recipients`** (what the `to` field offers, three groups, searched by prefix of name or address): `group`
(`recent` | `saved` | `own`), `name`, `address`, `chain`. `recent` is built from this app's own sent rows (section 8).

**Values in `quote`** (filled by `quote`, from the chain's endpoints): the fee fields of the chain's unsigned transaction
(contract §5.1: `maxFeePerGas` and `maxPriorityFeePerGas`, `gasLimit`; for `bitcoin` the chosen `inputs` and the explicit change
output, the fee being inputs minus outputs; the Cosmos `fee`; and so on), `feeTotal` (smallest unit of the fee's asset), `feeAsset`, `nonceOrSequence`, `expiry` where the chain has one,
`quoteWarnings` (below), `quoteSerial` (moves with every new quote).
For `polkadot` the `era` defaults to **mortal, period 64 blocks** (owner 2026-11-27, D21; contract §10 point 5a); the
review shows it.

**Actions:**

| Action | Parameters | Result | Errors |
|---|---|---|---|
| `validate` | `fromAccountId`, `to`, `amount` | nothing | `AddressInvalid`, `AmountInvalid`, `ChainUnknown` |
| `quote` | the compose values | the quote values above, and an `unsignedTx` handle | `EndpointAllFailed`, `EndpointNoMajority`, `TxField` |
| `review` | the `unsignedTx` handle | `decoded`: the named fields of the unsigned transaction as the core will sign them (contract §5.1), plus `chain`, `environment`, `from` | `TxField`, `TxTypeRefused` |
| `sign` | the `unsignedTx` handle, after `review` | `txId` (computed locally), held signed bytes | `Locked`, `TxField`, `BackendUnavailable`, `ScaasKindRefused` |
| `broadcast` | `txId` | per endpoint: `accepted`, `refused` (reason) or `unreachable`; merged `Sent` or `Rejected` | `BroadcastRejected` (not a verdict) |

**`quoteWarnings`** (names, shown beside the quote; none of them signs or sends anything):

| Name | When | Effect |
|---|---|---|
| `insufficientBalance` | `amount` above the account's `fresh` balance | `review` is not offered |
| `insufficientForFee` | `amount` + `feeTotal` above the `fresh` balance of the fee's asset | `review` is not offered |
| `balanceStale` | the balance the two checks above would need is `stale`, `loading` or `failed` | shown; the checks are not made and `review` stays offered: the chain decides |
| `recipientIsOwnAccount` | `to` is one of `accounts` | shown |
| `recipientNeedsFunding` | the chain creates the destination and the amount is below what that needs (`stellar`, `polkadot`'s existential deposit) | shown |

**Events:** `txState` (`txId`, `pending` | `included` | `final` | `failed`, block, confirmations; `failed` only from a
decisive read at a final block, contract §6.5). `rejected` is the flow's end when every endpoint refused the
broadcast: nothing was sent, no `txId` exists, no row joins Activity and no `txState` follows; it is never drawn as
`failed`.

Rules:

- `sign` is reachable only from the `review` state of the same handle; a changed field after review returns to
  `compose`. Any change of a compose value voids the quote; an answer to an older `quote` is dropped (`quoteSerial`).
- **The review is complete before confirm is live:** the view model holds `reviewLinesShown` (the set of lines of
  `decoded` and of the quote that a layout has drawn uncovered) and `confirmLive`, true only when every line was shown
  for this `quoteSerial`, a settle interval of 500 ms has passed since the last one appeared, and the confirming input
  arrived after that. A layout that scrolls reports which lines it drew; input queued before the review appeared never
  confirms.
- An amount with more decimals than the asset has, or with a separator the chain's form does not allow, is
  `AmountInvalid`; the field is never trimmed for the user.
- A fee of 0 is a normal value, shown as such. After `Rejected` the screen says the transaction may
  still land and offers no automatic re-send; after `Sent` it says it may never land (contract §6.5). A transaction is
  "failed" only when a decisive read at a final block says so; until then it is "pending".
- **Fee levels** (`feeLevel`: `low` | `medium` | `high` | `custom`) are **PLANNED**: the contract's `quote` returns one
  fee; a suggestion per level needs a row in contract §6 per chain.

In the `scaas` build the same flow is served by the SDK for `evm` and `hedera` (`EvmTx`) and for Soroban's native send
(`soroban_prepare_native_send`); its job states are then those of section 12.1 (`landed`, `reverted`, `inFlight`).

## 7. Receive — SPECIFIED

**Values:** `accountId`, `chain`, `address`, `environment`, `qrPayload` (the address, or the chain's URI form where one is
standard: `bitcoin:`, `ethereum:` with the chain id), `addressWarning` (Bitcoin: "send only Bitcoin"; GRAM: the
bounceable or non-bounceable form; Polkadot: the Substrate chain whose prefix the address uses), `addressGroups` (the
address in groups of four characters for reading aloud, never shortened).

**Actions:** `selectAccount` (`accountId`), `nextAddress` (`bitcoin` only: the next unused receive index), `copyAddress`,
`shareAddress` (hands the address text to the platform's share action; PLANNED on the platforms whose shell has one).

No action signs or reads a node except `nextAddress`'s use check. An account whose seed is locked shows its address
only if the address was derived in this session; otherwise the screen asks for the unlock (the file holds no address,
section 3). In the `scaas` build a UA row's receive view is section 12.3's, and its QR is the `scaas-qr` `receive`
payload (**PLANNED**: the crate `clients/scaas-qr` holds the format core of a `pay-request` only; the `receive` kind
and the image layer are not built).

## 8. Activity — SPECIFIED

**List `activity`:** `txId`, `accountId`, `chain`, `direction` (`out` | `in` | `self`), `counterparty`,
`counterpartyName` (from `savedAddresses` or `accounts`, else absent), `amount` (or absent where the chain's read
does not give it), `symbol`, `fee` (or absent: an incoming row's fee is often not known), `state` (`pending` | `included` | `final` | `failed`, as section 6), `time` (block time when known, else the time the
app sent it), `explorerUrl` (from the environment's settings, or empty).

**Values:** `filters` (`accountIds`, `chains`, `states`, `directions`, `counterparties`, `from`, `to`, `period`),
`filterDirty` (bool), `hasMore`, `loading`, `loadError`, `newRowsAvailable` (bool), `incompleteHistory` (per chain: the
endpoints do not keep the history asked for).

**Actions:** `setFilters` (the filter values), `clearFilters`, `loadMore`, `refresh`, `showNewRows`, `openTx` (`txId`:
the decoded view of section 6).

**Events:** `activityChanged` (rows added or updated).

Rules:

- Outgoing rows come from what this app sent (its own record of `txId`s); incoming rows from the chain's endpoints where the
  chain offers a history read. A row in `pending` never turns into "failed" by a timer.
- An empty filter field means "all"; selecting every value of a field, or deselecting the last one, is the empty field.
  `period` is one of `all`, `today`, `yesterday`, `thisWeek`, `lastWeek`, `thisMonth`, `lastMonth`, `custom` (then `from`
  and `to`), by the device's local day.
- A change of filters starts a new read; a page that answers an older filter or an offset the list no longer has is
  dropped. Rows that arrive above the place the user is reading set `newRowsAvailable` and do not move the list;
  `showNewRows` does.
- A selected row stays selected by `txId` while the list changes under it.

## 9. Settings — SPECIFIED

### 9.1 Endpoint lists

Contract §6. Per (chain, environment):

**List `endpoints`:** `url` (shown without its credential), `host` (the URL's host alone: no userinfo, port, path or
query; an internationalised name in its ASCII form), `class` (`default` | `named` | `discovered`), `label`,
`authName` (the name of the environment variable or file holding the credential, never its value), `lastResult`
(`ok` | an error name | unknown), `decides` (bool: the first of the list under `failover`).

**Values:** `readPolicy` (`failover` | `strict_majority`), `chainUid` (shown when pinned), `tolerance` (how many
endpoints may fail or disagree under the policy with this list's length, as a sentence the core gives).

**Actions:**

| Action | Parameters | Errors |
|---|---|---|
| `addEndpoint` | `chain`, `environment`, `url`, `label`, `authName` (optional) | `EndpointScheme`, `Argument` (a duplicate) |
| `removeEndpoint` | `chain`, `environment`, `url` | `EndpointListEmpty` (the last one) |
| `moveEndpoint` | `chain`, `environment`, `url`, `position` | — |
| `setReadPolicy` | `chain`, `environment`, `readPolicy` | `Argument` (strict majority with one endpoint or without a pinned `chainUid`) |
| `testEndpoint` | `chain`, `environment`, `url` | the chain identity check's result: `ok`, `unreachable`, `wrongChain` (it names another chain), `EndpointScheme` |
| `resetToDefaults` | `chain`, `environment` | — |

Every consumer of a chain's RPC takes this list (ARCH-POS-0015): reads fail over by default and never mix nodes within
one read; `strict_majority` is the option; a write sends the same signed bytes to the endpoints.

### 9.2 App

**Values and actions:** `environment` (`setEnvironment`), `language` (`setLanguage`: `en`, `vi`), `theme` (`setTheme`:
`light`, `dark`, `system`), `autoLockMinutes` (`setAutoLock`; applies to idle time and to time in the background,
section 2.2), `biometricUnlock` (`setBiometricUnlock`, where the platform has it; off by default. CLI-UPR-0023, the owner's ruling:
everyone enrolled on the OS account, and where the store is not bound to a prompt every program of the user's session,
opens a profile whose platform unlock is on, an accepted risk that the switch states; it never opens a seed or an
imported key that carries its own passphrase, which is only typed), `clipboardClearSeconds` (how long a
copied address stays before the app clears it; `0` is never), `about` (version, ABI version, build features, licences,
including the MPL-2.0 notice of any derived file, Appendix A.3).

A change that could weaken the protection of the profile (turning the lock off, lengthening it, turning biometric
unlock on) needs the profile's passphrase typed (CLI-UPR-0026).

### 9.3 Seeds

**List `seeds`** as section 4. **Actions:** `renameSeed` (`seedId`, `label`), `changeVaultPassphrase` (`seedId`, `old`,
`new`; errors `VaultOpen`, `VaultIo`), `removeSeed` (`seedId`, after the seed's label is typed, and typed a second time
when `backupPending`; its accounts are listed as "seed removed"), `backupSeed` (section 10).

### 9.4 Chains

**List `chains`:** `chain`, `name`, `environment`, `shown` (bool: the user's filter for the account and asset lists),
`nativeSymbol`, `explorerUrl`. **Action:** `setChainShown` (`chain`, `shown`). Hiding the last shown chain shows all
again. A chain has no "active" switch beyond this filter and no limit on how many are shown.

## 10. Backup — SPECIFIED

Showing the words of a seed again, and the confirmation at creation.

**Flow states:** `intro` (what the words are, that anyone holding them holds the funds) → `reauth` (the seed's vault
passphrase; not needed in creation) → `reveal` (the words, numbered, shown only while the user holds the screen open;
no copy action) → `verify` (the user types back four words chosen at random by position) → `done`.

**Actions:** `revealWords` (`seedId`, `vaultPassphrase`): the words for display only; errors `VaultOpen`. `verifyWords`
(`seedId`, `positions`, `words`): ok or `MnemonicInvalid`. `cancel`: the core forgets the words.

The words never reach a log, the clipboard or any storage; the screen is marked secure where the platform allows it,
so the system does not capture it, and `appBackgrounded` (section 2.2) ends `reveal` at once. `intro` carries the
warning `captureRisk` where the shell cannot mark the screen secure or a screen-sharing session is known to be active.

## 11. Chat (Matrix) — every build

Contract §11. Ordinary Matrix chat, end-to-end encrypted by Matrix (Olm / Megolm). Every conversation screen says that this
encryption is not post-quantum where it describes protection. Stands on `scaas-matrix` (BUILT in SCaaS `dev`,
`matrix-sdk` 0.20.0); each part below says which of its calls exist.

### 11.1 Login — SPECIFIED

**Values:** `loginState` (`loggedOut` | `discovering` | `loggingIn` | `loggedIn` | `restoring`), `userId`, `deviceId`,
`homeserver`, `syncState` (`ok` | `failing`).

**The login belongs to the open user profile** (owner 2026-11-27, D33). Each profile has its own Matrix login, session,
store, keys and device id; nothing is shared between profiles, and no screen shows one profile's rooms or messages in
another. Switching profiles closes the current client first: every chat list is emptied and `loginState` becomes
`loggedOut`; when the next profile opens, its own session is restored (`restoring`) or its login screen is shown.

**Actions:** `discover` (`homeserverUrl`; `EndpointScheme`, `MatrixLogin`), `loginPassword` (`userId`, `password`;
`MatrixLogin`, `MatrixProfileBusy`), `logout` (`MatrixSession`). `loginSso` (opens the system browser; `MatrixLogin`)
is **PLANNED**: `scaas-matrix` has `login_password` only.

**Events:** `loginStateChanged`, `sessionInvalid` (`MatrixSession`: back to `loggedOut`), `syncStateChanged`.

Lock of the vault does not log out of Matrix (contract §11.3). **While the vault is locked, chat stays available**
(owner 2026-11-27, D23): Matrix chat needs no seed. Locking the user profile closes the Matrix client, whose store key is
a sealed item of the profile (D26, contract §11.4); the next open of the profile shows `restoring`. A front-end that
wants chat hidden behind the app's own lock offers that as a separate setting, off by default.

`scaas-matrix`'s error names beyond contract §7 (`MatrixRoom`, `MatrixRoomKind`, `MatrixProfileBusy`,
`MatrixPushHidden`, `MatrixDeviceUnverified`, `MatrixArgument`) are used here by name; their numbers are appended to
contract §7 by the Rust plan's R13.

### 11.2 Room list — SPECIFIED

**List `rooms`:** `roomId`, `name` (inert), `lastEventText` (inert, or "undecryptable"), `lastEventTime`, `unread`
(count), `mentions` (count of unread events that name the user; **PLANNED**: `RoomRow` has `unread` only), `invited`
(bool), `encrypted` (bool), `verification` (`verified` | `unverified` | `changed`), `kind` (`direct` | `group`), `muted`
(**PLANNED**).

**Values:** `unreadTotal`, `mentionsTotal` (for the Chat destination's badge; a muted room adds to neither, a mention in
it adds to `mentionsTotal`), `roomFilter` (`query`).

**Actions:** `createDirect` (`userId`; the room is encrypted from its first event; `MatrixSend`), `openRoom` (`roomId`),
`acceptInvite` (`roomId`; `MatrixRoom`), `leaveRoom` (`roomId`), `markRead` (`roomId`, `eventId`), `markUnread`
(`roomId`: kept unread until the user reads it again; **PLANNED**), `setMuted` (`roomId`, `until`: a time, or forever, or
off; **PLANNED**).

**Events:** `roomsChanged`.

Rules: order is by `lastEventTime`, newest first, invites above rooms. A room that carries a PqChat session's envelopes
is never in this list and its invite never among these invites (CLI-PQC-0019 G1; `MatrixRoomKind`). `markRead` is sent
as a private receipt unless the user turned public receipts on (`setPublicReceipts`, default off); typing notices are
off unless turned on (`setTypingNotices`); presence is never sent (CLI-PQC-0019 G2).

### 11.3 Conversation — SPECIFIED

**List `timeline`** (paged, newest last): `eventId`, `sender`, `senderName` (inert), `senderDevice`, `time`, `body`
(inert), `state` (`sending` | `sent` | `failed`), `decryption` (`ok` | `undecryptable`), `deviceVerification`
(`verified` | `unverified` | `changed`), `kind` (`text` | `notice` | `pqchatNeedsScaasBuild` | `other`), and the layout
hints `startsGroup` (bool) and `startsDay` (bool).

**Values:** `hasOlder`, `loadingOlder`, `firstUnreadEventId` (where the "new messages" line sits when the room opens;
cleared when the user sends), `draft` (per room, kept while the profile is open: text, and the reply or edit it
belongs to), `composerLimit` (the longest text a send takes).

**Actions:** `loadOlder` (`roomId`), `sendText` (`roomId`, `text`; `MatrixSend`), `retrySend` (`eventId`), `setDraft`
(`roomId`, `text`), `jumpTo` (`roomId`, `eventId`: pages until the event is held, then selects it; **PLANNED** with
replies).

**Events:** `timelineChanged` (`roomId`, inserted and updated rows), `timelineGap` (`roomId`: events were missed and
the list is read again).

Rules:

- An undecryptable event is a row with `decryption = undecryptable`, never an empty or missing row. In the default build a
  `net.scaas.pqchat.v1` event is a row of kind `pqchatNeedsScaasBuild`, never shown as a message. An unencrypted room carries
  a label on the conversation header.
- **A send is echoed at once** as a row in `sending` with a local id; when the homeserver answers, the row takes its
  `eventId` and `sent`. A row's state never goes back from `sent`. `failed` stays until `retrySend` or the user removes
  it; there is no "delivered" and no "expired" state: Matrix reports neither, and read receipts are private by default.
- `loadOlder` always answers (rows, or `hasOlder` false); at most 1,024 rows of a room are held, the oldest dropped
  first.
- `startsGroup` is true when the sender changed, more than two minutes passed since the row before, the day changed,
  the row before is not a message, or the row is a reply. `startsDay` is by the **device's local day** (the Status app
  divides by 86,400,000 ms and so groups by the UTC day; that is not taken).
- Reading position is kept per room by `eventId`, not by an index. A room is marked read only when the app is in the
  foreground, the conversation is visible and its newest row was drawn.

### 11.4 Device verification and recovery — SPECIFIED

**Flow states (verification):** `requested` → `accepted` → `sasEmoji` → `confirm` → (`verified`
| `mismatch` | `cancelled` | `timedOut`). **Actions:** `startVerification` (`userId`, `deviceId`), `accept`,
`confirmMatch`, `reportMismatch`, `cancel`. **Events:** `verificationStep` (state, the emoji list as (symbol, name)
pairs). Errors: `MatrixVerification`. Verification by QR code (`qrShow`, `qrScan`) is **PLANNED**: `scaas-matrix`
builds the emoji comparison only.

**Recovery:** values `recoveryState` (`unknown` | `enabled` | `disabled` | `incomplete`), `keyBackup` (bool);
`setupRecovery` → the recovery key shown once with the warning that losing every device and the key loses
the history; `enableKeyBackup` (off until the user turns it on); `useRecoveryKey` (`key`, typed into a secret field);
`resetIdentity` (`password`: a new cross-signing identity, after a typed confirmation). Errors: `MatrixStore`,
`MatrixVerification`. The recovery key is a secret: shown once, no copy action, dropped at `appBackgrounded`.

### 11.5 Replies, edits, deletes, reactions, pins, members, search, attachments — PLANNED

None of these is in `scaas-matrix` today (`ItemKind` is `Text`, `Notice`, `Undecryptable`,
`PqChatNeedsScaasBuild`, `Other`), and contract §11.6 leaves attachments and calls out of this version. The contract is
fixed now so that the four front-ends and the crate grow the same way; each row lands with the crate task named in
the Rust plan's group M (M8 to M11).

| Part | Roles added to `timeline` | Actions | Rules |
|---|---|---|---|
| Reply | `replyTo` (`eventId`), `replyPreview` (`senderName`, `body`, `state`: `ok` \| `deleted` \| `unknown` \| `undecryptable`) | `sendReply` (`roomId`, `replyTo`, `text`) | a reply whose original is not held shows `unknown` and is filled when the original loads; a deleted original clears the preview's text |
| Edit | `edited` (bool), `editedAt` | `sendEdit` (`roomId`, `eventId`, `text`) | own text messages only; the row keeps its place; an edit that arrives before its original is held until it loads; the draft is not overwritten by an edit in progress |
| Delete | `deleted` (bool), `deletedBy` | `deleteEvent` (`roomId`, `eventId`, `reason`) | a Matrix redaction: for everyone, leaving a tombstone row; own events, or any where the room's power levels allow; there is no "delete for me" |
| Reactions | `reactions` (list: `key`, `count`, `mine`, `senders`) | `toggleReaction` (`roomId`, `eventId`, `key`) | shown at once and rolled back if the send fails; at most 20 distinct keys drawn, the rest counted |
| Pins | `pinned` (bool), and the list `pinnedEvents` (as `timeline`) | `pinEvent`, `unpinEvent` (`roomId`, `eventId`) | the room's `m.room.pinned_events`; offered where the power levels allow |
| Mentions | `mentionsMe` (bool), `bodyFormatted` (spans: `text`, `mention` with a user id, `link` with an `https` URL, `code`) | — | spans come from the crate's parser; a link is never opened without the user's act and never fetched for a preview |
| Members | list `members`: `userId`, `displayName` (inert), `powerLevel`, `membership` (`join` \| `invite` \| `leave` \| `ban`), `isMe`, `verification` | `inviteUser`, `removeUser` (`roomId`, `userId`), `setRoomName` | group rooms only |
| Search | list `searchResults`: `roomId`, `eventId`, `senderName`, `snippet` (inert), `time` | `search` (`query`, `roomId` optional), `openResult` | over what the device holds decrypted; nothing is sent to the homeserver for an encrypted room; `openResult` is `jumpTo` |
| Attachments | `attachment` (`kind`: `image` \| `file`, `name`, `size`, `state`: `remote` \| `downloading` \| `ready` \| `failed`) | `sendFile` (`roomId`, `path`), `download` (`eventId`), `saveAs` (`eventId`, `path`) | a file is encrypted by Matrix before upload; nothing is downloaded before the user asks; link previews are never fetched |

Left out for good, with the Status backend's assumption each rests on: Appendix A.2.

## 12. SCaaS screens — `scaas` build only

Every screen here is a front-end of `scaas-sdk` and of the app cores above it. **A front-end draws; it decides
nothing**: a state, an amount, a warning, a review line, a quote and a refusal are the SDK's, drawn under the SDK's
name, one message for each name and never one message for two (CLI-TUI-0017, ZAP-0083). A value a screen needs and the
SDK does not give is a finding for the SDK, never a computation of the front-end. Every key and signature comes from
`ua-rs` through the SDK (CLI-UAL-0001). Each subsection says what it stands on in SCaaS `dev` and what is PLANNED.

**The native sections in the `scaas` build** (the Rust plan's ruling 4: the SDK opens the vault, the app core never
holds the mnemonic there). The screens and the role names of sections 3 to 10 stay; what answers them changes:

| Section | In the `scaas` build | Errors |
|---|---|---|
| 4 Onboarding, unlock | the SDK's `vault` (`generate`, `import_words`, `import_key`, `word_in_list`, the seed's unlock and lock); `bip39Passphrase` is not offered: a hidden set of a seed takes its place, **PLANNED** here until this contract has its rows (Appendix B) | the SDK's codes (`Locked`, `VaultIo`, `KeystoreRollback` with `accept_rollback`, …), never the native `Vault*` names |
| 9.3 Seeds | `seeds`, `rename`, `remove` | the SDK's |
| 10 Backup | `reveal`, `challenge`, `verify`, `confirm_backup`: **the positions and their number are the SDK's** (`SeedBackup`; three today), not the native core's four | the SDK's |
| 5.1, 5.2 Accounts, assets | section 12.3's list with the native roles filled for `native` rows | — |
| 6 Send | a native send is an operation of section 12.1 (`EvmTx`, the guarded raw entry) | section 12.1's |
| 8 Activity | **a row of a `scaas` operation carries the job's roles of section 12.1** (`op`, `entry`, `jobState`, `inFlightDetail`, `basis`, `block`, `txHash`) beside `direction`, `counterparty`, `amount`; its `state` role is absent. **No mapping to the four native words exists**: `consumed` and `expired` have none, and `inFlight` is not `pending`. The filter `states` takes `jobState` values for those rows | — |

The SCaaS screens open from an account row of section 12.3 (its operations list), as the terminal UI's do; user
profiles (12.2) open from Settings and exist in every build.

### 12.1 The operation: review, quote, confirm, job state — SPECIFIED

One pattern for every write: a token transfer, a pay, a registration, a confidential operation, a DEX order, an admin
entry, a chat or vault record. Stands on the SDK's `prepare_*` entry points (one per signed struct and domain,
CLI-SDK-0008), `Prepared`, `ReviewField`, `SubmitQuote`, `SubmitPath`, `submit`, `OpState` (CLI-SDK-0009,
CLI-SDK-0018), all in `dev`.

**Flow states:** `form` → `preparing` (a proof may run here: `proving`, not cancellable) → `review` → `confirming` →
(`nothingSigned` | `inFlight` → (`landed` | `consumed` | `expired` | `reverted`)). `back` from `review` returns to
`form` with its fields kept. There is no state between "nothing signed" and "a job exists": after confirm either the SDK
refused before it wrote the operation's row, or the operation is a row of the activity list (CLI-TUI-0009).

**Values of the review (`signReview`):**

| Value | Content | From |
|---|---|---|
| `preparedId` | the SDK's id of the prepared value; a value rebuilt outside the SDK is `PreparedUnknown` | `Prepared` |
| `chainProfile`, `entry` | the chain and the contract entry (`mtxPay`, `mtxExecuteTransfer`, …), or `registration` | `Prepared` |
| `signer` | the account that signs, with its kind (`ua` with kind, account and index; `native`; `imported`; `key`; `msig` with its slots) | `KeyRef` |
| `fields` (list) | `name`, `value`, `display`, `source` (`signed` \| `request` \| `derived`): **every named field of the typed record**, the fee (0 is normal), the relayer, `payNo` as UUID text, `save`; for a confidential operation the plaintext amount and recipient under `request` | `ReviewField` |
| `touches` (list) | every token or market the operation touches: `address` whole, `listed` or `unlisted` | CLI-SDK-0008 |
| `expiresAt` | when the prepared value goes stale | `Prepared` |
| `opaque` | true for an undecoded call; confirm is then never live in a release build (`OpaqueCallRefused`) | `Prepared` |
| `quote` | `path` (`auto` \| `gateway` \| `selfRelay`), `payer` (address or none), `gasLimit`, `regularGas`, `gas` (or unquoted), `gasFrom` (which table rows), `maxFeePerGas`, `maxPriorityFeePerGas`, `maxCost`, `feeToRelayer`, `gateways` (by label), `txNonce`, `txType`; or `noQuote` with its reason (`order`: placed at the venue; `relayed`: fee 0, no transaction from the signer; `unquoted`: no gas row) | `SubmitQuote` |
| `payerBalance` | the payer's native balance as read, `notRead`, or failed by its code | section 12.14 |
| `caps` | the fee and gas caps in force and the build's (they can be lowered, never raised) | CLI-TUI-0012 |
| `steps` | for a write of several transactions: each with its own quote, in the order they land | registration, pools |
| `warnings` (list) | `code`, `severity` (`info` \| `caution` \| `block`), the rows it belongs to | **PLANNED**: `SignReview` / `ReviewWarning` (CLI-SDK-0035) is specified, nothing built; today warnings are lines of `fields` |
| `quoteSerial`, `reviewLinesShown`, `confirmLive` | as section 6: every line shown for this quote, the 500 ms settle, input after it; a new quote or a changed path or payer empties what was shown | CLI-TUI-0008 |

**Actions:**

| Action | Parameters | Result | Errors (the SDK's codes) |
|---|---|---|---|
| `prepare` | the entry's named fields, `signer`, `chainProfile` | `signReview` without quote | the entry's refusals; `FeatureMissing`, `ChainProfileMismatch`, `ReceiverUnregistered`, `ReceiverKindNotAccepted`, `LaneCommitted`, `GasAboveTxCap`, `GasAboveBlockShare` |
| `requestQuote` | `preparedId`, `path`, `payer` | `quote` | `FeeAboveCap`, `GasUnquoted` (reported, not refused), `PayerDelegated`, `SubmitPathNone`, `PreparedStale` |
| `confirm` | `preparedId`, `quoteSerial` | `op` (the job's id) or `nothingSigned` with its code | `PreparedStale`, `PreparedUnknown`, `Locked`, `SignedGasAboveCap`, `SimRefused`, `OpaqueCallRefused`, `TxTypeRefused` |
| `resend` | `op`: the same signed bytes, after a new quote of the same request is reviewed | the job continues | `PreparedStale`, `ImportConsumed` |
| `cancelLane` | `op`: a new operation (`UACancelNonce`) on the operation's lane, reviewed like any other. **Not offered for an operation of a pool** (sections 12.7, 12.8: no cancel there) | a second job; the first ends `consumed` | as `prepare` |

**The job (`jobState`)**, a row of the list `jobs` and of Activity in the `scaas` build:

**List `jobs`:** `op`, `chainProfile`, `entry`, `from`, `lane`, `payNo`, `jobState`, `inFlightDetail`, `basis`, `block`,
`txHash`, `reviewFields` (what its review showed, for rows this device submitted), `resumed` (bool: sent again by the SDK
at open), `sending` (bool: signed, its send not reported yet).

| `jobState` | Meaning | From a decisive read at the chain profile's final block only |
|---|---|---|
| `landed` | executed; `block`, `txHash` | yes |
| `consumed` | the lane's nonce was spent without the operation (a cancel, a ragequit) | yes, with `basis` (`majority` \| `oneEndpoint`) |
| `expired` | `validUntil` passed with the nonce unspent | yes, with `basis` |
| `reverted` | an EVM native send, final and reverted | yes |
| `inFlight` | everything else, with `inFlightDetail`: `signed`, `queued`, `givenUpByEveryNode`, `sent`, `broadcastRejected`, `txIncluded`, `txFinalFailed`, `txReplaced`, `simRefused`, `imported`, `verdictPending`, `verdictCommitted` | never an end |

**Events:** `jobStateChanged` (`op`, the state), `stateChanged` (another process changed the SDK's state: lists are read
again), `lagged` (events were missed: lists are read again).

Rules:

- **In flight is never drawn as an end**: never "failed" or "dead" while the operation may still land, every node
  answering `dead` included (`givenUpByEveryNode`). While in flight the user may wait, `resend` or `cancelLane` (a pool's operation: wait or its next attempt only); a
  front-end does none of them by a timer, an event or a decrypted value (CLI-TUI-0003).
- **One operation in flight per lane and `payNo`**: `prepare` for a lane that has an operation in flight is answered
  with the state `blocked` and the operations that block it; a row whose chain, account or lane is not known blocks
  every lane of its account.
- **Every `mtx*` entry is relayable, with a fee of 0 too**; the default path is `auto` (a gateway where the chain
  profile has one that takes the entry). The fee is never filled by the front-end.
- A refusal before a proof where a chain cannot carry a form (`GasAboveTxCap`, `GasAboveBlockShare`,
  `TX_EXCEEDS_CHAIN_LIMIT`, CLI-SDK-0042) is drawn by its name with its figures; the front-end offers no smaller form
  by itself.
- **`proving`** takes no input and cannot be cancelled; the SDK reports no progress of its own for it. Quitting waits
  for rows in `sending`. What a phone does when the platform suspends the app in `proving` is the shell's
  (section 2.2): the view model shows the SDK's error or the kept state, never an invented end.
- A node's own refusal is drawn by its `code`; its `detail` only on the user's request, as inert text from the node.

### 12.2 User profiles — every build — SPECIFIED

Stands on `scaas-profile` (in `dev`: `Profiles::{list, create, open, open_platform}`, `OpenProfile::{lock,
matrix_store}`, `export`, `import_preview`, the delete and rename calls; rules CLI-UPR-0001 to CLI-UPR-0032). On screen
the word is "Profile"; a chain's pinned data is a "chain profile" (CLI-UPR-0001).

**List `profiles`:** `profileId` (a UUIDv7 that never leaves the device, CLI-UPR-0010), `name`. A hidden profile is
never in this list (CLI-UPR-0008).

**Values:** `openProfile` (`profileId`, `name`, `unlockKind`: `passphrase` | `platform`) or none, `profileState`
(`none` | `opening` | `open` | `locked` | `busy`).

**Actions:**

| Action | Parameters | Result | Errors |
|---|---|---|---|
| `createProfile` | `name`, `passphrase`, `hidden` (bool) | `profileId` | `ProfileNameTaken`, `ProfileNameInvalid`, `ProfilePartFull` (16 hidden profiles), `VaultIo` |
| `openProfile` | `profileId`, `passphrase` | nothing | `ProfilePassphraseRequired`, `ProfileBusy` (open in another instance), `ProfileDamaged`, `ProfileRollback`, `ProfileFormat` |
| `openHiddenProfile` | `name`, `passphrase` (both typed into a prompt; nothing is listed or completed) | nothing | `ProfileUnknown` (the same answer for a wrong name and a wrong passphrase) |
| `openProfilePlatform` | `profileId` (the platform's gate gives the secret) | nothing | as `openProfile`; `ProfileKeychainStale` falls back to the passphrase |
| `lockProfile` | — | nothing; every seed locks, the Matrix client closes, every model empties | — |
| `switchProfile` | `profileId` or the hidden prompt | as `lockProfile`, then `openProfile` | as `openProfile` |
| `renameProfile`, `hideProfile`, `deleteProfile` | `profileId`, the profile's `passphrase`, and for delete its `name` typed | nothing | `ProfileInUse`, `ProfileOpen`, `ProfileNameTaken` |
| `exportProfile` | `passphrase`, `exportPassphrase`, `target` (a place the user names) | one sealed file | `VaultIo`; a target the platform marks as synchronised is refused (section 12.7, rule 8) |
| `importPreview` | `source`, `exportPassphrase` | what the file holds, item by item | `ProfileFormat` |
| `importProfile` | the preview, the user's choices, `name`, `passphrase` | a new `profileId` (an import is always a new profile, CLI-UPR-0018) | `ProfileNameTaken` |

**Events:** `profileLocked`, `profileIndexMismatch`, `profileRollback`, `profileDamaged`, `profileKeychainStale`.

Rules: a first run with no profile creates `default`, whose passphrase is asked when its first secret is stored
(CLI-UPR-0005). Opening one profile unlocks nothing of another (CLI-UPR-0004). A profile is open in at most one
instance (CLI-UPR-0006). Switching locks the current profile first and forgets its secrets exactly as a seed lock does
(CLI-UPR-0007). The profile root is excluded from cloud backup and device transfer (D29); export is the only way to move
a profile.

### 12.3 UA accounts and registration — SPECIFIED

Stands on the SDK's `account` module (`account accounts`, `AccountInfo`; `account marks`; `review_register`,
`prepare_register`; `registration_of`), in `dev`.

**List `uaAccounts`:** `id`, `seedId`, `name`, `shape` (`ua` | `native` | `key` | `watch`), `kind` (the signer kind,
for example `0x0101`), `account`, `index`, `network` (a native row's), `idText` (the UA id or the address, whole),
`marks` (list of `unverified`: a locked seed's row; `delegated`: an EVM row whose code is an EIP-7702 designator),
`registration` per chain profile (`unknown` | `unregistered` | `registered` | `partial`: a split registration whose
`storePqzPop` has not landed).

**Values:** `chainProfiles` (list: `key`, `name`, `hasFactory`), `chainProfile` (the chosen one), `marksFailed` (a code,
when `account marks` was refused), `search` (`query`).

**Actions:** `selectChainProfile` (`key`), `openOperations` (`id`: the operations this row offers on the chosen chain
profile, by the row's shape), `openReceive` (`id`), `openBalances` (`id`: section 5.2 for this row), `register`
(below), `copyId` (`id`: a public value).

**Registration flow** (CLI-SDK-0030, CLI-TUI-0009's change of 2026-12-13): `form` (the kinds and keys to register, the
payer) → `reviewWhole` (**every write unsigned**, in the order they land, each with its rows and its quote from the gas
table; `leftOut`: payment KEM families asked for that the registry does not list) → confirm signs exactly that value →
per write `reviewWrite` (its own quote, confirmed on its own, a later one only once the write before it landed) →
`ended` (`done` | `left` | `refused` with its code | `notLanded` with the state in words).

**List `registrationWrites`:** `entry`, `state` (`kept` | `stored`: on chain already, no transaction | `sent` with its
`op`), `quote`.

Rules:

- A registration whose whole gas is above half the chain's block gas limit, or whose regular gas is above the
  per-transaction cap, is quoted in two steps (`register`, then `storePqzPop`), each held to the same limits; all bytes
  stay in contract state. Refusals `GasAboveTxCap`, `GasAboveBlockShare`, `RegistrationUaMismatch`,
  `RegistrationKindDisabled`, `RegistrationPopInvalid`, `RegistrationKemMissing`, `RegistrationPqzKeyInUse`,
  `RegistrationVerifyOnly` by name.
- A stop after the signatures is the third outcome, drawn as the registration's outcome: the signatures made (the
  PoP, the number of payment KEM records), the writes sent with their states, the writes dropped; "nothing was signed"
  is said only where the writes carried no signature.
- An `unverified` row shows no id and offers no action but the unlock (`AccountUnverified`). A `delegated` row carries
  the warning and is never offered as a payer (`PayerDelegated`); the app builds no type-4 transaction.
- The receive view of a row shows `idText` whole in groups of four, never shortened.
- **How the native account list (section 3) and this list meet:** in the `scaas` build the SDK opens the vault (the
  Rust plan's ruling 4) and names every row; the Accounts destination shows one list whose rows are `uaAccounts`, with
  the native roles of section 5.1 filled for `native` rows. `accounts.json` keeps the names and order of the native
  rows in both builds.

PLANNED in the SDK (CLI-SDK-0007): `setPqzKey`, `setPqzScopedKey`, `storePqzScopedPop`, `registerMuSig2`,
`registerFrost`, collecting a `registerMsig` PoP slot from another device. No screen for them until the calls exist.

### 12.4 Tokens: transfer, pay and the token's own entries — SPECIFIED

Stands on the SDK's `wallet` module (`Transfer` → `mtxExecuteTransfer`, `Pay` → `mtxPay` with `PayMeta`, and the token
kinds' entries), in `dev` for EVM and Soroban; the other families' operations are PLANNED there.

**Forms** (one field per named field of the SDK's request; each then section 12.1):

| Operation | Fields | Notes |
|---|---|---|
| `transfer` | `token`, `to`, `value`, `lane`, `validUntil`, `feeMode`, `fee`, `relayer`, `feeRecipient`, `path`, `payer` | the transfer on ids |
| `pay` | `token`, `to`, `value`, `payNo`, `save`, `note`, `validUntil`, `feeMode`, `fee`, `relayer`, `feeRecipient`, `path`, `payer` | `note` is signed as typed |
| `burn`, `wrap`, `wrapLeg`, `unwrap`, `unwrapLeg`, `addReserve`, `wrapToUa`, `unwrapToUa`, `payeeFee`, `payWithTax`, `relayFee` | the entry's named fields | offered by the token's kind; `payWithTax` is the public taxed payment of the regulated kinds, not section 12.9 |
| `setMandate`, `setPayee`, `revokeMandate`, `delegateRevoke`, `payUnderMandate`, `execute` | the mandate wallet's | `execute` takes a decoded named call only |
| `smartAddKey`, `smartRemoveKey`, `smartRotateKey`, `smartSetGuardian`, `smartCancelRecovery`, `smartCancelNonce`, `smartExecute`, `initiateRecovery` | a `SmartKeyAccount`'s | a key is given by its address |

**Values of a form:** `signer`, `account`, `chainProfile`, `fields` (list: `name`, `text`, `secret` bool, `note`),
`formNote` (the SDK's code or the form's own words), `busy`.

Rules: an empty `path` is `auto`; no field takes calldata, a digest or raw bytes; a fee of 0 is accepted and never
replaced; a zero `relayer` or `feeRecipient` stays zero (the SDK refuses a non-zero unbound one, CLI-UAL-0013); the
payer field is section 12.14's and is absent on the forms that have none.

### 12.5 Zether balance — SPECIFIED (`zether`)

Stands on the SDK's `confidential` module (`prepare_zether_shield`, `…_transfer`, `…_unshield`, `…_roll_over`,
`ZetherBalanceRequest`), in `dev`.

**Values:** `zetherBalance` per (`account`, `chainProfile`, `token`): `amount` (decimal string) or a named state
(`notRead` | `reading` | `unknown` with the SDK's reason), `asOfBlock` (`ZetherBalance`: `amount`, `block`; the SDK
reports no pending amount, so none is shown).

**Actions:** `readZetherBalance` (`account`, `chainProfile`, `token`; kind `onRequestClocked`: the SDK decrypts for the
holder, and the time the search takes follows the amount, which other parties' credits are part of),
`zetherShield`, `zetherTransfer`, `zetherUnshield`, `zetherRollOver` (each a form of section 12.4's shape, then 12.1;
`transfer` and `unshield` pass through `proving`).

Rules: **Zether is not PQZ.** This value, its list and its forms hold nothing of PQZ, and no figure adds the two. The
decrypted amount is drawn for the holder only, is held per seed and dropped at the seed's lock, and is read by nothing
the app does: no automatic roll-over, no second read, no request and no timing that follows from it (ARCH-POS-0013,
CLI-TUI-0003). The reads that feed the decryption come from the chain profile's list of nodes: failing over without
mixing nodes, a discovered node only under the majority option with at least three (`NoTrustedEndpoint`,
`AgreementNeedsThree`). A family whose feature is off does not exist in the build.

### 12.6 PQZ balance — SPECIFIED (`pqz`)

As section 12.5 with its own names and nothing shared: `pqzBalance`, `readPqzBalance`, `pqzShield`, `pqzTransfer`,
`pqzUnshield`, `pqzRollOver` (`prepare_pqz_*`, `PqzBalanceRequest`, `PqzAccountOp`), in `dev`. The parameter set is the
build's (for example `n2304-kmax4096`) and is shown in `about`. On an `OFFCHAIN` token, what its verifier learns is
shown in the review before signing, and only there (CLI-TUI-0035 (7)): it is the review field `verifier.learns` of
every operation built with a verdict request (PQP-0114), drawn as a line like any other and counted in
`reviewLinesShown`. `readPqzBalance` is `onRequestClocked`, as section 12.5's.

### 12.7 The Zether anonymity pool — SPECIFIED (`zether-anon`)

Five screens, each per (`account`, `chainProfile`, `token`): **receive, deposit, withdraw, exit, view key**
(CLI-TUI-0035 (1); none for a group account yet). Stands on the SDK's `zether_anon_*` calls, all in `dev`; the list
below is the Zether pool client spec's §23.14a and §23.17 read for this contract.

**Values common to the five:** `poolReady` (bool: `zether_anon_ready`), `referenceState` (`notLoaded` | `fetching`
with `size` and `received` as the SDK reports them | `loaded` | `refused` by its code), `lastScanBlock` (or "no scan
was made"), `nextRequestAt`, `waitingSeconds` (section 1.2).

**List `zetherPoolNotes`** (from `zether_anon_notes`, which asks no node; `ZetherAnonNote`): `noteRef` (the line's
root), `state` (the SDK's name: `Spendable`, `SpendableOlderRoot`, `Watched`, `Received`, `Excluded`,
`NoVerifiedWitness`, `Revocable`, `LockedForAnotherOwner`, `Outgoing`, `Unattributed`, `Undetermined`, `NotFollowed`,
`Waiting`, `Unpassed`), **`value`** (the root's amount) and **`liveValue`** (the live note's amount, what is left
after a partial spend), each under the SDK's name: `Value` with the decimal string | `Unknown` | `AboveBound` |
`Unverified` with the string; `depositor` (for `Revocable`), `exit` (`Ragequit` | `Cooperative`, where the state names
one), `pausedUntil`, `stateLine` (the SDK's line for `SpendableOlderRoot` and for a paused token). A row draws
`liveValue` as the note's amount and `value` beside it only where the two differ.

**Value `zetherPoolSpendable`:** the sum of `liveValue` over the notes whose state is `Spendable` and whose `liveValue`
is a `Value`. Never `value`: after a partial spend the root's amount overstates. **The SDK gives no sum; the figure is
computed in one place, the shared presenter (`app-viewmodel`), and no front-end adds amounts.** It stands under its own
heading. No field holds a sum of it with `zetherBalance`, with the token's public balance, or with a note of another
state; `SpendableOlderRoot` is drawn beside it under its name, not in it; `Unknown`, `AboveBound` and `Unverified` are
never in it. A view handle has no figure.

| Screen | Actions (each call a plan or a prepare goes through section 12.1) | Kind of each action that asks a node |
|---|---|---|
| Receive | `versions`, `confirmDedications`; `publishKem`, `request`, `publishRequest` (each `receiveQuote` then `receiveSubmit` with the terms the user confirmed); `receiveOwed`, `receiveNext`, `receiveResume`; `publishedRequest`; `scan`, `replay`, `importOpening` | `onRequestClocked`: `versions`, `publishedRequest`, `receiveOwed`, `receiveNext`, `scan`, `replay`, `importOpening`. The quotes and submits are section 12.1's and wait for the profile's boundary like any preparation. A plan's later steps are drawn as **owed** and started by the user |
| Deposit | `payeeTerms` (confirmed before the deposit is prepared), `depositPublic`; `relayers`, `depositHidden`; `resendOpening` (its text goes where the user puts it; the app sends it nowhere) | `onRequestClocked`: `payeeTerms`, `relayers`. `resendOpening` asks no node |
| Withdraw | `withdrawRelayers`, `withdraw`, `withdrawHidden`, `withdrawNext` (a review of its own, every earlier attempt that can still land drawn beside it), `withdrawState` (`payoutProven`, the attempts in `landed`, `dead`) | `onRequestClocked`: `withdrawRelayers`, `withdrawState`. **No cancel action for a pool operation** (section 12.1's `cancelLane` is not offered). `dead` is the SDK's field of one attempt in `withdrawState`, drawn under that name beside the attempts that can still land; it is not a `jobState` and never the operation's end |
| Exit | `ragequit`; the cooperative exit: `ragequitProve` (the owner's half), `ragequitSign` (the depositor's); the handoff between them is a file the user names and holds no secret | none asks a node before its own preparation (section 12.1) |
| View key | `viewKeyTerms`, `viewKeyExport` (`target`, with the `check` the user confirmed); `viewKeyImport` (after the notice is drawn and `told`), `viewKeyCheckConfirm` (only with the recomputed `check` drawn, 64 hex digits); on the handle: `viewNotes`, `viewScan`, `viewImportOpening`, `viewRequest`, `viewConfirmDedications` | `onRequestClocked`: `viewScan`, `viewImportOpening`, `viewRequest`; `viewKeyTerms`, `viewNotes`, the import notice (`zether_anon_view_key_import_notice`) and `viewKeyCheckConfirm` ask no node. A handle's notes are `Watched` or `Received`, never a figure |
| Before any | `loadReference` when `poolReady` is false, at the first opening of the pool's screens of a chain in a process, and at no other moment; no operation that proves while not `loaded` | `loadReference` is an `openingRequest` (CLI-TUI-0035 (8)): once, at the first opening, held to the profile's boundary; asked again by the user after a refusal it is `onRequestClocked`. Its progress is `zether_anon_reference` (`size`, `received`, `start`, `loaded`), which asks nothing |

Rules (the twelve properties of §23.17, by number):

1. Five screens, no group account. 2. The review carries every review field and each line of the step's terms; an
approval that signs nothing (a withdraw, the owner's proof) passes the same review. 3. A note carries the SDK's state
name and its amount under its name; **no numeric field for an amount that is not a `Value`**. 4. One figure, as above.
5. **A scan is an action of the user on that screen**: no interval, no refresh at open, no background task; the view
shows what the last scan kept and its block. 6. **No notification** field, channel or payload for a pool event: no
push, no local notice, no badge, no sound, no line outside the pool's own view. The SDK's event of a changed note
(`ZetherAnonNoteChanged`) redraws that view if it is open and starts no request. 7. The SDK's job states, no cancel;
each next attempt its own review. 8. **The view key:** no field holds the key's bytes; they go from the SDK to the
place the user names, as a new owner-only file made in one step (an existing path or a link there refused), and are
never drawn, copied or shown as a code. **On a device without a file picker of its own the targets offered are the
app's to choose, and a target the platform marks as synchronised is refused, not warned about** (CLI-TUI-0035 (5)):
the per-platform target list is the front-end spec's. 9. The ASP lists come from files the user names
(`ZetherAnonAspLists`); none is fetched for a match; a file that cannot be read or is over the limit is refused alone
(`AspListRefused`). 10. A refusal is its code (`AnonTierRefused`, `AnonRequestNone`, `AnonRequestForeign`,
`AnonRequestUnverified`, `AnonRecipientKeyMismatch`, `ViewKeyCheckUnconfirmed`, `ConfirmationMissing`,
`KemVersionDedicated`, `KemDedicationsUnconfirmed`, `KemKeyNotOwn`, `KemHashMismatch`, `HandoffMismatch`,
`OpeningRefused`, `PoolIndexRefused`, `PoolTranscript`, `AspListRefused`, `SubmitPathNone`, `NoFreeRelayer`,
`GasAboveTxCap`). 11. Section 1.3. 12. The reference string's state, with no size and no count of the front-end's own.

The gateway is the default path of a withdrawal whatever section 12.14's lists hold; the user's own account sends only
on the confirmation that names the link (`ConfirmPayerLink`), which the front-end never fills (CLI-TUI-0034 (8)).

Built in the SDK tree this contract is pinned to (CLI-SDK-0043 to 0047's round): the reference string's size and
bytes received (`zether_anon_reference`), the import notice's text (`zether_anon_view_key_import_notice`), the taxed
payment from a note (section 12.9). Nothing of this section is PLANNED but the group account.

### 12.8 The PQZ anonymity pool — SPECIFIED (`pqz`); the group account PLANNED

The same five screens with its own view models; **the two pools share no model, list or figure**. Stands on the SDK's
`pqz_anon_*` calls in `dev` (the PQZ pool's L4 and L6); the PQZ pool client spec's §28.14a and §28.17.

**List `pqzPoolNotes`** (`PqzAnonNote`): as `zetherPoolNotes` with the SDK's names: `state` one of `Spendable`,
`SpendableOlderRoot`, `Watched`, `Received`, `Pending`, `Excluded`, `NoVerifiedWitness`, `Revocable`, `Outgoing`,
`Waiting`, `Unpassed`, `Ended`; `value` and `liveValue` each one of `Value` | `Unknown` | `Unverified`; and
**`apart`** (none | `Unrequested`: it pays no request this handle issued | `DuplicateNullifier`: its nullifier is that
of another note shown here, one spend ends both). `apart` is set independently of `state`: a note can be `Spendable`
and held apart. A note held apart is drawn in its own group under the SDK's name, never among the spendable notes.

**Value `pqzPoolSpendable`:** the sum of `liveValue` over the notes whose state is `Spendable`, whose `liveValue` is a
`Value` **and whose `apart` is none**; computed once in the shared presenter, as section 12.7's; apart from `pqzBalance`
and from the public balance. Anyone can deposit a note that shares a nullifier or answers no request, so a figure that
counted one would be set by a stranger.


Differences from section 12.7, all the SDK's:

- **Deposit:** `availability` (`pqz_anon_availability`; an `openingRequest` of the token's view and of the deposit screen, once for the two in one opening of the profile; `onRequestClocked` when the user asks again) is drawn on the token's view and on the deposit screen before
  any funding is approved; `depositHidden` is step 1 and `depositComplete` step 2, **owed** until it lands and started
  by the user however long after step 1.
- **Withdraw:** `withdrawRelayers` and `withdrawOwed` (the auditor link, then step B; both `onRequestClocked`). **The PQZ pool has no `relayers` for a deposit and no `withdrawHidden`**: those two actions of section 12.7 do not exist here; the later transactions are priced in the first review;
  the user's own account sends only with `linked` set by the user after the link was shown.
- **View key:** the notice's text comes from `pqz_anon_view_key_import_notice` (in `dev`).
- No reference string. On an `OFFCHAIN` token the review of every operation built with a verdict request carries the line `verifier.learns` (PQP-0114; section 12.6), and that text is shown nowhere else. Not covered by the SDK yet: a request signed for another submitter (`pqz_anon_request_auth`) shows neither the terms nor that line before the signature, so that action is not offered until it does.
- The kinds of the other reads are section 12.7's, name for name (`scan`, `replay`, `importOpening`, `receiveOwed`, `receiveNext`, `versions`, `publishedRequest`, `payeeTerms`, `withdrawState`, `viewScan`, `viewImportOpening`, `viewRequest`: `onRequestClocked`).
- Refusals by their SDK names; every owed step is drawn as owed with the request that starts it.

**PLANNED:** the pool screens of a group account (CLI-TUI-0035 (1)); the issuer's, the ASP's and the auditor's calls
are on no screen of the app (the CLI offers them).

### 12.9 Taxed confidential payment and its invoice — SPECIFIED; the carrier as an image PLANNED

Four routes, each with its own view models; **no model, list or figure holds two** (CLI-TUI-0036 (1)). The taxed
payment clients spec §2 to §7.

| Route | Source | Seller's invoice | Buyer's payment | Seller's match | Lists |
|---|---|---|---|---|---|
| `Z` | a Zether balance | `zether_tax_invoice` | `zether_tax_invoice_check` (no read), then on going on **`zether_invoice_offer`** (the token's read, CLI-SDK-0046 (2)), `zether_tax_review`, `prepare_zether_tax_payment` | `zether_tax_match` | `zether_tax_sent`; `zether_tax_credits`, `zether_received` |
| `P` | a PQZ balance | `pqz_tax_invoice` (CLI-SDK-0047) | `pqz_invoice_offer`, `pqz_tax_fit`, `prepare_pqz_tax_payment`; after a changed value `pqz_tax_reread`, `pqz_tax_confirm` | `pqz_tax_seller_match` | `pqz_tax_sent`; `pqz_tax_received`, `pqz_received` |
| `ZP` | a note of the Zether pool | route Z's | `zether_anon_tax_review`, `zether_anon_tax_pay` | route Z's | in the pool's scan (`paid`, `taxed`) |
| `PP` | a note of the PQZ pool | route P's | `pqz_anon_tax_review`, `pqz_anon_tax_pay`; after a changed value `pqz_anon_tax_reread`, `pqz_anon_tax_confirm`; a payment of several steps goes on by `pqz_anon_tax_continue` | route P's | as the SDK gives them |

Z and P are offered with the confidential balance of their family (12.5, 12.6); ZP and PP on their pool's withdraw
screen, behind that screen's gates.

**Invoice (`invoice`):** `to`, `token`, `price`, `tax` (a rate or an amount), `reference`, `salt` (the seller's, drawn
only on the invoice's own view), `signed` (`signed` | `unsigned` | refused `QrSignatureInvalid`), `carrier` (`qr` |
`chatRequest` | `file`). It has **no class field**.

**The buyer's choice (`taxOffer`):** list `classes` (`classId`, `mode`, `bounds`, `retired`), `untaxedOffered` (bool),
`price`, `priceEditable`; value `choice` (none until the user chooses). **No row is pre-selected**, also where one
class alone is offered; `confirmLive` reads "a choice was made" (CLI-TUI-0036 (2)).

**Flow (buyer):** `invoiceTaken` (no request is made: an invoice is data, CLI-TUI-0036 (3)) → `invoiceChecked` (what
can be checked without a read, with the token it names; the screen says that going on tells a payee who watches a node
that this invoice was opened, CLI-SDK-0046) → `unsignedConfirm` (its own step, only for an unsigned invoice; sets the
SDK's `unsigned_confirmed`, never set by the front-end) → `offer` → `review` (every line of the SDK's review; a review
whose `changes` are not empty draws each change, what it was and what it is, before confirm is live; the SDK's
`confirm` word passed on unchanged) → section 12.1.

**Payment row (`taxPayments`):** `payId` (made once by the app, the same for every try, new for a new payment, kept on
the device with the row), `route`, the SDK's states, each operation that may still land with its last block; no state
of the app's own. `PayIdPaid`, `PaymentLanded`, `LaneCommitted`, `PaymentNonceSpent` by name.

**Seller's match (`taxMatch`):** the SDK's answer field by field. Route Z (`ZetherTaxMatch`): the net, the class and
the reference each matching or not, and `paid`. Route P (`TaxSellerMatch`): `paid`, each difference by its name
(`TaxDifference`), the class the payment landed in, and what is known of the tax under its name (`TaxKnown`: exact,
opened, within two bounds, unknown), **a bound never as one figure**. A payment is drawn as paying an invoice only
where the SDK's `paid` is true (CLI-TUI-0036 (5)).

**Lists (`taxSent`, `taxReceived`, per scheme):** the SDK's order, `stoppedAt`, `reachedEnd`, `block`, `servedBy` (the
nodes), each credit with what the call gives (its amount or that it did not open, never 0); actions `read` and `more`,
kind `onRequestClocked`; no interval and no read at open; no notification of a received payment.

**Values `handled`:** per user profile, the place a seller's list was read up to and the seller's mark that an invoice
was served; no secret and no amount; rebuilt by reading the list from its start (CLI-TUI-0036 (8)). Kept in the app's
own configuration.

Rules: sections 1.2 and 1.3 hold; a match, an opened amount or a reference starts nothing. Refusals by name (`TAX_…`,
`PAY_…`, `Qr…`, `TaxReadUnconfirmed`, `PreparedStale`, `InvoiceUnsigned`, `AuditorNotListed`, `AuditorNotAssigned`,
`TokenUncatalogued`, `PqzOpeningUnsupported`, `TX_EXCEEDS_CHAIN_LIMIT`). The second auditor's lines join these models
when it is built (SAU-0071); nothing of it is here before.

**The carrier** (CLI-SDK-0043 to 0045; built in the pinned SDK tree, none of the three asks a node or opens a key):
`tax_invoice_read` (the invoice a scanned text or a chat's payment request holds; it says whether a signature is
there, never that it is good), `tax_invoice_carrier` (the carrier of an issued invoice, in each form the format has),
`tax_invoice_request` (the carrier of a payment request nobody signed). The format is the crate `scaas-qr`'s
`pay-request`. No invoice as a file in place of its carrier, and no class typed in place of the offer.

**Kinds:** `taxSent`'s and `taxReceived`'s pages, the offers (`zether_invoice_offer`, `pqz_invoice_offer`), `pqz_tax_fit`,
the re-reads and the seller's matches are `onRequestClocked`; the invoice's read, its check and its carrier ask no node.

**PLANNED:** drawing and scanning the carrier as an image (the image layer of `scaas-qr` is not built; until then the
carrier is its text form, pasted or shared); the payment request inside a PqChat session (SPECIFIED in `pqchat-core`).

### 12.10 DEX — SPECIFIED (`dex`)

Stands on the SDK's `dex` module (`dex.markets`, `depth`, `trades`, `ticker`, `orders`; `prepare_trade_order`,
`CancelOrder`, `WrapOrder`, `CancelWrapOrder`), in `dev`.

**Values:** `dex` (the venue's address, or `DexNotListed`), `market` (the chosen pair's id). **List `pairs`:** `id`,
`base`, `quote` (each token's address whole, with `listed` or `unlisted`). **Lists `ticker`, `depth`, `trades`,
`orders`:** each a bounded list of `path: value` lines (inert text): the gateway's answer as given, filtered, not
trusted, at most 200 lines. **List `openOrders`:** the maker's orders as the venue lists them.

**Actions:** `readMarkets`, `selectMarket` (`id`), `readTicker`, `readDepth`, `readTrades`, `readOrders`; `trade`
(`sellToken`, `dex`, `receiveToken`, `amount`, `receiveAmount`, `minFill`, `fee`, `relayer`, `destination`, `flags`,
`orderLane`, `nonce`, `validUntil`), `cancelOrder`, `wrapOrder` (`token`, `wrappedToken`, `amount`, `minMinted`, …),
`cancelWrapOrder`: each section 12.1.

Rules: a trade order is reviewed with `minFill` as signed and has **no quote** (`noQuote: order`): it is signed and
placed at the venue by a gateway; its life is the venue's and is shown as the venue reports it. The SDK's `cancel_all`
signs with no review and a liquidity order is not placed by the SDK: neither is offered. A DEX off the chain profile's
list is `DexNotListed`. PLANNED in the SDK: order and cancel rows ending without their event (CLI-SDK-0018).

### 12.11 Token administration — SPECIFIED (`admin`), its field descriptions PLANNED

Stands on the SDK's `admin` module: one entry per `GovernanceRouter` operation (`admin_<struct>`: `UAGrantRole`,
`UAMint`, `UAFreeze`, `UAPause`, `UASetTaxRate`, `UACreateToken`, … the terminal UI's table lists all of them), in
`dev`.

**List `adminEntries`:** `struct`, `name`, `fields` (list: `name`, `class`: `scalar` | `uint32` | `yesNo` | `list` |
`struct` (named-field JSON text) | `unsigned`).

**Actions:** `openAdminEntry` (`struct`): a form of one field per named field, then the lane, the chain word and the
envelope; then section 12.1. A creation (`UACreateToken`, `UACreateDex`, `UACreateInstance`) adds `create3Preview`
(`salt`, `proxy`, `instance`) to the review; confirm waits for it.

Rules: the request is the SDK's struct built from the named fields, every field named and no other; a struct field
is bounded (16 KiB). The screen exists only in a build with `admin`. A malicious admin is outside what a screen can
prevent; the review shows what is signed.

**PLANNED:** the SDK lists no entry's fields (`entries()` / `describe(entry)` do not exist; the terminal UI holds a
copy of the SDK's table, kept equal by a test). The app takes the list from the SDK's `SignDescriptor`s when
CLI-SDK-0035 is built; until then `app-viewmodel` holds the same table under the same both-ways test, and no front-end
holds a copy of its own.

### 12.12 PqChat — SPECIFIED (`pqchat`), tree mode and payment requests as the core has them

Stands on `pqchat-core` (BUILT in `dev`: sessions, epochs, recovery from contract state, the Matrix and chain stores;
tree mode and payment requests SPECIFIED there) over `scaas-matrix`'s live client. Post-quantum; every signature and
key from `ua-rs`.

**A PqChat session is never shown as a Matrix room, nor a room as post-quantum** (CLI-PQC-0019 G1). The chat list has
two row kinds that never mix:

**List `chatRows`**, in this order: pending PqChat sessions, Matrix invites, accepted PqChat sessions, Matrix rooms.
Row kind `pqchat`: `session` (id), `from` (the creator, once a preview read it), `chain` (the session's chain),
`home`, `accepted` (bool), `tree` (bool: `groupMode` 1), `epoch`, `members` (by UA), `unread` (section 1.3's local count; **PLANNED**: `pqchat-core` keeps no last-read mark; one item per session in the profile's settings is missing, the Rust plan's R12). Row kind `matrix`: section 11.2's
roles. A row offers only its own kind's actions.

**Value `sessionPreview`** (a pending session, before anything is written): `creator`, `members`, `admins`, `name`,
`topic` (both from `sealedInfo`: inert text), `chainStores` (how many chain stores a message writes; each costs gas),
`matrix` (bool: a Matrix room is listed), and for a tree session `tree`: `head`, `followed`, `closed`, `unconfirmed`,
`pinReplaced`, `warnings` and `suspects` (each `epoch`, `adds`, `removes`, `adminsChanged`, `leavesLeft`), `review`
(the leaves under review).

**List `sessionTimeline`:** `id`, `sender` (UA), `time`, `text` (inert; absent for a content kind this client does not
show), `edited`.

**Actions:**

| Action | Parameters | Notes |
|---|---|---|
| `previewSession`, `acceptSession`, `declineSession` | `session` | a session is pending until its user accepts it: before that, no network call and no write (CLI-PQC-0008); decline writes nothing on this device ("decide later" is not a decline) |
| `createSession` | `members` (UAs), `name`, `topic`, **`sessionChain`**, **`messagesChain`**, `stores` | section 12.1; below |
| `sendSessionMessage` | `session`, `text`, `chainSpend` (the user's consent to pay gas per message where a chain store is listed) | one payer a send |
| `rekeySession`, `removeMembers`, `leaveSession`, `addWraps` | `session`, … | each section 12.1; `addWraps` is the next write of a creation or rekey this device confirmed |
| `treeCreate`, `treeAdd`, `treeRemove`, `treeRefresh`, `treeLeave`, `treeNext` | … | tree sessions only, never offered on a `groupMode` 0 session; a commit over leaves under review needs `acknowledgeLeaves` |

**The chains of a session** (owner 2026-12-27, CLI-PQC-0033; means CLI-PQC-0034):

- The creation form has **two chain fields**: `sessionChain` (keys, members, epochs) and `messagesChain`, which shows
  the session's chain and follows it until the user sets it. The same form serves a rekey that changes the store.
- The default store list is one chain store on the session's chain: a `chain` entry that names the session's own
  `PqChat` instance. Another chain for the messages is a `chainstore` entry at the address that chain's release data
  pins, or a `chain` entry for an instance the user names; a chain with neither is not offered for messages. A Matrix
  room is the user's addition.
- **State or SSTORE2 only:** those two entries are the only chain stores listed; no store keeps a message only in
  calldata or in a log.
- **A test chain is a chain:** offered in the same list with no step, question or warning of its own. No balance is
  asked for and no text warns of a lack of coin when a chain is chosen; a write its payer cannot pay is the SDK's
  refusal at the quote.
- The payer follows the write's chain: a session write takes the payer field of the session's chain, a message write
  that of the messages' chain (section 12.14).

Rules: sessions are restored from contract state alone (`sessionsOf`, `latestEpoch`, `storedRange`); the app keeps no
session list of its own and reads no event log for it. An envelope that arrives while the seed is locked is kept and
processed at unlock (CLI-PQC-0010); nothing is decrypted for it before. Every record read is checked before it is
shown; one that fails is dropped, not shown as a message. 1:1 sessions first. Pushes: none by default; on the user's
opt-in, `event_id_only` with a generic text, no sender and no session name; none for a hidden profile
(CLI-PQC-0019 G3, `MatrixPushHidden`). In-session typing is off by default.

**PLANNED:** a payment request in a session (the carrier of section 12.9); the sealed local history (CLI-PQC-0009);
public topics (the terminal UI has their view models: lists, a topic's posts and replies, versions, score and vote, a
cross-chain `ref` unverified until resolved): the app's topic screens are a later section of this contract, written
from `clients/scaas-tui/src/vm/topics.rs` when the owner opens them (question Q4).

### 12.13 PqVault — SPECIFIED (`pqvault`), three calls PLANNED

Stands on `pqvault-core` (BUILT in `dev`: vaults, epochs, items, the secret table, recovery from state).

**List `vaults`:** `vault` (id), `chain`, `creator`, `admins`, `members` (each with the epoch it joined), `pending`
(bool: a vault the user did not create and has not accepted), `verified` (its signature chain checked), `passphrase`
(bool: it has one), `admin` (bool: the user is one), `unlocked` (bool, this session).

**Value `vaultAt`:** `chain`, `contract`, `source` (`catalogue`: the factory's class 4 | `config`).

**List `items`** (of an unlocked vault): `item` (id), `version`, `kind` (`login` | `note` | `card` | `identity` |
`totp` | `sshKey` | `file` | unknown: inert text), `title` (inert), `unreadable` (bool), `fields` (list: `name`, `key`,
`valueKind`: `plain` with its text | `secret` | `opaque`).

**Value `revealed`:** at most one (`item`, `field`) at a time, with `hideAt` (30 s after the reveal).

**Actions:**

| Action | Parameters | Notes |
|---|---|---|
| `acceptVault`, `declineVault` | `vault` | a pending vault offers these two only, never unlock and never items (CLI-PQV-0011); "decide later" writes nothing (H6) |
| `unlockVault` | `vault`, `vaultPassphrase` (where it has one) | |
| `revealField`, `hideField` | `vault`, `item`, `field` | the secret's bytes go to the screen for 30 s and to no model; hidden at `appBackgrounded` |
| `copyField` | `vault`, `item`, `field` | the clipboard is cleared after 30 s; never offered where the platform cannot clear it |
| `newLogin`, `newNote`, `editItem`, `deleteItem` | the item's named fields | section 12.1; the record is signed only on the user's confirm (CLI-SDK-0036) and sent on that confirm only within the review's quote, else after a second review of the fresh one (CLI-PQV-0018) |
| `shareVault` (`member`: a UA), `removeMember`, `leaveVault`, `setVaultPassphrase` | … | section 12.1; a passphrase change is an admin's rekey |

Rules: **plaintexts only for the user who asked, never to another party**: no front-end decides which field is secret
(the core's one table does, CLI-PQV-0016 H1, H2); a `secret` field is drawn as a fixed placeholder until its reveal; an
`opaque` field is drawn as such and kept as read. Closing the view, locking the seed or the profile forgets every
item. A note's body is plain unless the item says "hide body" (H3). Only a PQ-rooted 24-word seed owns a vault
(CLI-PQV-0006). Breach checks only on the user's action and only over items whose latest version the user wrote (H5):
kind `onRequest`. No autofill in this version (H7).

**PLANNED** in `pqvault-core`: the calls `ItemSummary` / `ItemHandle` / `reveal` / `copy` (today a front-end reads a
`secret` field's bytes itself on the reveal, which the driver does, never a component); the TOTP code (H4); offline
reads from the profile's sealed cache (H9). `file` items live on Arweave (CLI-PQV-0019, `upload_file`, `fetch_file`).

### 12.14 Gas-fee accounts — PLANNED (specified by CLI-TUI-0033, CLI-TUI-0034; nothing built in any client)

Native accounts the user names to pay the gas of the transactions the app sends for the user. **Optional, several a
chain, one list for a chain family**; with none named nothing changes. Stands on the SDK's paths that take a payer
(`SubmitPath::Auto { payer }`, `SelfRelay { payer }`, the registry writes, `prepare_app_call`), in `dev`; the lists
themselves are the client's.

**Lists `feeAccountsOfFamily`** (per chain family) **and `feeAccountsOfChain`** (per chain profile; it replaces the
family's there, and an empty one means none on that chain): `keyRef` (the SDK's reference of a native or imported key
of the user's keystore), `address`, `label`, `openable` (bool: its seed is unlocked, its import open).

**The payer field** of a form or a quote, **list `payers`:** `address`, `keyRef`, `source` (`feeList` | `seed`), 
`balance` (as read | `notRead` | failed by its code), `selectable` (false for an entry that cannot be opened now),
`belowLastCost` (bool: below the last quote's `maxCost`).

**Actions:** `addFeeAccount` (`scope`: family or chain profile, `keyRef`; an address without a key is `Argument`),
`removeFeeAccount`, `moveFeeAccount`, `pickPayer` (`address`, for one write).

Rules:

- **Order:** the listed accounts first, in the list's order; the accounts the field offered before follow. The default
  is the first whose balance is above 0; a balance not read is `notRead`, never 0; the user may pick any for one write.
  Once the user picked, the default no longer moves it.
- **Gas only.** A list changes which account sends, never what is signed for the subject: the operation's fields, its
  token fee and its digest are the same with a list and without one. The path's default stays `auto`.
- **One payer an operation.** The payer is part of the quote and confirmed before the signature; a changed payer voids
  the review. The app never moves an operation to a second account by itself, not on a refused quote and not on a
  transaction that does not land; a resend keeps the row's payer unless the user picks another on the resend's quote.
- A send of the chain's coin and a call to an outside token have **no payer field**: the holding account sends.
- A gas-fee account is public on every transaction it pays; the quote's line that the payer is linked on chain to the
  subject stands for each. A pool withdrawal keeps the gateway as its default whatever the lists hold.
- The lists hold no secret and are kept in the app's own configuration, apart for each user profile: not in the SDK's
  state, not in the profile's settings, not in a profile's export. EVM is the family with a payer field today.
- No field, step or text differs for a test chain.

### 12.15 The browser bridge — PLANNED (`scaas` build, desktop; CLI-SDK-0037)

The screens the browser extension's bridge mode brings into the app (CLI-SDK-0037 (I5): the extension holds no key and
forwards a page's request to the installed desktop app by native messaging). The same view models serve the later
wasm key host, where the extension draws them itself. **One signer: the SDK** (I2), so the section exists only in a
`scaas` build. PLANNED: nothing is built; the names below are this contract's and the app core's, their numbers join
the app-core contract §7 with the Rust plan's R13; the SDK's typed-data call for a native EOA is named when XN1
starts (not checked in the pinned tree).

**Values:** `bridgeState` (`off` | `notPaired` | `paired`), `pairing` (the extension's key fingerprint and the code to
compare, while a pairing waits), `pendingRequest` (at most one: `requestId`, `claimedOrigin`, `method`), or none.

**List `connectedOrigins`:** `origin`, `accounts` (the native EOA rows the user chose for it, by `accountId`),
`chainProfile`, `connectedAt`. Kept in the user profile's settings (R12); never in a profile's export.

**Actions:**

| Action | Parameters | Result | Errors |
|---|---|---|---|
| `setBridge` | `on` (bool) | nothing; off by default | — |
| `confirmPairing`, `refusePairing` | the pairing shown (the user compared the code with the extension's) | `paired`; one pairing a profile, a new one replaces it only after this confirmation | `BridgePairingMismatch` |
| `unpair` | — | every connected origin is removed with it | — |
| `connectOrigin` | `requestId`, `accounts` (the user's choice; none is pre-selected), `chainProfile` | the origin joins `connectedOrigins` | `BridgeRequestGone` |
| `refuseRequest` | `requestId` | the page gets `BridgeUserRefused` | — |
| `disconnectOrigin` | `origin` | nothing | — |
| `openRequest` | `requestId` | the review of section 12.1 (below) | `BridgeRequestGone`, `Locked` |

**The provider methods answered** (EIP-1193 names), and nothing else:

| Method | Answer |
|---|---|
| `eth_requestAccounts` | a `pendingRequest` of kind connect; the accounts only after `connectOrigin` |
| `eth_accounts`, `eth_chainId` | for a connected origin: its accounts and its chain; **for any other origin, and before pairing: an empty list and `BridgeUnavailable`**, the same answer whether the app is not running, the profile is locked or the origin is unknown |
| `eth_signTypedData_v4` | for a connected origin and one of its accounts: a `pendingRequest`; the review shows the typed data **decoded**, every field of the EIP-712 message as a line, its domain (name, version, chain id, verifying contract) apart; undecodable data is `BridgeTypedDataRefused` before any review |
| `wallet_revokePermissions` | as `disconnectOrigin` for the asking origin |

**Refused by name before any review:** `eth_sign` and `personal_sign` (`BridgeUntypedRefused`, I3); any request that
would use a UA key for a message a page chose (`BridgeUaKeyRefused`, I3; CLI-SGN-0029); a request from a subframe
(`BridgeFrameRefused`, I4, refused in the extension and again here by the frame mark it sends); a second request while
one is pending (`BridgeBusy`); a request over 64 KiB (dropped before parsing); **every method not in the table**
(`BridgeMethodRefused`), `eth_sendTransaction` included until question Q9 of the Rust plan is answered.

**The review of a page's request** is section 12.1's `signReview` with two lines before every other:
`claimedOrigin`, worded as **"asked by `<origin>`, as claimed by the browser extension's bridge; not proven"**, and the
account that would sign. `reviewLinesShown`, the settle time and `confirmLive` hold as everywhere. The answer to the
page is the signature or a refusal's name, nothing else.

Rules:

- **The origin is a claim.** The app's local socket is the user's own, with owner-only rights, and takes requests only
  from the paired extension's key; still, any program running in the user's session can read what the browser stores
  and speak as the bridge, naming any origin. The app cannot tell. That residual is stated on the bridge's settings
  screen and on every review's first line; the review of the decoded data, not the origin, is what the user signs by.
- **Nothing before pairing:** no account, no connected list, no chain, and no difference in the answer that tells a
  page whether the app runs.
- A request is data: it never replaces or dismisses a flow; it is one pending notice (as a deep link, section 2.2's
  events aside), waits behind the unlock, and is dropped with `BridgeRequestGone` when the profile locks.
- A pending request starts nothing by itself: no read, no proof, no signature before the user opens it.

## 13. Gate — SPECIFIED## 13. Gate — SPECIFIED

Direction (owner 2026-11-27, D24, D30; PLANNED, the Rust plan's group VM): this text becomes the crate `app-viewmodel`
in this directory (types and a shared presenter for the flows) and flow fixtures in `flows/<screen>/<name>.json`, replayed
at three levels (presenter, binding, rendering) by every front-end and by the SCaaS terminal UI, which pins a `scaas-app`
commit and replays the same fixtures. Until the crate exists, the rules below are checked by review.

- No section names a toolkit type or a name of the Nim backend; the only exception is the source paths cited in Appendix A (checked by a text search over this file before a commit).
- Every action's errors are names of contract §7, of `scaas-matrix`, of `scaas-profile` or of the SDK and its app cores.
- A front-end's view model (Qt C++ models, Dart in F2, Rust in X, TypeScript in the Tauri plan's T3) uses exactly the names
  of this file; a name outside it is a defect of the front-end or a missing row here, added here first.
- **One fixture set for both form factors** (section 2.1): a fixture holds `selection`, `open` and flow states and no
  window size; the rendering level replays each fixture twice, at a wide and at a narrow size, and both must show every
  role the contract lists for the state.
- No view model holds a secret: no mnemonic word, passphrase, key byte, recovery key or revealed vault field is a role
  or a value that outlives the action that returned it for display (a type-rule test in `app-viewmodel`, VM1).

## Appendix A. What was learned from the Status app

Read at upstream `status-im/status-app` commit `0c1b85ece5` (the checkout `scaas-app-status`, and the fork's base; the
fork's diff under `ui/`, `src/app`, `src/app_service`, `storybook/` and `mobile/` is empty). Paths are relative to that
checkout. The repository's licence is MPL-2.0 (`LICENSE.md`); the files read carry no per-file header, and MPL-2.0
covers each file. Two files carry another licence and are **not** a source for anything here:
`ui/StatusQ/src/StatusQ/Layout/LayoutChooser.qml` (Qt commercial or GPL-3.0-only) and
`ui/app/AppLayouts/Browser/panels/FindBar.qml`.

### A.1 Per screen: source, taken, left out

| Section | Learned from | Taken | Left out, and the assumption it rests on |
|---|---|---|---|
| 2 Navigation, panes, back | `ui/StatusQ/src/StatusQ/Layout/StatusSectionLayout*.qml`, `ui/StatusQ/src/StatusQ/Core/Theme/ThemeUtils.qml`, `ui/app/mainui/AppMain.qml`, `ui/app/mainui/panels/PrimaryNavSidebar.qml`, `ui/StatusQ/src/StatusQ/Core/Utils/NavigationHistory.qml`, `ui/StatusQ/src/StatusQ/Popups/Dialog/StatusDialog.qml` | one model layer under two layouts; selection in the model, the visible pane in the layout; one `back` order (dialog, inner detail, pane, section, leave) | the pane index kept in a view; a gesture that clears a shared preference; back handled differently in the wide layout; sections' history stacks as view objects |
| 4 Onboarding | `src/app/modules/onboarding/states.nim`, `ui/app/AppLayouts/Onboarding/`, `ui/imports/shared/views/PasswordView.qml`, `ui/imports/shared/panels/EnterSeedPhrase.qml` | create and import paths; password score as a hint only; one field per word and whole-phrase paste (its suggestions only where a toolkit's own field can give them, section 4); four words typed back | keycard, sync by pairing code, "log in with a profile" (Status's own messaging identity and status-go's accounts); verifying the words only later from Settings (we verify before the seed exists) |
| 5.1 Accounts | `src/app/modules/main/wallet_section/accounts/`, `overview/`, `src/app/modules/shared_models/wallet_account_item.nim`, `keypair_*.nim` | account order as the user sets it; `canSign`; a balance kept until its account appears; never a false 0 | `emoji`, `colorId` (brand look); key-pair `operability`, `syncedFrom`, `migratedToColdWallet` (keycard, device sync); the undeletable default account (one key pair for chat and wallet); fiat totals (status-go's market service); watch-only accounts (PLANNED, question Q3) |
| 5.2, 5.3 Assets | `src/app/modules/shared_models/assets_aggregator.nim`, `token_selector_builder.nim`, `src/app/modules/main/wallet_section/all_tokens/`, `assets/`, `src/app_service/service/wallet_account/balances_grouping.nim`, `ui/StatusQ/src/wallet/managetokens*.cpp`, `storybook/src/Models/{TokenGroupsModel,GroupedAccountsAssetsModel,FlatTokensModel}.qml` | a group key that is a cross-chain id and never the symbol; per-chain rows under a group; show, hide and order per group; the chain's coin not hidable; sort by name, amount or position | `tokenKey` = `<chainId>-<address>` with a zero address for the coin (EVM only: ours is (`chain`, `tokenId`)); `marketDetails`, `currencyPrice`, `change24hour` (status-go's market proxy); `communityId`, `soulbound`, `ownerToken` (communities); an error on a balance shown as "loading" (ours is a named state) |
| 5.4 Saved addresses | `src/app/modules/main/wallet_section/saved_addresses/`, `ui/app/AppLayouts/Wallet/popups/AddEditSavedAddressPopup.qml` | the checks: name unique per environment, address valid, not saved twice, not an own account; the address fixed once saved | `ens`, `colorId`, checksum-only warnings (EVM and ENS); "belongs to a contact" (the messaging identity) |
| 6 Send | `src/app/modules/main/wallet_section/send_new/`, `ui/app/AppLayouts/Wallet/popups/simpleSend/`, `ui/app/AppLayouts/Wallet/views/{RecipientView,TransactionSettings}.qml`, `ui/imports/shared/popups/send/views/AmountToSend.qml` | recipient groups (recent, saved, own); a change of the form voids the quote and an old answer is dropped; well-formed and affordable as two separate checks; fee levels (PLANNED) | routes, bridges, swaps, approvals (`fetchSuggestedRoutes`: status-go's router, EVM only); ENS resolution; the native reserve as a percentage of the balance; the router's `WR-`/`WPP-` codes; trimming excess decimals |
| 7 Receive | `ui/app/AppLayouts/Wallet/popups/ReceiveModal.qml` | account selector, QR, copy | one address for every chain (EVM only: ours is per chain with its warning) |
| 8 Activity | `src/app/modules/main/wallet_section/activity/`, `ui/app/AppLayouts/Wallet/stores/ActivityFiltersStore.qml`, `ui/imports/shared/views/HistoryView.qml` | the empty-filter rule; period presets; a filter session that drops stale pages; "new rows" without moving the list; the incomplete-history warning | types `Swap`, `Bridge`, `Approve`, `Mint`, NFT fields (EVM, status-go's indexer); the status `Complete` beside `Finalized` (ours are the contract's four) |
| 9.1, 9.4 Endpoints, chains | `src/app/modules/main/wallet_section/networks/`, `ui/app/AppLayouts/Profile/views/wallet/{NetworksView,EditNetworkForm}.qml` | a test of an endpoint that names the result (`ok`, unreachable, another chain); "hide the last chain shows all" | one main and one fallback URL (ours is a list with a policy); a limit of five active chains; RPC credentials as values in a model (ours names where the credential is) |
| 11.2 Room list | `src/app/modules/main/chat_section/{model,item,view}.nim`, `ui/app/AppLayouts/Chat/views/ContactsColumnView.qml` | unread and mention counts apart; a muted room adds no unread but its mentions count; mute until a time; mark read and keep unread; order by last event | categories, community permissions, `trustStatus`, `onlineStatus`, contact requests and the mutual-contact send gate (Status's messaging network and its public-key identity); threads |
| 11.3, 11.5 Conversation | `src/app/modules/shared_models/message_model.nim`, `src/app/modules/main/chat_section/chat_content/messages/`, `src/app_service/service/message/message_cursor.nim`, `ui/imports/shared/views/chat/MessageView.qml`, `ui/imports/shared/status/StatusChatInput.qml`, `src/app/modules/shared_models/message_reaction_model.nim` | paging that always answers; the optimistic echo; a status that never goes back; edit, delete with a tombstone, reply with its preview states, reactions with rollback, pins as a second list; the grouping rule; the unread line; a draft per room; jump to an event | `delivered` and `expired` (delivery semantics of Status's network); `Gap` rows and `fillGaps` (its store nodes); `@0x<public key>` mentions, `compressedKey`, `emojiHash` (its identity); stickers, `transactionParameters`, payment requests (one key pair for chat and wallet; status-go); link previews and their unfurl settings (a fetch that tells a third party what was read); Discord and bridge messages |
| 11.5 Members, search | `src/app/modules/shared_models/member_model.nim`, `src/app/modules/main/app_search/` | members with a role and membership; search results that jump to the event | `pubKey`, ENS, nicknames, `isContact`, `airdropAddress`, `requestToJoin*` (contacts, communities) |
| 11.4 Verification | — | nothing: Status's contact verification is a manual "mark as verified" | ours is Matrix's emoji comparison, from `scaas-matrix` |
| 12.1 Review | `ui/app/AppLayouts/Wallet/popups/SignTransactionModalBase.qml`, `ui/imports/shared/popups/walletconnect/DAppSignRequestModal.qml` | the review as its own surface with the account, the chain and the fee apart; reject always reachable | its content: it shows the raw request text, not named fields. Ours is the SDK's field list |
| Activity centre | `src/app/modules/main/activity_center/` | "seen" (the badge) apart from "read" | every notification type but mentions and replies (contact requests, communities, device pairing, news); and **no notification at all** for a pool note or a received payment (section 1.3) |

### A.2 Left out of chat for good

| Status has | It rests on | Ours |
|---|---|---|
| Contact requests, the mutual-contact gate before a 1:1 send, block and trust marks on a contact | chat over its own messaging network, identity by chat key | Matrix membership: an invite accepted or not |
| Chat key, `compressedKey`, emoji hash, generated alias | one key pair for chat and wallet | a Matrix user id; a UA for PqChat; no link between a Matrix login and a seed |
| Communities, categories, token-gated permissions, member airdrop address | its communities backend | absent (D4) |
| `delivered`, `expired`, mail-server gaps | its delivery model | `sending`, `sent`, `failed`; `timelineGap` re-reads |
| Sending a transaction or a payment request inside a chat by the sender's chat key | one key pair for chat and wallet | a payment request names a UA and is section 12.9's invoice |
| Link previews, stickers, GIFs | status-go services, third-party fetches | none |

### A.3 Copy or learn

Learning is the default: behaviour and structure are written again. A close port is worth its MPL-2.0 file only where
the logic is non-trivial and independent of the toolkit and the backend:

| Source file | Lines | Verdict |
|---|---|---|
| `ui/StatusQ/src/markdownparser.cpp`, `markdownast.cpp`, `markdownhtml.cpp` | about 1,850, with tests | **Worth a close port** for `bodyFormatted` (section 11.5), with its mention, wallet-address and ENS rules replaced. If ported: a file of its own in `app-viewmodel` (or in `scaas-matrix`, the SCaaS owner's choice), MPL-2.0, with the notice "derived from status-im/status-app at 0c1b85ece5". Question Q5; default: write our own smaller parser and port nothing |
| `src/app/modules/shared_models/token_selector_builder.nim` (291), `assets_aggregator.nim` (131), `src/app_service/service/wallet_account/balances_grouping.nim` (110) | 532 | **Learn only.** The grouping and the hold-and-replay rule are restated in section 5.2 and are a few dozen lines over our own keys |
| `src/app/modules/shared/model_sync.nim` (the diff core) | 640 | **Learn only**; a keyed list diff is in every toolkit we use |
| `src/app/modules/shared_models/message_model.nim` (status rules, unread line, quote updates) | 1,163 | **Learn only**; the rules are in section 11.3, and its 36 KB test file is a source of cases for our fixtures, read, not copied |
| `src/app_service/service/message/message_cursor.nim` (55), `src/app_service/service/chat/image_batches.nim` (48) | 103 | **Learn only** |
| `ui/StatusQ/src/StatusQ/Core/LocaleUtils.qml` (amount formatting), `ui/StatusQ/src/StatusQ/Validators/AmountValidator.qml` | about 180 | **Learn only**; ours formats by moving the decimal point on a string and never rounds an amount |
| Every QML layout, popup, store and adaptor | — | **Learn only.** The Qt front-end alone runs the fork's QML, under MPL-2.0 (D20). A front-end's own derived files, if any, are named in its plan |

Never taken, by any front-end: the Status name, its logos, icons, illustrations, the identicon and emoji-hash look, its
colour scheme and its emoji font.

## Appendix B. The terminal UI's view models

`clients/scaas-tui/src/vm/` on SCaaS branch `scaas-tui` at `77e2733a2` (19 modules besides `mod.rs`; its step S3 is not
compiled against `dev` yet, so its names can still move). Its header says its names are provisional until this
contract lands; so where the two differ, **the terminal UI moves** unless the row says otherwise.

**Agree** (the same words, snake_case there):

| Here | There |
|---|---|
| section 12.1 `signReview`: `preparedId`, `chainProfile`, `entry`, `fields`, `signer`, `expiresAt`, `opaque`; `quote`; `payerBalance`; the notes `nothingSigned`, `notAllSigned`, `nothingSent` | `review::Shown` (`id`, `chain`, `entry`, `fields`, `signer`, `expires_at`, `opaque`), `Review` (`quote`, `payer_balance`), `review::Note` |
| the 500 ms settle; every line seen before confirm; input before the first frame dropped | `review::SETTLE`, `Review::{seen, all_seen, drained, confirm}` |
| `jobs`: `op`, `entry`, `from`, `payNo`, `resumed`, `sending`; in flight never an end; `blocked` | `activity::Row`, `Activity::blocking`, `seeds::Dialog::Blocked` |
| registration: `reviewWhole`, per-write review, `ended`; write states `kept`, `stored`, `sent`; ends `left`, `refused`, `notLanded`, `done`; `leftOut` | `registration::{Stage, State, End, Registration}` |
| marks `unverified`, `delegated`, `unlisted` | `accounts::Mark` |
| assets of one account on one chain: `unlisted`, `symbol`, `name`, `amount`, unknown with its reason | `balances::TokenRow`, `balances::State` |
| the two confidential families apart; `proving` | `confidential::Family`, `PROVING` |
| DEX reads and the four operations; no `cancel_all`, no liquidity order | `dex::{Read, Dex}`, `dex::OPS` |
| admin entries with field classes; the creations' preview | `admin::{Entry, CREATIONS, create3_inputs}` |
| chat rows of two kinds and their order; `sessionPreview` and its tree part; the session and tree actions; `chainSpend`; `acknowledgeLeaves` | `chat::{Row, Session, Preview, Tree, Warn, ChatOp, CHAIN_SPEND, ACK}`, `Chat::set_rows` |
| vault rows, items, fields `plain` / `secret` / `opaque`, the 30 s reveal, accept / decline / unlock | `vault::{Row, Item, Field, Val, REVEAL, Offer, VaultOp}` |
| endpoints: `host`, `class`, `label`, `decides`, `tolerance` | `endpoints::{Endpoint, tolerance}` |
| the payer picker: balances as read, the first above 0 as default, the user's pick kept | `send::{Ctx, payer_balance, pick}` |

**Differ:**

| Subject | Here | There | Which side moves |
|---|---|---|---|
| The chain's name | `chainProfile` (the SDK's chain-profile key) in section 12; `chain` (contract §1) in the native half | `chain` everywhere | the terminal UI, to `chain_profile` in its view models: it has no native half, but the fixtures it replays do |
| The lane | `lane` | `batch` (`Row::batch`, `BATCH` = "order lane") | the terminal UI: the SDK's word on screen is "lane" |
| An operation's row | `jobs` rows with `jobState`, `inFlightDetail`, `basis` as separate roles | `activity::Row` with `state: Option<OpState>` and `stored` | the terminal UI's is the SDK's own type, which is fine in Rust; the generated types of `app-viewmodel` flatten it. Neither moves; the mapping is VM3's test |
| Screens | four destinations; SCaaS screens open from an account row | `Seeds`, `Accounts`, `Activity`, `Endpoints`, `Settings` as tabs | neither: a terminal has no chat destination (its chat opens from a UA row) and shows seeds and endpoints as tabs. `Screen` stays the terminal UI's own; the fixtures name destinations, and its replay maps them (CLI-TUI-0019) |
| Chat's home | a destination; the session list is per open profile over every UA | `View::Chat` of one UA row | the terminal UI when it gains user profiles (its T15); until then its per-row view is a filter of this list |
| The seed list's marks | roles `locked`, `backupPending`, `shortSeed`, and the warning `imported_key` | `seeds::Mark` (`Unlocked`, `Locked`, `BackupPending`, `ShortSeed`, `ImportedKey`) | the terminal UI's marks are these roles drawn as words; no move |
| Backup's gate | `intro` → `reauth` → `reveal` → `verify` (four words) | a typed word `reveal`, three words checked at the SDK's positions, a scrollback purge | **this contract moves on the count**: in the `scaas` build the SDK chooses the positions and their number (`SeedBackup`), so `verifyWords` takes the positions the core gives (three there, four in the default build's core). The typed gate and the purge are the terminal's own |
| Hidden sets of a seed | not in this contract | `seeds::HiddenSet`, `Kind::Hidden` | **this contract is missing it**: PLANNED here as a row of section 4 when the app-core contract gains the SDK's hidden-set call (the native half has the BIP-39 passphrase field instead) |
| Clipboard | the address, a UA id, an operation id; a vault field with a 30 s clear | public values only, never a secret (`vm::Public`, CLI-TUI-0014) | neither: a terminal cannot clear a clipboard it does not own, an app's shell can (CLI-PQV-0016 H4 names the exception) |
| Asset grouping, hidden assets, saved addresses, activity filters | sections 5.2 to 5.4, 8 | none | the terminal UI gains them, or leaves them out by its own spec; nothing here moves |
| Pools, taxed payment, gas-fee accounts, the chat's two chains, user profiles | sections 12.2, 12.7 to 12.9, 12.14, 12.12 | not built (the L7 order's rows 4 and 6 to 13) | both are written from the same SCaaS lists (§23.17, §28.17, the taxed payment's §7, the fee plan's Part C); whichever is built second takes the first's names |
| Topics | PLANNED | `topics::*` (884 lines) | this contract, when the owner opens the screens: it takes the terminal UI's names |
