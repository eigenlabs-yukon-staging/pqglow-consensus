# Hot and cold key groups, with approvals by reference

## The design

The sheet is the starting submission (Quantumglow as published) with three changes: approvals by
reference, a shared datagram, and two key groups. Every component is listed below, including
those that are the same as in the starting submission.

- **One-time signature.** Ax: WOTS with target sum, chain length 32, 39 chains, target 781,
  24-byte hashes, a 16-byte nonce; 952 bytes.

- **Votes.** As in the starting submission: notar and notar-fallback votes carry a full Ax
  signature (952 bytes); skip, skip-fallback and final votes are 24-byte hash reveals.
- **Certificates.** Approvals mode.
  - `NotarApproval` has two variants. When the sender itself cast a notar vote for the block
    (`own-notar-vote`), the approval is a 24-byte hash reveal sent by reference: it omits the
    block hash and points to that vote. In every other case (`any`) it is a full Ax signature.
  - `NotarFallbackApproval` has three variants: by reference to the sender's own notar vote, by
    reference to its own j-th notar-fallback vote, and otherwise a full Ax signature.
  - `SkipApproval` is a 24-byte reveal, as before.
  - The pair `NotarApproval`, `FinalVote` is bundled: both are triggered by the notar cert, so
    in a good slot they share one datagram of 8 + 24 + 24 + 44 = 100 wire bytes.
- **Validator keys.** Two key groups of 24-byte hashes instead of one.
  - `hot`, `path_levels` 0: the keys of the notar vote, skip vote, final vote, the by-reference
    notar approval and the skip approval. Five keys per slot, all cached by every validator.
  - `cold`, `path_levels` 4: the 13 keys of the fallback messages (three notar-fallback votes,
    the skip-fallback vote, the full-signature notar approval, and the eight notar-fallback
    approval keys). Validators cache one root per slot; each of these messages carries a
    four-hash path, 96 bytes.
- **Blocks.** Shreds carry no signature. The block commitment is the leader's notar vote, a full Ax
  signature under a hot key, sent through the 64 relays.
- **Transactions.** Falcon-512, with the public key in the transaction.
- **Channels.** ML-KEM-768, with the handshake signed with SLH-DSA-SHA2-192s.
- **Finality proof.** A bundle of votes with their key paths.

## Why each rule still holds

The by-reference variants used here are the cases listed in rules.md, section 2 ("By reference,
exactly"). Final, skip and skip-fallback votes and the skip approval name no block (rules.md,
section 2, "Messages"), so a reveal alone is their evidence.

- **R1 to R3.** A by-reference approval is a reveal under its own one-time key plus the signed
  vote it points to. Only the sender can produce either. Both keys open to the sender's on-chain
  root (the cold ones through the carried path and the cached per-slot root), so the pair is
  attributable and can be handed to another node. The `any` variants are full Ax signatures.
- **R4.** A reveal stands for a message that names a block only by reference. A receiver counts
  it only together with the sender's signed vote for the same slot under the matching key, and
  reads the block from that vote; the j-th by-reference fallback approval pairs with the j-th
  notar-fallback key and no other. A correct node casts one notar vote per slot, so its
  approval can be counted only for the block it voted for. A correct node that approves a block
  it did not vote for uses the `any` variant. A dishonest node that sends different votes to
  different nodes gains nothing it could not get by signing different approvals, and exposes
  two signed votes.
- **R5.** The checker provisions 18 keys per slot, one for every message a node could send.
- **R6, R7.** Approvals mode with the fixed 20% and 60% thresholds; no aggregation.
- **R8, R9.** The block commitment is still the leader's notar vote (hot group, no path). The
  largest message is a cold full signature: 8 + 32 + 952 + 96 = 1,088 payload bytes, under 1,160.
- **R10.** A third party can be given 300 by-reference notar approvals, each with the vote it
  points to, and 900 final votes, all with their paths: 962,824 bytes.
- **R11, R12.** All hashes are 24 bytes (category 3); ML-KEM-768 and SLH-DSA-SHA2-192s are
  category 3; Falcon-512 is category 1, which the transaction floor admits. Ax keeps 147 bits
  when the leader chooses the block.
- **R13.** Falcon-512 with an inline key: a reference transaction is 1,714 bytes, under 4,096.
- **Budgets.** Consensus verification is 12.286 ms of one core in a good slot and 103.974 ms in
  the worst slot.

## The cost, as the checker computes it

| Part | Starting submission | This design |
| --- | ---: | ---: |
| Voting, good slot | 128,794,080 bit/s | 68,114,560 bit/s |
| Voting, worst slot | 577,294,880 bit/s | 629,100,320 bit/s |
| Key list per validator per epoch | 5,616,000 bytes | 2,592,000 bytes |
| Validator keys | 18,707,520 bit/s | 8,634,240 bit/s |
| Finality proof | 854,824 bytes | 962,824 bytes |
| **Score: consensus_bits_per_sec** | **155,905,959** | **86,399,368** |

Good slot: each node sends a notar vote (1,036 wire bytes) and one 100-byte datagram to 1,499
peers, 1,136 x 1,499 x 40 = 68,114,560 bit/s. Key list: (5 + 1) x 24 bytes x 18,000 slots =
2,592,000 bytes. The worst slot costs more than before, because fallback signatures carry a
path; it is 1% of slots in the score. The checker computes every number itself.

## Limits

This is a statement about the rules, cost model and reference deployment of rules.md only. A
by-reference approval relies on the paper's network model: the vote it points to reaches a
correct node no later than the approval, and a node that never received the vote cannot count
the approval until the vote is re-sent. That cost is not priced. The design is not claimed to be
secure on a real network, optimal or new.
