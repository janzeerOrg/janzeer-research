# 0003 · Absent validators: suspension after repeated downtime

| | |
|---|---|
| Status | **Decided.** Not built, and no date is set |
| Version | 0.1, 26 December 2026 |
| Decided | A validator that is silent in two seated epochs in a row is suspended until its operator sends a rejoin transaction. The first return costs the fee; later ones need a new deposit |
| Open | How a node in light sync mode derives the counters (§5); the three days before the rule acts (§7) |
| Affects | Validator operators. Wallet users and applications are not affected |

This is a design note, not a paper: it was not peer reviewed, and it was written with AI assistance and checked by the
project. The comparison with other chains in §6 comes from one reading of their documentation and was not
double-checked. If you run a validator, this note changes your rules: tell us what you think before we write the code,
by opening a discussion in this repository.

## 1. What the node does today

Checked in the node's source on 2026-12-26 (the node is closed source, so this section describes it in words).

- At each epoch boundary every node computes, from chain data, the validators that were **seated** in the epoch just
  finished, were due at least one slot, and produced **no block at all**. They are left out of the next epoch.
- Nothing is remembered. One epoch later the validator is eligible again and is seated by registration order, whether
  its node is running or not.
- The only permanent exits are a ban (for repeated double votes) and the operator's own exit transaction.
- The operator guide says that a silent validator "is ejected from the active set at the next epoch boundary". That is
  true, but it does not say that the seat comes back by itself.

For a node that was abandoned the result is: out, in, out, in, about three days each, for ever. One validator on
mainnet has been in this state since the middle of December 2026.

## 2. What a silent seat costs

With ten working validators and one silent one:

| | Silent validator seated | Silent validator out |
|---|---|---|
| Set size | 11 | 10 |
| Quorum (2f+1) | 8 | 7 |
| Further nodes that may fail before finality stops | 2 | 3 |
| Empty slots | 1 of 11: a 15-second gap every round, about 1,545 missing blocks per epoch | none |

A silent validator counts towards the size of the quorum without ever voting. It makes the network slower and leaves
less room for an ordinary failure somewhere else. The four-hour stall of 24 October 2026 happened this way: one
validator offline and one more not voting.

## 3. The rule

"Silent epoch" keeps today's meaning: seated, due at least one slot, zero blocks produced.

1. **First silent epoch:** as today. The validator sits out the next epoch and returns by itself. This covers a power
   cut, a dead SD card, a move.
2. **Second silent epoch in a row**, counted over the epochs in which it was seated (it came back and was silent
   again): the validator is **suspended**. It gets no seat until its operator sends a rejoin transaction.
3. **Rejoin transaction:** signed by the wallet that registered the validator. The fee is **3 JNZ**, the same as the
   registration fee. The registration date is kept, and with it the validator's place in the election order. The
   validator is eligible again from the next epoch boundary. A banned or exited validator cannot rejoin.
   - **First suspension:** the fee only.
   - **Second and every later suspension:** the fee plus a **new deposit of 2,000 JNZ**, paid to the treasury and
     non-refundable, like the registration deposit.
   - **Clean record:** after **20 epochs in a row** (about two months) in which the validator was seated and produced,
     its suspension count returns to zero, and the next suspension is a "first" again. Epochs on the bench neither
     count nor break the run; a silent epoch breaks it.
4. **After a rejoin the count starts at one.** A validator that rejoins and is silent in its first seated epoch is
   suspended again at once. A rejoin sent without a running node buys one epoch, not two.
5. **Producing any block in a seated epoch clears the silent count.**
6. **Counting starts at the activation height.** Nothing before it is held against anybody.
7. **No validator is exempt today.** The rule exempts a starting validator (anchor) only while it holds its guaranteed
   seat. On mainnet that hand-over is finished, so the rule applies to every validator, the project's own included.

The numbers are the two that exist already (3 and 2,000). The only new parameter is the 20.

What the operator of a suspended validator sees: the status `SUSPENDED` in `GET /api/v1/validators` and in the
explorer, and a line in the node's log at start-up and at every epoch boundary that says the validator is suspended
and how to rejoin.

**Validator grants.** The grant pays the registration deposit once. A grant validator that is suspended a second time
pays the new deposit itself.

## 4. Alternatives considered

| Option | Why not |
|---|---|
| A bench that doubles (out for 1, 2, 4, 8 … epochs) | Needs nothing from the operator, but a dead node still returns to a seat again and again, and after a long absence the wait punishes an operator who is back |
| Suspend after the first silent epoch | A three-day outage is ordinary on a home board; it would turn bad luck into paperwork |
| Take part of the deposit | The deposit is non-refundable and already in the treasury; there is nothing left to take. A new deposit at the rejoin does the same job |
| A ladder of rejoin prices (3, then 200, then 2,000) | Gentler, but more numbers to explain and tune; two suspensions already mean about nine days absent, twice |
| The node key co-signs the rejoin as proof that the node runs | A signature can be made offline; it proves possession of the key, not a running node. Rule 4 does the job instead |
| A percentage rule (for example, fewer than half of its slots) | Worth having one day, but it answers a different question: a weak node, not an absent one |

## 5. How it stays deterministic

Every node builds the set of an epoch from chain data, and refuses an epoch start that it cannot reproduce. So the
suspension must be a pure function of the chain.

- **Silent count** of a validator: the number of its most recent seated epochs in a row with no block by it, looking
  back from the boundary and stopping at a rejoin transaction or at the activation height. Suspended means a count of
  two or more.
- **Suspension count:** suspensions since activation, set back to zero by 20 seated epochs in a row with a block. It
  decides whether a rejoin needs the deposit.
- Both can be computed from what the chain already holds: who was seated in each epoch, who produced the blocks, and
  the confirmed rejoin transactions. For speed the node keeps them on the validator's record, updated when an epoch
  starts and when a rejoin is applied.
- **Open:** a node that syncs later must reach the same values. A node in light sync mode does not hold the old blocks;
  this case is tested before anything else is built.

## 6. How other chains treat an absent validator

We read the documentation of eighteen chains once. What stood out:

- **"Removed until the operator acts" is a standard rule.** Tezos, Harmony, Cosmos Hub, BNB Smart Chain and Algorand do
  it. Tezos is the closest to this note: silence for two cycles, then the operator registers again, with no money
  penalty.
- **Most chains take no money for downtime.** Of those read, only Cosmos Hub (0.01% of the stake) and BNB Smart Chain
  slash for it.
- **None of the eighteen charges more for a repeat.** The new deposit from the second suspension is stricter than all
  of them. We keep it because the deposit is the only cost a Janzeer validator ever has: there is no stake to reduce.
  This is the part of the rule with no precedent, and the one we most want to hear objections to.
- **No chain read re-seats a validator blindly after a fixed time**, which is what Janzeer does today. The XRP Ledger
  brings a validator back by itself, but only after it has been seen working again.

## 7. What this note does not solve

A validator that dies at the start of an epoch keeps its seat, and its place in the quorum, until the boundary, about
three days later. This rule acts only at boundaries. The XRP Ledger's "Negative UNL" (a temporary, capped list of
validators that are not counted for the quorum) is the known model for closing that gap. It changes the quorum inside
an epoch, which is a larger change, and it is not part of this note.

## 8. What has to change

| Where | What |
|---|---|
| Node | The counters; the election leaves out suspended validators; a new transaction type "rejoin validator"; the `SUSPENDED` status in the API; the log line; an activation height. It is a consensus change, so the protocol version changes |
| SDKs | A builder for the new transaction in the five SDKs, with a shared test vector |
| Command-line client | `jz validator rejoin` |
| Wallets | Nothing |
| Documentation | Operator guide, API reference, glossary, in English and Arabic |

Rollout: every validator operator upgrades before an activation height at an epoch boundary. The height is announced in
advance in the node's release notes and on the project's channel.

## 9. Sources

- The node's source (closed): the downtime check, the building of the epoch's validator set, the validator record.
- Tezos: https://octez.tezos.com/docs/active/proof_of_stake.html
- Harmony: validator documentation at docs.harmony.one, "Definitions"
- Cosmos SDK, slashing module: https://github.com/cosmos/cosmos-sdk/blob/main/x/slashing/README.md
- BNB Smart Chain: https://docs.bnbchain.org/bnb-smart-chain/slashing/slash-rules/
- Algorand: https://dev.algorand.co/concepts/protocol/staking-rewards
- XRP Ledger, Negative UNL: https://xrpl.org/docs/concepts/consensus-protocol/negative-unl
- Ethereum: https://ethereum.org/en/developers/docs/consensus-mechanisms/pos/rewards-and-penalties/

## Change log

- **0.1, 2026-12-26.** First version.
