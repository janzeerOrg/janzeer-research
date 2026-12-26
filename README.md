# Janzeer research and design notes

Design notes, plans and measurements of the **Janzeer** blockchain, published so that they can be read and criticised
before the code is written.

**What these are.** Working notes of a small project. They are not papers: nothing here is peer reviewed. They are
written with AI assistance and checked by the project. Every note says at its top whether it is a plan, a decision or
something already built, and carries a change log, because plans change.

**What these are not.** A roadmap with dates, a promise that something will be built, or a statement about the price or
value of JNZ. What the network does today is described in the official documentation:
https://github.com/janzeerOrg/janzeer-docs

## Notes

| # | Note | Status | Last change |
|---|---|---|---|
| 0001 | [Post-quantum signatures for user accounts](notes/0001-post-quantum-accounts.md) | Plan | 2026-12-25 |
| 0002 | [Post-quantum signatures for validators and the P2P handshake](notes/0002-post-quantum-validators.md) | Plan | 2026-12-25 |
| 0003 | [Absent validators: suspension after repeated downtime](notes/0003-absent-validators.md) | Decided | 2026-12-26 |

## Status words

| Word | Meaning |
|---|---|
| Plan | A design on paper. Nothing is built |
| Decided | The project has chosen this; it is still not built unless the note says so |
| Built | Released; the note names the version |
| Dropped | We decided against it; the note says why and stays for the record |

## Found a mistake?

That is what this repository is for. Open a **discussion** for a question or an objection to a design, or an **issue**
for a plain error (a wrong number, a broken link). Pull requests that fix errors are welcome; a change to a design is
discussed first.

The node's source is closed; the SDKs, wallets, command-line client and documentation are open at
https://github.com/janzeerOrg. Community: https://t.me/janzeer_community

## Licence

Text: CC BY 4.0, see [LICENSE](LICENSE).
