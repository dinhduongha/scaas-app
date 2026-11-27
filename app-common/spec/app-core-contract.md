# App-core contract

What `app-core-qt` (C++) and `app-core-rust` (Rust) both implement. Written once, here. A difference between a core and
this text is a bug in the core. Nothing below names a Qt, Flutter or Rust type: values are bytes, strings, integers and
JSON with named fields.

Every section carries a status tag: **SPECIFIED** (written, not built to this text) or **BUILT** (code and tests in both
cores). Today every section is SPECIFIED. Everything cryptographic here is `UNAUDITED`.

Sources: the owner's rulings of 2026-11-17 (recorded in the Qt repository,
`scaas-qt-wallet-client/docs/superpowers/specs/2026-11-17-scaas-app-review.md` section 0, and
`2026-11-17-scaas-app-three-frontends.md`). SCaaS rule ids (`CLI-UAL-01`, `ARCH-POS-15`, …) are defined in the SCaaS
repository, `docs/decisions.md`.

**`[= ua-rs-native]`** marks a value that must equal the one in the SCaaS-side spec for `ua-rs` as a native backend
(`docs/superpowers/specs/2026-11-17-ua-rs-native.md` in the SCaaS repository, branch `ua-rs-native`, itself SPECIFIED).
This text was compared with that spec at its commit `87a9608ea` (2026-11-17); what was aligned is listed in [section 9.1](#91-comparison-of-2026-11-17).

## 1. Scope — SPECIFIED

- The app core owns: the vault, the derivation of **native** chain keys, the signing of **native** transactions, the
  endpoint lists for native chain RPC.
- It never derives, stores, encodes or signs a SCaaS kind (a Universal Account, an `mtx*` record, PQZ, Zether, PqChat).
  Those exist only in the `scaas` build, through `scaas-sdk` and `ua-rs` (`CLI-UAL-01`, in force from `scaas-sdk`
  down). A request to a native backend that names a SCaaS kind is refused with `ScaasKindRefused`.
- It does not own chat. Chat is a separate crate under the same contract: [section 11](#11-chat--specified).
- It does not own the SCaaS app cores (`pqchat-core`, `pqvault-core`): they sit above `scaas-sdk` in the app's one Rust
  library, [section 12](#12-one-rust-library-per-app-the-app-cores-above-scaas-sdk--specified).
- No screen, script or web page reaches a raw "sign this message" call. The only signing entry is
  `sign(chain, unsigned transaction)` of [section 5](#5-backend-interface--specified).

Chain ids used throughout: `evm`, `hedera`, `bitcoin`, `cosmos`, `solana`, `stellar`, `near`, `sui`, `aptos`, `gram`,
`polkadot`. Environments: `mainnet`, `testnet`, one value for the whole app. The app core maps names at the `ua-rs`
boundary: `gram` is `ton`, `hedera` is `hedera_ecdsa`, and `bitcoin` is `bitcoin_p2wpkh` or `bitcoin_p2tr` by the
account's type.

## 2. Vault — SPECIFIED

One file, one format, in every build and in both cores. The vault belongs to the app, not to a backend. Switching a
build flag or a backend never changes it.

### 2.1 File

`vault.json` in the app's private data directory. UTF-8 JSON, no byte-order mark. Binary fields are base64url without
padding.

```json
{
  "format": "scaas-app.vault",
  "v": 1,
  "seeds": [
    {
      "id": "0b9c2f0e-5d0e-4a51-9d3b-6a1f6f6f2a10",
      "label": "main",
      "words": 24,
      "kdf": {"name": "scrypt", "logN": 17, "r": 8, "p": 1, "salt": "<16 bytes>"},
      "aead": {"name": "aes-256-gcm", "iv": "<12 bytes>", "ct": "<ciphertext ‖ 16-byte tag>"}
    }
  ]
}
```

| Field | Rule |
|---|---|
| `format`, `v` | exactly `"scaas-app.vault"` and `1`. Anything else: `VaultVersion`. A core never guesses at another format. The keystore of the Qt client from before this contract is not read |
| `seeds` | one envelope per seed; the order is the display order. An empty list is a valid vault |
| `id` | UUID, lower case, unique in the file. Never reused |
| `label` | 1 to 64 Unicode scalar values, NFC, no control characters; unique in the file |
| `words` | 12, 15, 18, 21 or 24: the word count of the mnemonic. It must match the plaintext length (16, 20, 24, 28, 32 bytes); otherwise `VaultFormat` |
| `kdf` | exactly scrypt with `logN = 17`, `r = 8`, `p = 1` (`N = 2^17`), 32-byte output, a fresh random 16-byte `salt` per envelope. Any other name or parameter is refused with `VaultParams` **before** the KDF runs |
| `aead` | AES-256-GCM, a fresh random 12-byte `iv` on every write of the envelope, tag appended to the ciphertext |

An unknown top-level or envelope field is `VaultFormat`: the file holds nothing a core does not understand.

### 2.2 Envelope

- **Plaintext:** the BIP-39 entropy, raw, 16 to 32 bytes. Nothing else. Not the words, not the 64-byte seed, not the
  BIP-39 passphrase, not a derived key.
- **Key:** `scrypt(NFKC(vault passphrase) as UTF-8, salt, N = 2^17, r = 8, p = 1, 32)`.
- **Associated data:** the UTF-8 bytes of
  `scaas-app.vault|1|<id>|<label>|<words>|scrypt|17|8|1`. Changing a label re-seals the envelope.
- Each seed has its own passphrase and its own envelope. "One passphrase for all" is a front-end convenience: it opens
  each envelope with the same string. A wrong passphrase, an altered envelope and an altered header all give the one
  error `VaultOpen`.

### 2.3 Mnemonics

- A **generated** seed is always 24 words (256 bits of entropy from the operating system's generator).
- An **imported** mnemonic of 12, 15, 18 or 21 words is accepted. The core returns the flag `short_seed` with it; the
  front-end shows the warning at import and wherever that seed is listed. Any other count, a word outside the English
  list or a bad checksum: `MnemonicInvalid`.
- Normalisation before the checksum: NFKD, lower case, single spaces.
- The BIP-39 passphrase is entered at unlock and never written anywhere. An empty one is the main account set; another
  one is a hidden set. A wrong one is not an error: it gives other addresses. The core keeps it **as entered** and hands
  it to the backends unchanged: the BIP-39 seed normalises it (NFKD), the Polkadot derivation of section 3.1 does not.
  The front-end warns on a non-ASCII passphrase: its NFC and NFD forms give one BIP-39 seed but two Polkadot accounts.

### 2.4 Unlock, lock, write

- **Unlock** of a seed: open its envelope, then hand the mnemonic and the BIP-39 passphrase to every backend compiled
  into the build (`unlock` of [section 5](#5-backend-interface--specified)). Nothing secret comes back out of a backend.
- **In the `scaas` build** the core does not open the seed: `scaas-sdk` opens the same vault v1 file itself and the
  mnemonic never leaves it (SCaaS owner ruling 2026-11-17 on the SDK spec's Q-A1 (a): one holder of the secret). Backends
  (a) and (b) get no `unlock` there; they encode and assemble only (section 4, rule 5).
- **Lock:** every backend's `lock`, then the core overwrites the entropy, the 64-byte seed, the passphrases and every
  derived key it holds. After lock, `derive` and `sign` return `Locked`.
- **Write:** to a temporary file in the same directory, `fsync` the file, rename over `vault.json`, `fsync` the
  directory. File mode `0600` where the platform has modes; otherwise the platform's app-private storage. A failed
  write leaves the old file in place and returns `VaultIo`.
- An error message or a log line never contains a secret, a passphrase or a mnemonic word.

## 3. Derivation paths — SPECIFIED

One table. Every backend reads it; no backend uses a default path of its own. `i` is the account index, from 0.
`[= ua-rs-native]` applies to every row.

| Chain | Curve | Path (mainnet) | Testnet differs by | Address |
|---|---|---|---|---|
| `evm` | secp256k1, BIP-32 | `m/44'/60'/0'/0/i` | nothing | last 20 bytes of keccak256 of the public key, EIP-55 |
| `hedera` | secp256k1, BIP-32 | `m/44'/3030'/0'/0/i` | nothing | the EVM alias, as `evm`. No `0.0.N` id is derived |
| `bitcoin` | secp256k1, BIP-32 | BIP-84: `m/84'/0'/0'/k/i`, `k` = 0 receive, 1 change | coin type `1'` (testnet, signet, regtest) | P2WPKH bech32, `bc1q…` / `tb1q…`; regtest `bcrt1q…` (section 3.2) |
| `bitcoin`, Taproot (optional account type) | secp256k1, BIP-32 | BIP-86: `m/86'/0'/0'/k/i`, `k` = 0 receive, 1 change | coin type `1'` | P2TR bech32m, `bc1p…` / `tb1p…`, the BIP-341 key tweak with no script path; regtest `bcrt1p…` (section 3.2) |
| `cosmos` | secp256k1, BIP-32 | `m/44'/118'/0'/0/i` | nothing | bech32 `cosmos`, RIPEMD-160 of SHA-256 of the compressed key |
| `solana` | ed25519, SLIP-10 | `m/44'/501'/i'/0'` | nothing | base58 of the public key |
| `stellar` | ed25519, SLIP-10 | `m/44'/148'/i'` | nothing | `G…` strkey |
| `near` | ed25519, SLIP-10 | `m/44'/397'/i'` | nothing | implicit account: the public key as 64 hex digits |
| `sui` | ed25519, SLIP-10 | `m/44'/784'/i'/0'/0'` | nothing | `0x` + BLAKE2b-256 of `0x00 ‖ public key` |
| `aptos` | ed25519, SLIP-10 | `m/44'/637'/i'/0'/0'` | nothing | `0x` + SHA3-256 of `public key ‖ 0x00` |
| `gram` | ed25519, SLIP-10 | `m/44'/607'/i'` | the testnet flag of the address and the wallet's network id | the address of a W5R1 wallet contract for that public key, workchain 0; never the bare public key |
| `polkadot` | sr25519 | no path: see 3.1 | the SS58 prefix of the chain, nothing else | SS58 with the **chain's** prefix (section 3.1, step 7) |

The secp256k1 and ed25519 rows for the families SCaaS has are the forms of the SCaaS repository,
`docs/clients/signers-clientkeys.md` section 9.

### 3.1 Polkadot

Owner rulings 2026-11-17: sr25519 with the substrate-bip39 derivation, from the bare mnemonic, as the default account of
polkadot.js.

1. Mini-secret: the first 32 bytes of `PBKDF2-HMAC-SHA512(password = BIP-39 entropy bytes, salt = "mnemonic" ‖
   UTF-8(BIP-39 passphrase as entered), 2048 rounds, 64 bytes)`. The password is the **entropy**, not the mnemonic
   sentence: this is not the BIP-39 seed. The passphrase is **not** NFKD-normalised here, as `substrate-bip39` and
   polkadot.js take it.
2. Expand the mini-secret to an sr25519 key pair (the Ed25519 expansion mode).
3. **No junction** by default: the key of step 2 is the account. Every Substrate chain uses the same key; only the
   SS58 prefix of the address differs.
4. An account may carry an optional junction path (`//polkadot`, `//paseo`, …) as a per-account setting, applied to the
   key of step 2. Grammar, chain codes and bounds are exactly those of `ua-rs-native` section 7.3: `//` hard and `/`
   soft junctions of 1 to 64 printable ASCII bytes; a digit-only junction is its `u64` little-endian, any other the
   SCALE string; an encoding of at most 32 bytes zero-padded, a longer one replaced by its BLAKE2b-256; at most 16
   junctions and 512 bytes. Refused with `JunctionInvalid`: a `///` password part, an empty junction, one starting
   with `0x` or `+`, a digit-only one outside `u64`, a digit-only one with a leading zero (`//007`; `//0` itself is
   accepted, and `//7` is the one spelling of that key). A path is public account data, never a constant in a core, never
   a password. A soft-derived key's signatures are not reproducible across tools: verify only.
5. Index: `derive("polkadot", 0)` is the bare account. Any other index without a junction is `IndexUnsupported`;
   further accounts are made with a junction.
6. Signing context: `substrate`.
7. **The SS58 prefix belongs to a chain, not to an environment.** The core's chain table carries one prefix per
   Substrate chain it names:

   | Chain | SS58 prefix |
   |---|---|
   | Polkadot | 0 |
   | generic Substrate (Westend among others) | 42 |
   | Paseo | 42 (read from Paseo's chain spec by task T0 of the `ua-rs-native` plan) |

   The app's `testnet` environment for `polkadot` is Paseo, prefix 42. A prefix outside 0 to 16,383, or 46 or 47, is
   refused.

### 3.2 Bitcoin

- **Two chains per account type:** receive `…/0/i` and change `…/1/i`, for BIP-84 and for BIP-86. An account record and
  every `derive` / `sign` call on `bitcoin` carry `change`, 0 or 1; any other value is `IndexUnsupported`. A change
  output of a transaction goes to a `change = 1` address of the same account.
- **Addresses:** `bc` for coin type 0, `tb` for coin type 1. A regtest address (`bcrt…`) is not produced by a backend's
  address call: the app encodes it from the key's witness program, `(0, HASH160(public key))` or `(1, x(output key))`,
  with the hrp `bcrt` and the same bech32 / bech32m rule. With `ua-rs` as the backend that is its `witness_program()`.

## 4. Chain-to-backend table — SPECIFIED

Three native backends:

| | Backend | Compiled when |
|---|---|---|
| (a) | The C++ codec, `app-common/txcodec/` | always in test targets; in a release binary only where the table needs it |
| (b) | Trust Wallet Core, pinned at 4.8.4 | `SCAAS_BACKEND_TWC` (default on) |
| (c) | `ua-rs` | the `scaas` build only (`SCAAS` / Cargo feature `scaas`) |

Rules:

1. In one build every chain maps to **exactly one** backend. The table is a constant in each core, selected by
   compile-time options; nothing is generated.
2. A chain mapped to a backend that is not compiled is a build error, not a run-time fallback.
3. No SCaaS kind appears in this table.
4. A chain moves from (a) to (b), or to (c), only after the [cross-check](#8-cross-check-gate--specified) passes for
   that chain with both backends. Until then it stays where it is.
5. With (c), `evm` and `hedera` (the EVM alias) are encoded and signed by `scaas-sdk`'s `EvmTx` (an EVM key never signs
   a hash raw). For every other chain the **encoding** stays with (b) or (a): that backend builds the signing preimage,
   the SDK's guarded raw entry signs it (an envelope call for NEAR, Sui and Stellar; a message for Solana, Aptos and
   Polkadot; a bare 32-byte digest only for the Bitcoin sighash), the backend assembles the signed transaction. The
   preimage comes only from a transaction built in this process and the user has seen the decoded transaction first.

| Chain | Default build | `SCAAS_BACKEND_TWC=OFF`, `SCAAS_BACKEND_TXCODEC_SHIP=ON` | `scaas` build |
|---|---|---|---|
| `evm`, `hedera` | (b) | (a) | (c) encodes and signs (`EvmTx`) |
| `bitcoin`, `near` | (b) | (a) | (c) signs, (b) or (a) encodes |
| `solana`, `stellar`, `sui`, `aptos` | (b) where 4.8.4 gives this table's addresses; else (a) | (a) | (c) signs, (b) or (a) encodes |
| `cosmos`, `gram` | (b) where 4.8.4 gives this table's addresses; else (a) | (a) | **open** (point 11): the SDK's raw entry does not cover them yet |
| `polkadot` | (a): Trust Wallet Core 4.8.4 has only ed25519 `m/44'/354'/0'/0'/0'` for Polkadot and no sr25519 signer | (a) | (c) signs, (a) encodes |

The `scaas` build needs `ua-rs-native` merged (Bitcoin, NEAR, Polkadot and the envelope calls); there is no interim in
which the core also opens the seed for a chain `ua-rs` lacks.

The starting state of both cores is every chain at (a); each "(b)" above is a target that rule 4 has to confirm.

## 5. Backend interface — SPECIFIED

One interface for the three backends, the same in both cores.

| Call | Input | Output |
|---|---|---|
| `unlock` | seed id, mnemonic, BIP-39 passphrase | nothing; the backend holds what it needs until `lock` |
| `lock` | — | nothing; the backend wipes what it holds |
| `derive` | chain, environment, seed id, index, optional junction (`polkadot` only), `change` 0 or 1 (`bitcoin` only) | public key, address; for `bitcoin` also the witness program |
| `sign` | chain, environment, seed id, index, optional junction, unsigned transaction | signed transaction bytes, transaction id |

A `bitcoin` unsigned transaction names, per input, the `change` and index of the key that signs it.

- `derive` and `sign` do no network I/O. Everything a transaction needs from a node (nonce, fee, block hash, gas
  objects, expiry) is a field of the unsigned transaction, filled by the caller. A backend never invents such a value.
- Signature rules, `[= ua-rs-native]`: ECDSA is RFC 6979 with no extra entropy, low-S, **no low-R grinding**; Ed25519 is
  RFC 8032; sr25519 is randomized.
- **No off-chain message through the transaction path.** A user's "sign this text" is signed only inside the chain's
  own envelope, built in this process (a NEP-413 payload, a Substrate `<Bytes>…</Bytes>` wrapping, a Solana off-chain
  message header, an Aptos `APTOS\n…` full message), never as raw user bytes; this version of the interface has no
  such call at all. With `ua-rs` as the backend the raw-message path refuses a message that starts with
  `0xff ‖ "solana offchain"` or `"APTOS\n"`; a transaction preimage never starts so.
- `sign` checks every field before it signs; a missing, extra or malformed field is `TxField`, a bad address
  `AddressInvalid`, a bad amount `AmountInvalid`.

### 5.1 Unsigned transactions

JSON with named fields. Amounts are decimal strings in the chain's smallest unit; byte strings are `0x` hex; no
floating point anywhere. One object is one native transfer unless a row says more.

| Chain | Fields | Signed output |
|---|---|---|
| `evm`, `hedera` | `chainId`, `nonce`, `to`, `value`, `data`, `gasLimit`, `maxFeePerGas`, `maxPriorityFeePerGas` | an EIP-1559 (type 2) transaction, RLP. Type 4 (EIP-7702) has no shape here: `TxTypeRefused` |
| `bitcoin` | `inputs` `[{txid, vout, value, scriptPubKey, change, index}]`, `outputs` `[{address, value}]` (the change output is explicit, to a `change = 1` address), `locktime`, `sequence` | a segwit transaction, `SIGHASH_ALL` (BIP-143); Taproot inputs `SIGHASH_DEFAULT` (BIP-341) |
| `cosmos` | `chainId`, `accountNumber`, `sequence`, `fee` `{amount, denom, gas}`, `memo`, `from`, `to`, `amount`, `denom` | `TxRaw`, `SIGN_MODE_DIRECT`, one `MsgSend` |
| `solana` | `recentBlockhash`, `from`, `to`, `lamports` | a legacy transaction: one signature and the message, one System transfer |
| `stellar` | `networkPassphrase`, `source`, `sequence`, `fee`, `timeBounds` `{min, max}`, `destination`, `amount`, `createAccount` (bool) | a v1 `TransactionEnvelope`, XDR |
| `near` | `signerId`, `nonce`, `receiverId`, `blockHash`, `deposit` | a Borsh `SignedTransaction`, one `Transfer` action |
| `sui` | `sender`, `gasPayment` `[{objectId, version, digest}]`, `gasPrice`, `gasBudget`, `recipient`, `amount` | BCS `TransactionData` V1 with the signature over its intent hash |
| `aptos` | `sender`, `sequenceNumber`, `maxGasAmount`, `gasUnitPrice`, `expirationTimestampSecs`, `chainId`, `recipient`, `amount` | a BCS signed transaction; the signature over `sha3_256("APTOS::RawTransaction") ‖ BCS(raw)` |
| `gram` | `walletId`, `seqno`, `validUntil`, `to`, `amount`, `bounce`, `sendMode`, `stateInit` (present exactly when `seqno` is 0) | the external message to the sender's W5R1 wallet, as a bag of cells |
| `polkadot` | `genesisHash`, `blockHash`, `era`, `specVersion`, `transactionVersion`, `nonce`, `tip`, `palletIndex`, `callIndex`, `dest`, `value` | a signed extrinsic, `balances.transferKeepAlive`; the pallet and call indices come from the chain's metadata, supplied by the caller |

## 6. Endpoint lists — SPECIFIED

`ARCH-POS-15` names the app: everything that reads or writes a chain through an RPC takes a **list** of endpoints. This
section follows the rules of the SCaaS network crate `scaas-rpc` (`CLI-RPC-02` to `CLI-RPC-09` in the SCaaS repository,
`docs/clients/scaas-rpc.md`; SPECIFIED there too). Owner 2026-11-17: this contract follows the crate's rules. Where the
two differ, the crate is right and this text is corrected.

### 6.1 The list

- Per (chain, environment): an ordered list of `{url, class, label, auth}`, and its read policy, `failover` (the
  default) or `strict_majority`.
- `class` is `default` (shipped in the release's reviewed list), `named` (added by the user) or `discovered` (found at
  run time by the app).
- `auth` is that endpoint's own credential, sent to that endpoint only, and stored as the **name** of an environment
  variable or of a file, never as the value. A list has no list-wide credential.
- Refused when the list is built: no endpoint (`EndpointListEmpty`); a scheme other than `http` / `https`
  (`EndpointScheme`); two endpoints equal in scheme, host, port and path, compared as parsed URLs, not as strings;
  `strict_majority` with one endpoint; `strict_majority` without a pinned chain identity (`chain_uid`).
- No request follows a redirect: a 3xx is that endpoint's HTTP failure.
- An endpoint answers only for the configured chain: its identity is read and compared before its first answer is
  used; another chain's endpoint is dropped from every read.
- No URL, credential or request body appears in a log line or an error.

### 6.2 Reads, `failover`

- Endpoints are asked in list order. One endpoint answers a whole read; answers of two endpoints are never mixed.
- The next endpoint starts the read again when the current one: fails in transport; times out; answers **any HTTP error
  status** (5xx, 429, 401, a 3xx included); answers an error that is no chain refusal; answers too large, too deep or
  malformed; is another chain; or, being a later endpoint, has a head below the highest block seen from the first.
- **A well-formed chain refusal (a revert) is final only from the first endpoint the read uses.** A later endpoint's
  revert moves the read on, and its data is kept in the final error. An answer from a later endpoint is a value, never
  a verdict.
- One pass over the list, no retry inside a read. Every endpoint failing is `EndpointAllFailed`, carrying the last
  failure and any later endpoint's revert data.
- An account's own status reads (a transaction's status, the account's nonce or sequence, fee data) use the first
  endpoint only and do not fail over.
- Under `failover` the app caps fee and gas from its **own configuration**, never from the answering endpoint.

### 6.3 Reads, `strict_majority`

Optional, per chain. `n` is the length of the list; allowed at any `n ≥ 2`; a pinned `chain_uid` is required.

1. Every endpoint passes the chain check and names its block for the read: its head minus a depth (default depth 1).
2. The read block is the (⌊n/2⌋ + 1)-th highest named number. It is never below the last block the list agreed on.
3. Each endpoint runs the whole read pinned to its header's **hash** at that block.
4. Answers are compared as whole decoded values, the block hash included; never field by field, never as raw text. A
   revert is a value, compared by its data.
5. The read stands as soon as ⌊n/2⌋ + 1 endpoints hold equal answers at that hash; the others are not waited for.
6. Otherwise one fallback round runs at the next lower named number; then `EndpointNoMajority`.
7. A failing endpoint counts against the majority. Each request has its timeout; the whole read has one deadline.

Tolerance: a read stands while at most ⌈n/2⌉ − 1 endpoints fail or lie. `n = 2` detects one liar and tolerates no
failure; tolerating one needs `n ≥ 3`; an even `n` adds nothing over `n − 1`.

Under this policy a new transaction's nonce is the agreed committed nonce at the read block plus the app's own count of
transactions it has sent since, and fee data is the (⌊n/2⌋ + 1)-th highest of the endpoints' values. Simulations and
gas estimates stay `failover`.

### 6.4 Reads that feed a decryption (`scaas` build)

`ARCH-POS-13`, `CLI-RPC-06`. A read whose bytes enter a decryption is marked so by the caller: PQZ and Zether words, and
**chat ciphertexts read from state**. Under `failover`, `discovered` endpoints are skipped for it; none left is
`NoTrustedEndpoint`. Under `strict_majority`, a list that holds a `discovered` endpoint serves it only when `n ≥ 3`,
else `AgreementNeedsThree`. `named` and `default` endpoints may serve it alone.

Under `strict_majority` the agreeing group also holds at least one `named` or `default` endpoint (SCaaS owner ruling
2026-11-17, the `scaas-rpc` spec's Q6 (b)): a list with none is `NoTrustedEndpoint` before any request; equal answers
from `discovered` endpoints alone decide nothing; a round whose agreeing group has none is `EndpointNoMajority`.

### 6.5 Broadcast and transaction state

- The same signed bytes go to the first endpoint or to all; a transaction is **never signed again** for another
  endpoint. The transaction id is computed locally from the bytes.
- Per endpoint the outcome is accepted (an "already known" answer included), refused (its reason kept) or unreachable.
  The merge is `Sent` when at least one endpoint accepted, else `Rejected`, with every endpoint's outcome.
- **Neither is a verdict.** After `Rejected` the transaction may still land; after `Sent` it may never land. The core
  never re-sends automatically on either.
- A transaction ends only on facts from a decisive read at a final block: a read agreed under `strict_majority`, or
  under `failover` answered whole by the first endpoint when that endpoint is not `discovered`. Until then it is
  pending or included, and the front-end says so; it never shows "failed" while the bytes may still land.

## 7. Error names — SPECIFIED

Stable names with stable numbers; a C ABI returns the number, every binding maps it back to the name. 0 is success.
Numbers are appended, never reused.

| No | Name | When |
|---|---|---|
| 1 | `VaultOpen` | wrong passphrase, or the envelope or its header altered |
| 2 | `VaultParams` | a KDF or AEAD name or parameter outside section 2 |
| 3 | `VaultVersion` | `format` or `v` not this contract's |
| 4 | `VaultFormat` | not this JSON shape: unknown field, bad length, duplicate id or label |
| 5 | `VaultIo` | read or write failed; the old file is intact |
| 6 | `Locked` | `derive` or `sign` while locked |
| 7 | `MnemonicInvalid` | word count, word list or checksum |
| 8 | `ChainUnknown` | a chain id outside section 1 |
| 9 | `EnvUnknown` | not `mainnet` or `testnet` |
| 10 | `IndexUnsupported` | an index the chain's row does not allow |
| 11 | `JunctionInvalid` | a junction on another chain, or a path outside section 3.1's grammar (a password part, an empty junction, a leading `0x` or `+`, a digit-only junction outside `u64` or with a leading zero) |
| 12 | `BackendUnavailable` | the table's backend for this chain cannot run here |
| 13 | `TxField` | a missing, extra or malformed field of an unsigned transaction |
| 14 | `TxTypeRefused` | a transaction type this contract has no shape for |
| 15 | `AddressInvalid` | a destination that is not an address of that chain and environment |
| 16 | `AmountInvalid` | not a positive decimal integer string, or out of range |
| 17 | `EndpointScheme` | a URL that is not `http` or `https` |
| 18 | `EndpointAllFailed` | failover: no endpoint answered the whole read; carries the last failure (its URL redacted) and a later endpoint's revert data |
| 19 | `EndpointNoMajority` | strict majority: no ⌊n/2⌋ + 1 equal whole answers at one block after the fallback round |
| 20 | `BroadcastRejected` | the code of a send whose merged outcome is `Rejected`: no endpoint accepted the bytes. **Not a verdict:** the transaction may still land, and nothing is re-sent automatically (section 6.5) |
| 21 | `AbiMismatch` | a binding and its core disagree on the ABI version |
| 22 | `ScaasKindRefused` | a SCaaS kind reached a native backend |
| 23 | `Internal` | a failure with no better name; carries no secret |
| 24 | `MatrixLogin` | the homeserver refused the login, or discovery failed |
| 25 | `MatrixSession` | no session, or the stored one is no longer valid |
| 26 | `MatrixStore` | the local store cannot be opened, or the user profile holds no store key for it (section 11.4) |
| 27 | `MatrixVerification` | a verification was cancelled, timed out or did not match |
| 28 | `MatrixSend` | an event was not accepted by the homeserver |
| 29 | `EndpointListEmpty` | a list with no endpoint |
| 30 | `NoTrustedEndpoint` | a read that feeds a decryption with no `named` or `default` endpoint to serve it (failover: only `discovered` endpoints; strict majority: none in the list) |
| 31 | `AgreementNeedsThree` | a read that feeds a decryption, strict majority, a `discovered` endpoint in a list of fewer than three |
| 32 | `Argument` | an endpoint list refused when built: a duplicate endpoint, `strict_majority` with one endpoint or without a pinned `chain_uid`, a list-wide credential |

The endpoint names (17 to 20, 29 to 32) are the same names `scaas-rpc` uses; the numbers are this contract's.

A warning is not an error: `short_seed` (section 2.3) comes back beside a success.

## 8. Cross-check gate — SPECIFIED

A CI job, the same idea as an oracle implementation beside a production one. It runs over `app-common/vectors/` for
every pair that covers a chain: two backends in one core, and the two cores.

- **Addresses:** the same mnemonic, BIP-39 passphrase, environment and index give the same public key and address.
  Rows: passphrase empty and non-empty, index 0 and 1, mainnet and testnet.
- **Signed bytes:** the same unsigned transaction gives the same signed bytes, for the deterministic schemes (ECDSA
  under section 5's rule, Ed25519). `gram` compares the representation hash of the signed message's root cell, not the
  bytes of the bag of cells.
- **Randomized schemes** (sr25519 on `polkadot`; BIP-340 with auxiliary randomness on Taproot inputs): each side signs,
  the other verifies; bytes are not compared. `polkadot` therefore compares addresses and cross-verifies signatures.
- **Vault:** a vault written by one core opens in the other with the same passphrase and gives the same addresses;
  every refused file of `vectors/vault/` is refused by both with the same error name.
- **Negative rows:** per chain, one changed field of the unsigned transaction must change the bytes; a signature made
  by another key must be refused.
- The gate must be able to fail: it is run once with a deliberately wrong path in one backend, and that red run is
  recorded.
- A chain covered by a single backend is printed as `single backend, no cross-check`; it is never silently skipped.
  Its rows are compared with values taken from a named outside tool.

## 9. What must equal `ua-rs-native` — SPECIFIED

For `ua-rs` to be backend (c) of a chain, these must be byte-equal between this contract and the SCaaS-side spec:

1. every row of the path table (section 3) for a network `ua-rs` has or adds, including Bitcoin BIP-84 and BIP-86 and
   NEAR;
2. the Polkadot derivation of section 3.1: sr25519, substrate-bip39 mini-secret from the entropy, no junction by
   default, the `substrate` signing context;
3. the address encodings of section 3;
4. the signature rules of section 5 (RFC 6979 without extra entropy, low-S, no low-R grinding; RFC 8032);
5. the preimage each chain hands to `ua-rs`. A 32-byte digest (`sign_digest`): the secp256k1 chains (Bitcoin: the
   BIP-143 or BIP-341 sighash), NEAR (`sha256` of the Borsh transaction), `gram` (the cell hash), Sui (the BLAKE2b-256
   intent hash), Stellar (the SHA-256 of the signature payload). The full message (`sign_message`, at most 128 KiB):
   Solana (the transaction message), Aptos (`sha3_256("APTOS::RawTransaction") ‖ BCS(raw)`), Polkadot (the SCALE
   signing payload, or its BLAKE2b-256 when longer than 256 bytes; the app's encoder applies that rule);
6. the rows of `app-common/vectors/native.json` that the SCaaS repository's `smartcontracts/vectors/native/native.json`
   also carries. That file is written by clientkeys first; its mnemonics (`abandon` ×11 `about`, the same with
   `TREZOR`, the Substrate development phrase, a 24-word phrase, a non-ASCII passphrase in NFC and NFD) are reused
   here, so the same rows run through all three backends;
7. the caller's obligations for a raw digest or message (`ua-rs-native` section 9, `CLI-SGN-54`): the preimage built in
   this process from named fields, the decoded transaction shown first, never with a UA key or a SCaaS kind, one key
   per network and purpose.

### 9.1 Comparison of 2026-11-17

Compared with `ua-rs-native` twice that day: its draft, then its commit `87a9608ea` (the last five rows). It is
SPECIFIED on its side too; it may still move, and then this section is redone.

| Point | This contract before | `ua-rs-native` | Now |
|---|---|---|---|
| Polkadot passphrase in the mini-secret salt | NFKD-normalised | as given, not normalised | aligned: as given (sections 2.3, 3.1) |
| Polkadot junctions | hard only; soft refused | hard and soft; a digit-only junction is a `u64`; bounds 16 junctions, 512 bytes | aligned (section 3.1) |
| Preimage form per Ed25519 chain | NEAR, Sui and Stellar listed as full messages | NEAR and `gram` sign 32-byte hashes; messages for Solana, Aptos, Hedera body bytes, Substrate payloads | aligned (item 5); Sui and Stellar are 32-byte hashes by their own rules, which `ua-rs-native` does not list one by one |
| Bitcoin network names | one chain `bitcoin` with two account types | two networks `bitcoin_p2wpkh`, `bitcoin_p2tr` | kept; mapped at the boundary (section 1) |
| SS58 prefix | 0 on mainnet, 42 on testnet | per chain: Polkadot 0, generic Substrate 42, Paseo 42 (its plan's T0) | aligned (section 3.1 step 7) |
| Bitcoin change chain | receive chain only | receive `…/0/i` and change `…/1/i`, BIP-84 and BIP-86 | aligned (section 3.2, section 5) |
| Digit-only junction with a leading zero | not stated | refused (`//0` accepted) | aligned: `JunctionInvalid` |
| Off-chain messages | not stated | only inside the chain's envelope; the raw path refuses the Solana and Aptos envelope prefixes | aligned (section 5) |
| Regtest addresses | not stated | `bcrt` encoded by the app from `witness_program()` | aligned (section 3.2) |
| Vector file | `app-common/vectors/native.json` | `smartcontracts/vectors/native/native.json`, clientkeys writes first | both exist; shared rows byte-equal (item 6) |

Equal without a change: Bitcoin BIP-84 and BIP-86 receive paths with coin `1'` on testnets and the bech32 / bech32m
addresses; NEAR `m/44'/397'/i'` with the implicit account id; Polkadot sr25519, `substrate-bip39` from the entropy, the
bare account, index 0 only, the `substrate` context; ECDSA by RFC 6979 with no extra data, low-S, no low-R grinding;
Taproot and sr25519 cross-verified, not byte-compared.

Not covered by `ua-rs-native`, so nothing to compare: the vault, the endpoint lists, the error names and the unsigned
transaction shapes. The endpoint lists follow `scaas-rpc` instead (section 6).

## 10. Open points

Not decided by this text; each is settled by the task named, then written back here.

1. **`ua-rs-native` is itself SPECIFIED** and marks its names and its junction grammar as proposals. Section 9.1 is
   redone when it changes or is built.
2. **Bitcoin path changed from the Qt client's code.** The built code derives `m/44'/0'/0'/0/0` and encodes P2WPKH; this
   contract follows the owner's brief (BIP-84, BIP-86 optional). The Qt client's pinned `bc1q…` and `tb1q…` addresses
   change with task B2. Taproot is specified here and built by no backend yet.
3. **Sui and Aptos transfer shape:** which transaction kind encodes a native transfer (Sui: the programmable
   transaction that splits the gas coin; Aptos: which entry function) is fixed by the first vector row both backends
   reproduce (task B5), not here.
4. **`gram` on testnet:** the W5R1 wallet id for testnet is pinned by a vector row (task B5).
5. **Paseo's SS58 prefix:** settled, 42 (section 3.1 step 7).
5a. **Polkadot era:** settled (owner 2026-11-27, D21): the caller fills the `era` field; the front-end default is
   mortal, period 64 blocks (view-model contract section 6).
6. **Account list:** settled (owner 2026-11-27, D22): which accounts exist is not secret and is not in the vault; it is
   the file `accounts.json` of the view-model contract, section 3.
7. **Matrix crate:** settled (owner 2026-11-27, D31): the crate is `clients/scaas-matrix` in the SCaaS repository
   (working name). The pinned `matrix-sdk` version is set by the Matrix task group (M1) and written back to section 11. What a locked app shows of chat is settled (owner 2026-11-27, D23): chat stays available while the seeds
   are locked (section 11.3).
8. **`scaas-rpc` Q6:** settled (b) (section 6.4).
9. **A name for a refused endpoint-list configuration:** settled, `Argument` = 32 (section 7).
10. **Flag names** `SCAAS_BACKEND_TWC`, `SCAAS_BACKEND_TXCODEC_SHIP`, `SCAAS` and the feature `scaas` are settled; the
   pinned Trust Wallet Core version (4.8.4) moves only with a full cross-check run.
11. **`cosmos` and `gram` in the `scaas` build:** the SDK's guarded raw entry refuses a GRAM key (its cell hash has the
   form of its SCaaS payload) and does not list Cosmos, and the core may not open the seed there (section 2.4). Until the
   SCaaS side gives both a signing path (an envelope call in `ua-rs`, as for NEAR, Sui and Stellar), the `scaas` build
   cannot map them; this is a question for the SCaaS owner, not decided here.
12. **The user profile in the default build:** settled (owner 2026-11-27, D32). The user-profile store is its own SCaaS
   crate, `clients/scaas-profile` (working name), which depends on `ua-rs` only and not on the SDK. Every build links it
   with `scaas-matrix`, so the Matrix store key and the profile's settings persist without the SDK; the `scaas` build adds
   the SDK, which uses the same `scaas-profile` (section 12).

## 11. Chat — SPECIFIED

Owner ruling 2026-11-17, location ruled again 2026-11-27 (D31). The app core of sections 1 to 8 does not own chat; a
separate toolkit-free crate does: `scaas-matrix`, at `clients/scaas-matrix` in the SCaaS repository (working name). Both
builds and every front-end use it, the default build included: plain Matrix chat is not SCaaS functionality, so linking
this crate does not bring in `scaas-sdk` or `ua-rs`. The SCaaS terminal UI uses the same crate and chats plain Matrix too.

### 11.1 What each build offers

| Build | Chat |
|---|---|
| default (no SCaaS) | ordinary Matrix chat, end-to-end encrypted by Matrix itself (Olm / Megolm) |
| `scaas` | the same, **plus** PqChat sessions through `pqchat-core` |

- Matrix's encryption is classical, not post-quantum. The front-end says so where it describes a conversation's
  protection; it never presents a Matrix conversation as post-quantum.
- The two kinds of conversation are never mixed. A PqChat session is not a Matrix room to the user, even when a Matrix
  room carries its envelopes; a Matrix room is never upgraded into a PqChat session in place.
- Olm and Megolm keys belong to `matrix-sdk`. They are not SCaaS kinds, are not derived from a seed, and are not in the
  vault. `CLI-UAL-01` does not concern them; every PqChat signature and key still comes from `ua-rs`.
- No other transport and no home-made envelope: no Waku, no app-defined encryption layer.

### 11.2 One stack, one client and one login per open profile

- One Matrix stack for every front-end: `matrix-rust-sdk` (`matrix-sdk` with the feature `e2e-encryption`), pinned to
  one exact stable version. No libQuotient.
- **One `scaas-matrix` client per open user profile** (owner 2026-11-27, D33; was "one client and one login per app").
  Each profile has its own Matrix login, session, store, keys and device id; nothing is shared between profiles.
  Switching profiles closes the current client (its sync loop stopped, its store closed) before the next profile's
  client opens. The crate owns the session; `app-core-qt` reaches it through its C ABI, `app-core-rust`, the Dioxus and
  Tauri front-ends as a crate, Flutter through the bridge.
- In the `scaas` build `pqchat-core` uses **that same client** as its Matrix store: it hands over an already
  PQ-encrypted, signed envelope, which is sent as a `net.scaas.pqchat.v1` event, and every such event received goes
  back to `pqchat-core`. Within a profile there is no second login and no second sync loop. So the Matrix crate, `pqchat-core`,
  `scaas-sdk` and `ua-rs` are linked into one Rust library in that build (`app-core-rust`, section 12).
- In the default build a `net.scaas.pqchat.v1` event is shown as "needs the SCaaS build", never as a message.
- The crate implements `pqchat-core`'s transport trait: that trait is how `pqchat-core` sends and receives its
  envelopes over the one client (owner 2026-11-27, D31). It lives in the SCaaS repository, so SCaaS depends on nothing in
  `scaas-app`; `app-core-rust` takes it as a dependency pinned to a SCaaS commit. D27 (an `app-matrix` crate here and a
  separate SCaaS transport) is superseded.

### 11.3 Login and session

- Homeserver: an `https` URL (`EndpointScheme` otherwise), with `.well-known` discovery. A homeserver is not a chain
  RPC: `ARCH-POS-15`'s endpoint lists do not apply, an account has one homeserver.
- Login by password or by single sign-on in the system browser. The Matrix password is never stored.
- The session (user id, device id, access and refresh tokens) belongs to the user profile (D33) and is kept by the
  crate in that profile's store, so the app restores it when the profile opens without asking again. Logging out invalidates the token on the server and deletes the local store.
- Locking the vault does not log out of Matrix: the Matrix account is not tied to a seed. While the seeds are locked,
  chat stays available (owner 2026-11-27, D23; view-model contract section 11.1). Locking the **user profile** closes the
  Matrix client (section 11.4).
- No token, key or message text appears in an error or a log line.

### 11.4 Store

- The SDK's state and crypto stores are on disk in the app's private data directory, encrypted under a random 32-byte
  store key made at first login.
- The store key is a **sealed item of the user profile** (owner 2026-11-27, D26; the SCaaS user-profiles spec,
  `docs/superpowers/specs/2026-11-27-user-profiles.md` §7.2). It is the one key that leaves the profile's sealed store:
  the Matrix client holds its bytes until the profile locks, and locking the profile closes the client. It is not in
  `vault.json`, whose format holds seeds only (section 2), and it is not derived from a seed or a vault passphrase.
- A profile that holds no store key for the session, or cannot be opened, makes the crate refuse to persist the session
  (`MatrixStore`) rather than write the key beside the store; the user logs in again at each start. The profile comes
  from `scaas-profile` in every build, the default build included (D32).

### 11.5 Encryption and device verification

- A direct conversation the app creates is encrypted from its first event. The app never turns encryption off in a
  room. A room that is not encrypted carries a flag, and the front-end labels it.
- Cross-signing is set up at first login on a new account, or the device is verified against an existing one.
- Verifying a device: by comparing emoji (SAS) or by QR code, with the other device or the other user. The outcome is
  one of verified, unverified, or changed-since-verified; the last is shown as a warning, never silently accepted.
- A message from an unverified device is shown with that state. A message that cannot be decrypted is shown as
  undecryptable, never as empty and never dropped.
- Key backup: a recovery key is shown once at setup; server-side key backup is optional and off until the user turns
  it on. Losing every device and the recovery key loses the history; the app says so at setup.

### 11.6 What the front-end gets

Models and events, in the view-model contract's terms: the room list (id, name, last event, unread, encrypted,
verification state), a paged timeline per room, incoming events, send results, the login state, the verification
flow's steps. Actions: log in, log out, create a direct conversation, send text, start and answer a verification, set
up and use the recovery key. Attachments and calls are not in this version.

## 12. One Rust library per app, the app cores above `scaas-sdk` — SPECIFIED

SCaaS owner rulings 2026-11-17: `scaas-sdk` is the generic platform; app cores (`pqchat-core`, `pqvault-core`, a third
party's) depend on it and the SDK has no module for any of them ("Đồng ý đảo chiều", "pqchat-core cũng đảo chiều luôn").
This contract places them in the app ("Ok, theo đề xuất, ghi vào contract scaas-app"; "Ok, theo đề xuất (2), bỏ
app-lib": no separate aggregating crate; "Ok, theo đề xuất, sửa mục 12 và README": Qt on either core).

- **`app-core-rust` is the only Rust library an app binary links.** Its features:
  - `native-core` (on by default): the app core of sections 1 to 8 (vault, native derivation and signing, backends);
  - always: `scaas-profile` (the user-profile store, SCaaS repository `clients/scaas-profile`, working name; it depends on
    `ua-rs` only, D32), `scaas-matrix` (section 11) and the one tokio runtime of the app;
  - `scaas`: `scaas-sdk`, and through it `ua-rs` and `scaas-rpc`; the SDK uses the same `scaas-profile` and adopts the
    library's runtime;
  - `pqchat` (implies `scaas`): `pqchat-core`, which takes `scaas-matrix`'s live client as its Matrix store;
  - `pqvault` (implies `scaas`): `pqvault-core`;
  - a later app core, SCaaS's or a third party's, is one more feature of the same form: it depends on `scaas-sdk`, never
    the reverse.
- **Rust and Flutter front-ends** link `app-core-rust` with `native-core` on.
- **Qt front-end: two paths, one app core per binary**, chosen by the CMake option `SCAAS_QT_CORE` (name proposed):
  - `cpp` (default): the app core of sections 1 to 8 is `app-core-qt` (C++); the binary links `app-core-rust` as one
    static library built **without** `native-core` (`--no-default-features` plus the features the build needs), for
    Matrix, the SDK and the app cores only. A build check refuses this link if the Rust library exports a
    `native-core` symbol.
  - `rust`: the app core is `app-core-rust` with `native-core`, reached through its C ABI; `app-core-qt`'s core is not
    compiled into the binary.
  - The Qt UI calls the core through one thin adapter with the contract's interface (`derive`, `sign`, the endpoint
    lists, the error names of section 7), so both paths serve the same UI. CI runs the Qt UI's tests on both paths; this
    adds to the cross-check of section 8, it does not replace it.
  - How C++ reaches the SDK and the app cores is fixed by the SDK's binding spike (its task T3, question Q-B1): (a)
    UniFFI with `uniffi-bindgen-cpp`, or the fallback (b), `app-core-rust`'s own C surface, the one `scaas-matrix` already
    uses. The SDK and the app cores are not rewritten in C++.
- **One runtime and one SDK instance per process**, shared by every app core; **one Matrix client and one login per
  open user profile** (D33), closed before another profile opens.
- **Secrets** (SCaaS conditions, written in the SDK spec): an app core gets key handles from the SDK, never key bytes;
  the only bytes that leave are plaintexts decrypted for the user (a revealed password, a chat message). An app core's
  signing call is refused for every SCaaS purpose and for any typed digest whose domain is a SCaaS contract or the
  registry. If the SDK cannot meet both, the app core stays inside the SDK.
- **The default build** links no SCaaS functionality: no `scaas-sdk`, no `scaas-rpc`, no app core (`pqchat-core`,
  `pqvault-core`). It links `scaas-profile` and `scaas-matrix` (D32). **It links no SDK and no SCaaS signing code;
  `ua-rs` is present only with its profile-crypto features** (owner 2026-11-27, D34): `scaas-profile` depends on it with
  `default-features = false, features = ["user-profile"]`, the `key-handles` layer (arena, handles, AEAD, HKDF,
  Argon2id); no `wallet`, `pq`, `signers`, kind or native backend is compiled in, and `ua-rs` is not a native backend
  there (section 4: backend (c) exists only in the `scaas` build). `cargo tree -e features` of the default build shows
  no `wallet` feature.
