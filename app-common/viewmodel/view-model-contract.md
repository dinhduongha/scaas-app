# View-model contract

What each kept screen of scaas-app shows and does, the same for every front-end: Qt, Flutter, Dioxus, and Tauri with
React (and, later, that React UI on the web and in a browser extension). A front-end has "done a screen" when it shows
every role of the screen's lists and values, offers every action, handles every event and follows the flow's states as
written here. Nothing below names a toolkit type: a **list** is an ordered collection of records, each record has named
**roles**; a **value** is one named field; an **action** takes named parameters and ends in a result or one error name of
the app-core contract; an **event** arrives from the core without being asked for.

Status: **SPECIFIED** (task B10 of the Qt repository's plan, `scaas-qt-wallet-client/docs/superpowers/plans/2026-11-17-scaas-app-next.md`).
No front-end implements it yet. Everything cryptographic behind it is `UNAUDITED`.

Sources. Byte formats, error names and rules are those of [the app-core contract](../spec/app-core-contract.md) (cited as
"contract §n"); this text adds no format of its own except the account list of section 3. Screen scope is decision D4 of the
Qt repository's spec `2026-11-17-scaas-app-three-frontends.md`. The flows were learned by reading the Status desktop app's QML
(layouts, stores, storybook pages and stubs; the screen-to-file table of the SCaaS research `docs/research/pqchat-client-options.md`
§11.1) and the stub inventory of the Qt front-end (task B9). This text is written in our own words: no Status file, text or
translation is in it (owner 2026-11-27). Screenshots were not used.

## 1. Conventions — SPECIFIED

- **Ids.** Chains, environments and error names are the contract's (contract §1, §7). A seed is named by its `seedId`
  (contract §2.1 `id`), an account by its `accountId` (section 3).
- **Amounts** are decimal strings in the chain's smallest unit, as in the contract (§5.1). A front-end formats them for
  display; it never computes with floating point and never sends a formatted string back to the core.
- **Errors.** Every action ends in success or exactly one error name of contract §7. A front-end maps each name to a
  message; it never shows the raw text of a lower layer. No message shows a secret, a mnemonic word, a passphrase, a URL
  credential or a token.
- **Warnings** come back beside a success and must be shown where this text says: `short_seed` (contract §2.3), the
  non-ASCII BIP-39 passphrase warning (contract §2.3), the unencrypted-room label and "Matrix encryption is not
  post-quantum" (contract §11.1), "pending, not failed" (contract §6.5).
- **Lock.** "Locked" means every seed is locked (contract §2.4). While locked, `derive` and `sign` end in `Locked`; screens
  that need them show the unlock screen first and return to where they were after it.
- **Build marks.** A section or row marked **`scaas` build only** exists only when the build has the SCaaS feature; a default
  build has no such screen, no hidden entry to it and no stub of it.
- **Environment.** One value for the whole app, `mainnet` or `testnet` (contract §1). Switching it reloads every list below;
  it never changes a seed or an account record.

## 2. Navigation — SPECIFIED

Top-level destinations, in this order: **Accounts**, **Activity**, **Chat**, **Settings**. Onboarding replaces them until
the vault holds at least one seed. Send, Receive and Backup open from Accounts and Settings as flows over the current
screen. A front-end chooses its own layout (a side bar on desktop, a bottom bar on a phone); the destinations and their
order are fixed. Every screen of the Status app outside D4 (communities, browser, market, home page, ENS, stickers,
keycard, swap, buy, collectibles, traffic dashboards) is absent; nothing links to it.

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
account exists in both environments.

## 4. Onboarding and unlock — SPECIFIED

The first screen while the vault has no seed, and the unlock screen after.

**Values:** `vaultExists` (bool), `seeds` (list, below), `environment`.

**List `seeds`:** `seedId`, `label`, `words` (12 to 24), `shortSeed` (bool), `locked` (bool).

**Actions:**

| Action | Parameters | Result | Errors |
|---|---|---|---|
| `generateMnemonic` | — | 24 words, held by the core; the front-end receives them only to show them once (section 10) | `Internal` |
| `createSeed` | `label`, `vaultPassphrase`, `confirmedWords` (the words the user typed back, section 10) | `seedId` | `VaultFormat` (label), `VaultIo`, `MnemonicInvalid` (a typed-back word wrong) |
| `importSeed` | `label`, `mnemonic`, `vaultPassphrase` | `seedId`, warning `short_seed` for 12 to 21 words | `MnemonicInvalid`, `VaultFormat`, `VaultIo` |
| `unlock` | `seedId`, `vaultPassphrase`, `bip39Passphrase` (may be empty) | nothing; warning when `bip39Passphrase` is not ASCII | `VaultOpen`, `VaultParams`, `VaultVersion`, `VaultFormat`, `VaultIo` |
| `unlockAll` | `vaultPassphrase`, `bip39Passphrase` | the `seedId`s it opened; the others stay locked | as `unlock`, per seed |
| `lock` | — | nothing | — |

**Events:** `locked` (the core locked every seed: the user asked, or the platform's idle or background rule fired).

**Flow states:** `start` → (`create` | `import` | `unlock`).
`create`: `chooseLabel` → `setPassphrase` (typed twice, a strength hint) → `showWords` → `confirmWords` → `done`.
`import`: `chooseLabel` → `enterWords` (the `short_seed` warning shown before continuing) → `setPassphrase` → `done`.
`unlock`: `chooseSeed` (or "all") → `enterPassphrase` → optional `bip39Passphrase` (a separate, plainly labelled field:
"an empty one opens your main accounts; another opens a different set") → `done`.
Any state can go `back` to the previous one; `cancel` returns to `start` and the core forgets every word it holds for the
flow. A wrong vault passphrase stays in `enterPassphrase` with `VaultOpen`. After `done` the app shows Accounts.

The platform biometric gate (a key-encryption key behind the OS) is a front-end option over `unlock`: it never stores the
vault passphrase in clear and never replaces the `VaultOpen` check (the per-toolkit table of the Qt repository's spec, section 5).

## 5. Accounts and assets — SPECIFIED

**List `accounts`** (section 3, plus derived roles): `accountId`, `seedId`, `seedLabel`, `chain`, `name`, `address`,
`balance` (decimal string, smallest unit), `symbol`, `decimals`, `balanceState` (`loading` | `fresh` | `stale` | `failed`),
`balanceError` (an error name when `failed`), `shortSeed` (from the seed).

**Values:** `environment`, `locked`.

**Actions:**

| Action | Parameters | Result | Errors |
|---|---|---|---|
| `addAccount` | `seedId`, `chain`, `index`, `name`; `type` (`bitcoin`), `substrateChain` and `junction` (`polkadot`) | `accountId` and its address | `Locked`, `ChainUnknown`, `IndexUnsupported`, `JunctionInvalid`, `BackendUnavailable`, `VaultIo` |
| `renameAccount` | `accountId`, `name` | nothing | `VaultFormat`, `VaultIo` |
| `removeAccount` | `accountId` | nothing; the seed is untouched | `VaultIo` |
| `refreshBalances` | `accountId` or all | nothing; results arrive as events | — |
| `copyAddress` | `accountId` | the address string, for the clipboard | `Locked` |

**Events:** `balanceUpdated` (`accountId`, `balance`, `balanceState`, `balanceError`), `accountsChanged`.

A balance read goes through the chain's endpoint list (contract §6). `EndpointAllFailed` or `EndpointNoMajority` shows the
last known balance as `stale` with the error named, never as zero.

Native tokens only in this version; a token list per chain is a later row.

## 6. Send and review — SPECIFIED

A flow from an account. The review shows the transaction **decoded from the bytes the core will sign**, never from the form.

**Flow states:** `compose` → `quote` → `review` → `signing` → `broadcast` → (`pending` | `included` | `final` |
`rejected`), with `back` from `quote` and `review` to `compose`, and `cancel` before `signing`.

**Values in `compose`:** `fromAccountId`, `to`, `amount` (decimal string), `memo` (`cosmos` only), and per chain the
options of the contract's unsigned transaction a user may set: `createAccount` (`stellar`), `bounce` (`gram`). A
`bitcoin` send always returns change to a `change = 1` address of the same account; the user does not choose it.

**Values in `quote`** (filled by `quote`, from the chain's endpoints): the fee fields of the chain's unsigned transaction
(contract §5.1: `maxFeePerGas` and `maxPriorityFeePerGas`, `gasLimit`; for `bitcoin` the chosen `inputs` and the explicit change
output, the fee being inputs minus outputs; the Cosmos `fee`; and so on), `feeTotal` (smallest unit of the fee's asset), `feeAsset`, `nonceOrSequence`, `expiry` where the chain has one.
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

**Events:** `txState` (`txId`, `pending` | `included` | `final` | `failed`, block, confirmations; `failed` only from a
decisive read at a final block, contract §6.5).

Rules: `sign` is reachable only from the `review` state of the same handle; a changed field after review returns to
`compose`. A fee of 0 is a normal value, shown as such. After `Rejected` the screen says the transaction may
still land and offers no automatic re-send; after `Sent` it says it may never land (contract §6.5). A transaction is
"failed" only when a decisive read at a final block says so; until then it is "pending".

## 7. Receive — SPECIFIED

**Values:** `accountId`, `chain`, `address`, `environment`, `qrPayload` (the address, or the chain's URI form where one is
standard: `bitcoin:`, `ethereum:` with the chain id), `addressWarning` (Bitcoin: "send only Bitcoin"; GRAM: the
bounceable or non-bounceable form; Polkadot: the Substrate chain whose prefix the address uses).

**Actions:** `selectAccount` (`accountId`), `nextAddress` (`bitcoin` only: the next unused receive index), `copyAddress`.

No action signs or reads a node except `nextAddress`'s use check.

## 8. Activity — SPECIFIED

**List `activity`:** `txId`, `accountId`, `chain`, `direction` (`out` | `in` | `self`), `counterparty`, `amount`,
`symbol`, `fee`, `state` (`pending` | `included` | `final` | `failed`, as section 6), `time` (block time when known, else the time the
app sent it), `explorerUrl` (from the environment's settings, or empty).

**Values:** `filters` (`accountIds`, `chains`, `states`, `from`, `to`), `hasMore`, `loading`.

**Actions:** `setFilters` (the filter values), `loadMore`, `refresh`, `openTx` (`txId`: the decoded view of section 6).

**Events:** `activityChanged` (rows added or updated).

Outgoing rows come from what this app sent (its own record of `txId`s); incoming rows from the chain's endpoints where the
chain offers a history read. A row in `pending` never turns into "failed" by a timer.

## 9. Settings — SPECIFIED

### 9.1 Endpoint lists

Contract §6. Per (chain, environment):

**List `endpoints`:** `url` (shown without its credential), `class` (`default` | `named` | `discovered`), `label`,
`authName` (the name of the environment variable or file holding the credential, never its value), `lastResult`
(`ok` | an error name | unknown).

**Values:** `readPolicy` (`failover` | `strict_majority`), `chainUid` (shown when pinned).

**Actions:**

| Action | Parameters | Errors |
|---|---|---|
| `addEndpoint` | `chain`, `environment`, `url`, `label`, `authName` (optional) | `EndpointScheme`, `Argument` (a duplicate) |
| `removeEndpoint` | `chain`, `environment`, `url` | `EndpointListEmpty` (the last one) |
| `moveEndpoint` | `chain`, `environment`, `url`, `position` | — |
| `setReadPolicy` | `chain`, `environment`, `readPolicy` | `Argument` (strict majority with one endpoint or without a pinned `chainUid`) |
| `testEndpoint` | `chain`, `environment`, `url` | the chain identity check's result |
| `resetToDefaults` | `chain`, `environment` | — |

### 9.2 App

**Values and actions:** `environment` (`setEnvironment`), `language` (`setLanguage`: `en`, `vi`), `theme` (`setTheme`:
`light`, `dark`, `system`), `autoLockMinutes` (`setAutoLock`), `biometricUnlock` (`setBiometricUnlock`, where the
platform has it), `about` (version, ABI version, build features, licences).

### 9.3 Seeds

**List `seeds`** as section 4. **Actions:** `renameSeed` (`seedId`, `label`), `changeVaultPassphrase` (`seedId`, `old`,
`new`; errors `VaultOpen`, `VaultIo`), `removeSeed` (`seedId`, after a typed confirmation; its accounts are listed as
"seed removed"), `backupSeed` (section 10).

## 10. Backup — SPECIFIED

Showing the words of a seed again, and the confirmation at creation.

**Flow states:** `intro` (what the words are, that anyone holding them holds the funds) → `reauth` (the seed's vault
passphrase; not needed in creation) → `reveal` (the words, numbered, shown only while the user holds the screen open;
no copy action) → `verify` (the user types back four words chosen at random by position) → `done`.

**Actions:** `revealWords` (`seedId`, `vaultPassphrase`): the words for display only; errors `VaultOpen`. `verifyWords`
(`seedId`, `positions`, `words`): ok or `MnemonicInvalid`. `cancel`: the core forgets the words.

The words never reach a log, the clipboard or any storage; the screen is marked secure where the platform allows it,
so the system does not capture it.

## 11. Chat (Matrix) — SPECIFIED, every build

Contract §11. Ordinary Matrix chat, end-to-end encrypted by Matrix (Olm / Megolm). Every conversation screen says that this
encryption is not post-quantum where it describes protection.

### 11.1 Login

**Values:** `loginState` (`loggedOut` | `discovering` | `loggingIn` | `loggedIn` | `restoring`), `userId`, `deviceId`,
`homeserver`.

**The login belongs to the open user profile** (owner 2026-11-27, D33). Each profile has its own Matrix login, session,
store, keys and device id; nothing is shared between profiles, and no screen shows one profile's rooms or messages in
another. Switching profiles closes the current client first: every chat list is emptied and `loginState` becomes
`loggedOut`; when the next profile opens, its own session is restored (`restoring`) or its login screen is shown.

**Actions:** `discover` (`homeserverUrl`; `EndpointScheme`, `MatrixLogin`), `loginPassword` (`userId`, `password`;
`MatrixLogin`), `loginSso` (opens the system browser; `MatrixLogin`), `logout` (`MatrixSession`).

**Events:** `loginStateChanged`, `sessionInvalid` (`MatrixSession`: back to `loggedOut`).

Lock of the vault does not log out of Matrix (contract §11.3). **While the vault is locked, chat stays available**
(owner 2026-11-27, D23): Matrix chat needs no seed. Locking the user profile closes the Matrix client, whose store key is
a sealed item of the profile (D26, contract §11.4); the next open of the profile shows `restoring`. A front-end that
wants chat hidden behind the app's own lock offers that as a separate setting, off by default.

### 11.2 Room list

**List `rooms`:** `roomId`, `name`, `lastEventText` (or "undecryptable"), `lastEventTime`, `unread`, `encrypted` (bool),
`verification` (`verified` | `unverified` | `changed`), `kind` (`direct` | `group`).

**Actions:** `createDirect` (`userId`; the room is encrypted from its first event; `MatrixSend`), `openRoom` (`roomId`).

**Events:** `roomsChanged`.

### 11.3 Conversation

**List `timeline`** (paged, newest last): `eventId`, `sender`, `senderDevice`, `time`, `body`, `state` (`sending` |
`sent` | `failed`), `decryption` (`ok` | `undecryptable`), `deviceVerification` (`verified` | `unverified` | `changed`),
`kind` (`text` | `pqchatNeedsScaasBuild` | `notice`).

**Actions:** `loadOlder` (`roomId`), `sendText` (`roomId`, `text`; `MatrixSend`), `retrySend` (`eventId`).

**Events:** `timelineChanged` (`roomId`, inserted and updated rows).

An undecryptable event is a row with `decryption = undecryptable`, never an empty or missing row. In the default build a
`net.scaas.pqchat.v1` event is a row of kind `pqchatNeedsScaasBuild`, never shown as a message. An unencrypted room carries
a label on the conversation header.

### 11.4 Device verification and recovery

**Flow states (verification):** `requested` → `accepted` → (`sasEmoji` | `qrShow` | `qrScan`) → `confirm` → (`verified`
| `mismatch` | `cancelled` | `timedOut`). **Actions:** `startVerification` (`userId` or own device), `accept`,
`confirmMatch`, `reportMismatch`, `cancel`. **Events:** `verificationStep` (state, the emoji list or the QR payload).
Errors: `MatrixVerification`.

**Recovery:** `setupRecovery` → the recovery key shown once with the warning that losing every device and the key loses
the history; `enableKeyBackup` (off until the user turns it on); `useRecoveryKey` (`key`). Errors: `MatrixStore`,
`MatrixVerification`.

## 12. SCaaS screens — `scaas` build only, SPECIFIED as a frame

Each part is written out in full with the SDK module that serves it (the Rust plan's F5 and Qt plan's C1 to C5). Until
then this section fixes only what each screen must show.

| Screen | Must show | Rule |
|---|---|---|
| UA accounts | the Universal Account per chain, its registration job state | keys and signatures from `ua-rs` through `scaas-sdk` only |
| `mtx*` review | every named field of the typed record, the signer kind, the fee (0 is normal), the relayer, then the job state as the node reports it | the decoded record is shown before signing; no packed bytes on screen |
| PqChat | sessions as their own list, beside Matrix rooms and never mixed with them; 1:1 first; restored from chain state | a PqChat session is never shown as a Matrix room, nor a room as post-quantum |
| PqVault | the vault's entries as the app core exposes them | plaintexts only for the user who asked, never to another party |
| Confidential balances | Zether and PQZ as **two separate values**, each absent when its module is absent | no flow decrypts a ciphertext someone else chose and shows the result (ARCH-POS-13) |

## 13. Gate — SPECIFIED

Direction (owner 2026-11-27, D24, D30; PLANNED, the Rust plan's group VM): this text becomes the crate `app-viewmodel`
in this directory (types and a shared presenter for the flows) and flow fixtures in `flows/<screen>/<name>.json`, replayed
at three levels (presenter, binding, rendering) by every front-end and by the SCaaS terminal UI, which pins a `scaas-app`
commit and replays the same fixtures. Until the crate exists, the rules below are checked by review.

- No section names a toolkit type or a name of the Nim backend (checked by a text search over this file before a commit).
- Every action's errors are names of contract §7.
- A front-end's view model (Qt C++ models, Dart in F2, Rust in X2, TypeScript in the Tauri plan's T3) uses exactly the names
  of this file; a name outside it is a defect of the front-end or a missing row here, added here first.
