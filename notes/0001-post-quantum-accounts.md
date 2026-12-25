# 0001 · Post-quantum signatures for user accounts

| | |
|---|---|
| Status | **Plan.** Nothing is built and nothing is scheduled |
| Version | 0.2, 25 December 2026 (0.1: 4 December 2026) |
| Decided so far | ML-DSA-65; hybrid with the existing curve signature; 32-byte addresses for new protected accounts (§8) |
| Open | When the format is reserved; what happens to accounts that never migrate |
| Companion | [0002 · Validators and the P2P handshake](0002-post-quantum-validators.md) |

This is a design note, not a paper: it was not peer reviewed, and it was written with AI assistance and checked by the
project. It describes a design we intend to build one day. We do not claim the network is safe against quantum
computers, and we give no date for such machines or for this work. If you see a mistake, tell us before we write the
code: open a discussion in this repository.

## 1. What is at risk and what is not

| Part | Today | Quantum risk |
|---|---|---|
| Hashes (double-SHA256 tx/block/state hashes, Keccak-256 addresses, merkle roots) | 256-bit | None that matters: a quantum search halves the strength, 128 bits remain |
| Wallet seed (PBKDF2-HMAC-SHA512, HMAC-SHA512 derivation) | symmetric | None that matters |
| Wallet file (PBKDF2-SHA256 + AES-256-GCM) | symmetric | None that matters |
| **Transaction signatures (ECDSA secp256k1)** | 33-byte key, ~71-byte signature | **Broken by a large quantum computer: the private key follows from the public key** |
| Validator block and vote signatures, P2P handshake (same ECDSA) | same | Same break. Out of scope here, see §7 |
| Treasury `0x000…0` | has no key | Cannot be stolen this way |

Which accounts are exposed:

- An address is `keccak256(compressedPubKey)[0:20]`, so the public key of an account that has **never sent** a
  transaction is not on the chain. Such an account is protected by the hash.
- The first transaction publishes the key (`Transaction.publicKey` is stored with every transaction). Janzeer accounts
  are reused (account model with a nonce), so **every account that has ever sent anything is exposed for good**.
- A validator's key is public from registration on, and so is the key of the wallet that registered it.

There is no "record now, break later" problem for signatures: an attacker gains nothing from old signatures until the
day the key can be computed, and then only for accounts that still rely on that key. This is what makes a migration
possible: an account that moved to a new key in time is safe.

Timing: unknown. The planning horizon used here is NIST's (elliptic-curve signatures deprecated after 2030, disallowed
after 2035). The migration below must be finished by the users BEFORE such a machine exists, so the mechanism has to be
live years earlier than it is needed.

## 2. The replacement signature

**ML-DSA-65** (NIST FIPS 204, final August 2024; formerly Dilithium3), in its deterministic variant. Decided 2026-12-06 (§8 #1); ML-DSA-44 stays in the table for comparison.

| | ECDSA secp256k1 | ML-DSA-44 | ML-DSA-65 |
|---|---|---|---|
| Public key | 33 B | 1,312 B | 1,952 B |
| Signature | ~71 B | 2,420 B | 3,309 B |
| Security level | ~128-bit classical, 0 quantum | NIST level 2 | NIST level 3 |

Why this one:

- It is the NIST primary standard and the one every library implements first.
- Keys are generated from a **32-byte seed**, so the key can be derived from the wallet's existing words (§4).
- A deterministic variant exists, which the parity vectors need (same input, same signature, in every SDK), exactly
  as RFC-6979 gives today.
- Rejected: SLH-DSA (hash-based, 7.9 KB signatures at the small parameter set, slow signing on a phone); Falcon /
  FN-DSA (small signatures, but its standard was not final when this note was written and signing needs floating-point
  arithmetic that is hard to get right in five languages).

65 is decided (§8 #1); every byte is stored by every node, which is why the sizes are spelled out below.

Libraries (checked 2026-12-04; a version check is due before any work starts):

| Where | Library | State |
|---|---|---|
| Node, Kotlin SDK, the `jz` command-line client | BouncyCastle `bcprov-jdk18on` | Pure Java (a rule of the project for the node). The node is on 1.78.1, which has only the pre-standard Dilithium; the final ML-DSA arrived in 1.79 → an upgrade, then a native-image check (`NativeRuntimeHints`) |
| TypeScript SDK, web wallet, jPong wallet | `@noble/post-quantum` | Same author as the `@noble` libraries already used |
| Go SDK | standard library `crypto/mldsa` | In Go 1.26+, which the SDK already requires; some functions (deterministic signing among them) are tagged 1.27 in the docs — to verify |
| Python SDK | `cryptography` (pyca) | ML-DSA through its Rust bindings in recent versions; the exact first version is to verify. `dilithium-py` is pure Python and says itself that it is not for production |
| Dart SDK, Flutter wallet | `pqcrypto` (pub.dev) | Pure Dart, claims byte-exact FIPS 204 test vectors. Young and unaudited: **the weakest link of the five**; the alternative is a native binding (`mldsa_native`), which does not run on the web. **2026-12-25:** `cipherlib` 0.11, a dependency of janzeer_sdk since 0.1.18 (pointycastle dropped), also ships ML-DSA-65 in pure Dart: a second candidate, equally unaudited, to be judged by the NIST ACVP and Wycheproof vectors byte for byte |

## 3. Design for accounts

Principle: **the address stays, the key behind it changes.** Balances, tokens, history, QR codes and exchange
records all hang on the address; none of them move.

1. **Scheme byte.** A transaction gains one field, `scheme`: `0` = ECDSA secp256k1 (today), `1` = **hybrid: ECDSA
   secp256k1 AND ML-DSA-65, both required** (§3a; decided 2026-12-25, §8 #5). It is part of the signed preimage.
   `publicKey` and `signature` become scheme-dependent in length; under scheme `1` the transaction carries two
   signatures over the same preimage.
2. **Account key record.** `AccountState` gains an optional bound key: `scheme` + the hash of the new public key
   (32 bytes, SHA-256). Empty for every account today. It enters the account's state hash only when set, so no existing
   state hash changes.
3. **Key-bind transaction** (new type `KeyBindTx`): "from now on this account is controlled by this ML-DSA key".
   Signed with the account's CURRENT key and carrying a signature of the NEW key over the same preimage (proof that the
   owner really holds it — a typo would otherwise lock the account for ever).
4. **After the bind**, the account accepts only scheme `1`: the ECDSA signature of the account's existing key AND an
   ML-DSA signature whose public key hashes to the bound value. Either one missing or wrong → rejected. The ECDSA key
   alone is worth nothing from then on, and so is the ML-DSA key alone.
5. **New accounts** can be created post-quantum from the first day: a second address type derived from both keys
   (`hash(scheme ‖ ecdsaPubKey ‖ mldsaPubKey)`, 32 bytes instead of 20, see §8). Both keys come from the same words (§4).

### 3a. Why hybrid, and what it costs

The Cryptography Incident Review Group, assessing Anthropic's lattice papers of 30 November 2026 (a quantum algorithm
against some Ring-LWE / Module-LWE versions; not practical at the standards' sizes), recommended: keep migrating, take
the highest level affordable, **prefer hybrids built on different mathematics**, and design for fast replacement (§9).
v0.1 of this note bound a migrated account to ML-DSA alone; a classical break of ML-DSA would then open every migrated
account, the careful users first.

- **Rule:** scheme `1` is valid only if BOTH signatures verify. The node checks the ECDSA one first (cheap), then ML-DSA.
- **What it buys:** an attacker must break secp256k1 AND ML-DSA-65. Before a quantum computer exists the account is at
  least as safe as today, whatever happens to lattices; after one exists it is as safe as ML-DSA-65.
- **What it does not buy:** if a quantum computer exists and ML-DSA is broken too, nothing holds. No signature design
  avoids that; the answer then is the replacement path below.
- **Cost:** one ECDSA signature more, about 71 B (96 characters as Base64) next to 3,309 B. The wallet holds both keys
  already; signing time is unchanged in practice.
- **No removal step is ever needed:** a broken ECDSA makes the hybrid equal to ML-DSA alone, not weaker. (Bitcoin's
  proposal reviewed in Anthropic's note 000011 keeps a curve path that a later fork switches off; the lesson taken from
  it is the other half: the post-quantum path must be able to spend from the first day, which it does here.)
- **Replacement path (agility):** `KeyBindTx` is signed with the account's CURRENT scheme, so the same transaction type
  moves an account from scheme `1` to a later scheme `2` (another signature family) without a new mechanism. Each new
  scheme is one more value of the scheme byte and one verifier.

What a transfer costs after migration: public key 1,952 B + signature 3,309 B (+ the ECDSA key and signature as today),
stored as text today (hex key, Base64 signature) → about 8.3 KB per transaction instead of about 0.2 KB. Two measures keep this small:

- Store the bound public key ONCE per account and let later transactions reference it (the node already knows it), so
  a transaction carries only the signature: about 4.4 KB as Base64, 3.3 KB if stored binary.
- The fee model stays as it is unless the storage growth is abused; a per-byte fee component is the lever if it is.

At today's volume (well under one user transaction a minute) the size is irrelevant. It is recorded here because it is
the number that matters if volume grows.

## 4. Wallets: no new words

Nobody should be asked to write down a second recovery phrase. ML-DSA key generation takes a 32-byte seed, so:

`pqSeed = HMAC-SHA512(key = "@_Janzeer_Blockchain_@/pq/ml-dsa-65", msg = walletSeed)[0:32]`

where `walletSeed` is the 64-byte PBKDF2 output the wallet already computes from the words. One phrase restores both
keys; the derivation is added to the conformance vectors like every other one. (Lattice keys have no public
derivation: a watch-only service cannot derive fresh receiving addresses from an extended public key, as it can with
elliptic curves. Anything built on that idea needs a list of addresses prepared by the wallet instead.)

In the wallets the migration is one screen: "Protect this account" → shows the fee → sends the `KeyBindTx` → done.
Nothing else changes for the user.

## 5. Order of work, when it is taken up

1. **Reserve the room (small, rides on the next protocol bump that is needed anyway).** The `scheme` field in the
   transaction format with only the value `0` accepted. From this step on, adding a scheme is no format break.
2. **Vectors first.** Deterministic ML-DSA-65 key derivation and signing vectors, and hybrid (scheme `1`) transaction
   vectors, in `sdk_conformance`, together with the official NIST ACVP and Wycheproof ML-DSA vectors, proven in the
   five languages BEFORE any node work. If the Dart library cannot match the vectors, the plan stops here until one can.
3. **Node:** scheme `1` verification, `KeyBindTx`, the account key record, a Flyway migration, mempool and block
   limits reviewed for the larger transactions. Activation at a block height, like the vote lock of node 0.1.15.
4. **SDKs, jz, the three wallets:** signing with scheme `1`, the "Protect this account" action, new-account creation.
5. **Announcement and a long migration window.** Users migrate at their own pace; nothing is forced while ECDSA is
   still considered safe.

Steps 2–4 are the largest change across repositories since the launch: node, five SDKs, three wallets, `jz`, the
vectors and the bilingual documentation, with an external review of the node part before activation.

## 6. Accounts that never migrate

The hard question, and not a technical one. When ECDSA is judged unsafe there will be accounts still on it. Options:

- **A. Do nothing.** Unmigrated accounts with a published key can be emptied by whoever has the machine.
- **B. Freeze at a height announced long before** (years): after it, an unmigrated account can no longer send with
  ECDSA. Coins are safe from theft but locked.
- **C. Freeze plus a recovery path** for owners who still have their words: a proof of knowledge of the wallet seed
  (which a quantum attacker does not get from the public key, because the key derivation goes through hashes). Possible
  in principle with a hash-based proof; complex, and to be designed only if B is chosen.

No decision is taken here. The note records that B needs a very long notice and that C exists.

## 7. Out of scope of this note

- **Validator signatures (blocks, PREPARE/COMMIT votes, quorum certificates) and the P2P handshake:** note
  [0002](0002-post-quantum-validators.md). The same break applies there and the consequence is worse (forged votes),
  but validators are few, known and reachable, so they can be migrated late and fast; user accounts cannot.
- **Transport encryption** (ML-KEM): the P2P wire carries public data.
- **A long-range rewrite of old history with forged validator keys:** answered by checkpoints (the pinned genesis hash
  already in the chain-spec digest, and later pinned epoch hashes), also for the validator note.

## 8. Decisions

| # | Question | State |
|---|---|---|
| 1 | ML-DSA-44 or ML-DSA-65 | **DECIDED: ML-DSA-65** (2026-12-06). Reason: a key bound to an account has to hold for decades and changing it again means a second migration by every user; lattice cryptanalysis is young, and European agencies (BSI, ANSSI) ask for level 3 or higher. Cost against 44 with the key stored once per account: +889 B per signature (3,309 instead of 2,420), +640 B once per account. The scheme byte keeps 44 or 87 possible later |
| 2 | Address length of accounts created post-quantum | **32 bytes** (decided 2026-12-04). Two address lengths in every wallet, explorer and SDK |
| 3 | Reserve the `scheme` field at the next protocol bump | **Delayed** (2026-12-05): no protocol bump is made for this alone. When another change forces a bump, the question is raised again and decided then |
| 4 | Policy for accounts that never migrate (§6) | Open; not before the mechanism exists |
| 5 | ML-DSA alone or hybrid after migration | **DECIDED: hybrid, ECDSA secp256k1 AND ML-DSA-65, both required** (2026-12-25; §3a). Reason: the reviewers of the November 2026 lattice papers recommend hybrids on different mathematics; the cost is about 71 B per transaction. Changes v0.1, where the ECDSA key was dead after the bind |

## 9. Sources

- NIST FIPS 204 (ML-DSA), final 2024-08; NIST IR 8547 (transition timeline).
- Janzeer Developer Guide (current key derivation, address, signature and transaction preimage):
  https://github.com/janzeerOrg/janzeer-docs
- Library pages checked 2026-12-04: pub.dev `pqcrypto`, `mldsa_native`; pkg.go.dev `crypto/mldsa`; PyPI
  `dilithium-py`; Trail of Bits, "Shipping post-quantum cryptography to Python" (2026-06-30).
- Cryptography Incident Review Group, initial assessment of Anthropic's lattice papers: https://cirg.org/statements/1/
  (read 2026-12-23). The papers: https://github.com/anthropics/formal-math/tree/main/lattices (not read in full).
- Anthropic `crypto-notes` (unreviewed working notes "By Claude", published 2026-12-22; read for direction, not cited here as results):
  000001 threshold ML-DSA (for consensus it ends at lists of votes, which our certificates already are), 000007 verified ML-DSA (the
  security margin nearly vanishes at ML-DSA-44, holds at -65; verify about 0.14 ms), 000011 Bitcoin upgrade review.
  https://github.com/anthropics/crypto-notes

## Change log

- **0.2, 2026-12-25.** After migration an account needs BOTH signatures (hybrid). Version 0.1 switched the curve key off
  after the bind. Reason: §3a. The remaining ML-DSA-44 numbers were brought to ML-DSA-65. Validators moved to note 0002.
- **0.1, 2026-12-04.** First version; ML-DSA-65 decided on 2026-12-06.
