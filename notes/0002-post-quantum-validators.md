# 0002 · Post-quantum signatures for validators and the P2P handshake

| | |
|---|---|
| Status | **Plan.** Nothing is built and nothing is scheduled |
| Version | 0.1, 25 December 2026 |
| Proposed | The same hybrid as for accounts; block signatures stored apart from the block and pruned behind pinned epoch hashes |
| Open | The order against the accounts work; how many epochs of signatures to keep; the measurement on small boards (§7) |
| Companion | [0001 · User accounts](0001-post-quantum-accounts.md) |

This is a design note, not a paper: it was not peer reviewed, and it was written with AI assistance and checked by the
project. The sizes in it are arithmetic from the standard, not measurements. We do not claim the network is safe
against quantum computers, and we give no date for such machines or for this work. If you see a mistake, tell us before
we write the code: open a discussion in this repository.

## 1. What validators sign today

Checked in the node's source on 2026-12-25 (the node is closed source, so this table describes it in words).

| Signed thing | Key | Where it lives | Size today |
|---|---|---|---|
| A main block | the producer's node key (secp256k1) | in the block's database row, key as hex and signature as Base64, for ever | about 0.17 KB as text |
| A PREPARE or COMMIT vote, digest `sha256(stageId ‖ hash ‖ publicKey ‖ slot)` | node key | the wire only | about 0.2 KB |
| A quorum certificate (the list of public key + signature of at least 2f+1 distinct active producers) | node keys | the wire; on disk only two records (the vote lock and the tip) | about 0.17 KB per vote |
| The handshake challenge | node key | the wire, once per connection | one signature |
| A slashing proof (two conflicting signed votes inside a slashing transaction) | the offender's node key | in a block, for ever; at most 8 per block, rare | two signatures |
| The epoch genesis block | nobody (unsigned, minted by every node from chain data) | lists the active producers' public keys, which enter its hash | 33 B per producer |

Two facts carry the design:

- **A block's hash covers the producer's public key but not the signature**: the signature can be
  stored apart from the block, or dropped later, without changing any hash.
- **Certificates are not stored per block.** A syncing node accepts old blocks by the producer's signature, the hash
  chain and re-execution, not by votes.

## 2. The risk, and how it differs from accounts

A node key is long-lived and public (every block shows it). Someone with a quantum computer derives the private key
once and from then on signs as that validator.

- **With one stolen key:** forged blocks in that validator's slots and double votes in its name (it gets slashed).
- **With 2f+1 stolen keys:** a conflicting block can be finalized. This is the end of safety, and it is immediate.
- **With the keys of an OLD producer set:** an alternative history from that epoch on, shown to a node that syncs from
  scratch (long-range attack).

Different from accounts in two ways. There is nothing to "harvest now": a forged vote is only useful live, so the
migration can wait until shortly before the risk is real. And validators are few (cap 21, 10 today), known and
reachable, so the whole set can change in one epoch. User accounts have neither property, which is why they come first
in the design. But the consequence of being late is worse here: every account is at risk at once.

## 3. Design

**Scheme: the same hybrid as for accounts** (note 0001 §3a): secp256k1 AND ML-DSA-65, both required. One verifier
in the node serves accounts and validators.

1. **A validator gets a second key.** The validator's record gains the ML-DSA public key (1,952 B, stored once, binary) and its 32-byte
   SHA-256 hash, the **key id**. It is bound with a new "bind node key" transaction, signed by the validator's wallet key and by BOTH
   node keys (proof that the operator holds the new one). The node derives the ML-DSA key from the node secret already in
   `config.json`, with the same HMAC construction as the wallets use (label `…/pq/node/ml-dsa-65`): **no new secret to
   back up**, and the operator's work is one transaction.
2. **The epoch genesis pins the key ids.** Next to each active producer's public key it lists the 32-byte key id (not the
   1,952-byte key). 21 producers cost 672 B per epoch. A validator without a bound key at the activation epoch is not in
   the set.
3. **Blocks.** The block keeps its secp256k1 signature where it is. The ML-DSA signature goes into a new table
   of its own, keyed by the block hash: binary, 3,309 B. It is checked wherever the block signature is
   checked today (the commit path stays the authority).
4. **Votes and certificates.** A vote carries both signatures. A certificate stays what it is, a list of votes, and
   names each signer by its **index in the epoch's pinned set** (one byte) instead of repeating the key. Anthropic's
   note 000001 reaches the same shape for lattice signatures: vote lists, no shared or threshold key.
5. **Handshake.** The proof carries both signatures over the challenge. One more signature per connection.
6. **Slashing proofs** carry both signatures of each of the two votes. An offence is proven by the pair; the size
   (about 14 KB per report) is acceptable for something this rare, with the cap of 8 per block kept.
7. **Activation at an epoch boundary**, by a height in the chain spec, like the vote lock of node 0.1.15. A protocol-version
   bump; old nodes are refused at the handshake.

## 4. What it costs

Sizes are arithmetic from FIPS 204 (signature 3,309 B, public key 1,952 B), not measurements.

| Item | Today | After, as designed |
|---|---|---|
| Ledger growth from block signatures | about 1 MB a day | +19 MB a day if every signature is kept: **about 7 GB a year** |
| The same, if stored as text with the key in every block (not this design) | | 48 MB a day, about 17 GB a year |
| A certificate at 21 producers (quorum 15) | about 2.6 KB | about 51 KB |
| A certificate at today's 10 validators (quorum 7) | about 1.2 KB | about 24 KB |
| Votes received per slot at 21 producers, both stages, before certificates cut the flood | about 8 KB | about 142 KB, under 10 KB a second |
| The two stored certificates (vote lock and tip) | a few KB | about 70 KB each as Base64 |

Bandwidth is not the problem, even on a board with Wi-Fi. **Disk is:** the whole ledger was 430 MB on the boards after
three months (2026-12-24), and 7 GB a year of signatures would bury it. Hence:

**Old block signatures are pruned behind checkpoints.** The chain spec already pins the first genesis hash; the design
adds pinned epoch hashes (a list shipped with each release, and the epoch genesis chain itself). A block older than the
last K epochs is authenticated by the hash chain down from a pinned epoch hash, so its ML-DSA signature can be deleted.
With K = 2 (about six days) a node keeps at most 34,000 signatures, about **112 MB, constant**. This is also the answer
to the long-range attack: a node never accepts a history that contradicts a pinned epoch hash, whatever signatures it
carries. The secp256k1 signature of every block stays for ever, as today.

**Processor time is the open number.** The verified implementation in Anthropic's note 000007 verifies in 0.14 ms on a
server processor. Our node runs BouncyCastle (pure Java, a rule of the project) inside a native image on a Raspberry Pi 3. At 21
producers a node verifies up to 42 votes and one block signature per 15-second slot, and signs two votes. Nobody has
measured that on the Pi. **It is the first thing to measure, before any design is fixed** (§6 step 1).

## 5. What is deliberately not done

- **No threshold or aggregate key.** Note 000001 puts one shared ML-DSA key at megabytes or minutes per signature for
  honest-majority settings; vote lists need no new assumption.
- **No hash-based signatures for blocks** (SLH-DSA 7.9 KB and slow, one-time schemes need state that a crashed validator
  can lose).
- **No ML-DSA-44 for votes to save bytes.** Its margin is the thin one (note 0001 §8 #1), and two parameter sets
  mean two code paths.
- **No transport encryption** (ML-KEM): the wire carries public data.

## 6. Order of work, when it is taken up

1. **Measure first (no protocol change, a day of work):** BouncyCastle 1.79+ ML-DSA-65 sign and verify, in the native
   image, on the Pi 3 and the A133 board: time per signature and per verification, memory. If 43 verifications do not
   fit comfortably in a slot on the Pi 3, the design changes (verify the certificate only, or raise the hardware floor)
   before anything else is written.
2. **Checkpoints:** pinned epoch hashes in the release and the rule "never accept a history that contradicts one".
   Useful on its own today, quantum or not.
3. **Node:** the key record, the bind transaction, the signature table and its pruning, votes, certificates, handshake,
   slashing proofs, activation height. An external review before activation.
4. **Operators:** one release, one transaction each. With ten validators this is a week, not a campaign.

**Before or after accounts?** The accounts work touches the node, five SDKs, three wallets and jz; this one touches
only the node and about ten operators. Two orders are reasonable:

- **Accounts first** (the order of note 0001): the exposed users are protected first.
- **Validators first:** the smaller change proves ML-DSA in the node (the BouncyCastle upgrade, the native image, the
  hybrid verifier) with no user and no SDK involved, and accounts then build on a verifier that already runs on mainnet.

Steps 1 and 2 are useful on their own and can be done at any time; the order of the two large steps is decision #2 below.

## 7. Decisions

| # | Question | State |
|---|---|---|
| 1 | Hybrid for validators as for accounts | Proposed here (follows decision #5 of note 0001, 2026-12-25) |
| 2 | Validators before accounts, or after | Open |
| 3 | K, the number of epochs whose block signatures are kept | Proposed 2; open |
| 4 | Whether a Raspberry Pi 3 stays a supported validator if the measurement of §6 step 1 is bad | Open, after the measurement |

## 8. Sources

- The node's source (closed): the vote, certificate, block and epoch-genesis classes and the database schema.
- NIST FIPS 204 (sizes).
- XRP Ledger draft "Post-Quantum Signatures", XLS discussion #295 (read 2026-12-25, partly as a summary): one amendment
  for accounts, validators, manifests, proposals, validations and the peer handshake; ML-DSA-44; no hybrid.
  https://github.com/XRPLF/XRPL-Standards/discussions/295
- Anthropic `crypto-notes` 000001 and 000007: unreviewed working notes, read for direction, not cited here as results.
  https://github.com/anthropics/crypto-notes

## Change log

- **0.1, 2026-12-25.** First version.
