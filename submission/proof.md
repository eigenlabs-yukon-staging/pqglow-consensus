# 27-chain notar signature, per-message fallback encodings, three key groups

## Idea

A second solver's refinement of the re-tuned design. The notar vote, which is also the block commitment, uses a 27-chain target-sum signature with radices 138 and 139 (24-byte hashes, 11-byte nonce): 659 bytes. Fallback votes and any-variant approvals, which appear only in contested slots, get their own larger encodings that are cheaper to verify, keeping the worst slot under its 200 ms budget. Three key groups: a fully cached hot group holding only the three good-slot leaves (notar vote, by-reference notar approval, final vote), and cold and skip groups that carry 6 path hashes. Notar-fallback approvals are not sent by reference, which saves their leaves; the notar approval by reference and its shared datagram with the final vote are kept. Transactions use Falcon-512 with keys in a registry.

## The design, component by component

**One-time signatures.**

- `nv`: target-sum, 24-byte hashes, 27 chains (20 of radix 138, 7 of radix 139), target sum 2275, 11-byte nonce: 659 bytes, 1443 compressions to verify, 128.0 chosen-message bits.
- `fv`: target-sum, 24-byte hashes, 30 chains (16 of radix 84, 14 of radix 85), target sum 1681, 12-byte nonce: 732 bytes, 836 compressions to verify, 128.1 chosen-message bits.
- `na`: target-sum, 24-byte hashes, 31 chains (25 of radix 73, 6 of radix 74), target sum 1501, 12-byte nonce: 756 bytes, 750 compressions to verify, 128.1 chosen-message bits.
- `fa`: target-sum, 24-byte hashes, 31 chains (25 of radix 73, 6 of radix 74), target sum 1501, 12-byte nonce: 756 bytes, 750 compressions to verify, 128.1 chosen-message bits.

**Votes.**

- `NotarVote`: one-time signature `nv` in key group `hot`.
- `NotarFallbackVote`: one-time signature `fv` in key group `cold`.
- `SkipVote`: a 24-byte hash reveal in key group `skip`.
- `SkipFallbackVote`: a 24-byte hash reveal in key group `skip`.
- `FinalVote`: a 24-byte hash reveal in key group `hot`.

**Certificates.** Mode `approvals`: nodes broadcast approvals, no certificate messages. Bundles: NotarApproval+FinalVote may share one datagram when both are sent.

- `NotarApproval`: a 24-byte hash reveal in key group `hot` when the sender cast a notar vote for the block (by reference to that vote, no block hash); one-time signature `na` in key group `cold` otherwise.
- `NotarFallbackApproval`: one-time signature `fa` in key group `cold`.
- `SkipApproval`: a 24-byte hash reveal in key group `skip`.

**Validator keys.**

- Key group `hot`: 24-byte hashes, `path_levels` 0 (every one-time key cached before the epoch).
- Key group `cold`: 24-byte hashes, `path_levels` 6 (each signature or reveal in this group carries 6 path hashes; validators cache the tree nodes 6 levels above the leaves).
- Key group `skip`: 24-byte hashes, `path_levels` 6 (each signature or reveal in this group carries 6 path hashes; validators cache the tree nodes 6 levels above the leaves).
- One-time keys per slot: 14; key list 1,377,000 bytes per epoch.

**Blocks.** Granularity `block`; shreds carry no signature and the block commitment is the leader's notar vote, sent through the 64 relays.

**Transactions.** falcon-512, public key `registry` (checked and reported, not scored).

**Channels.** ml-kem-768, handshake signed with slh-dsa-sha2-192s.

**Finality proof.** A bundle of votes and approvals with their key paths.
 Size 838,924 bytes (reported, not scored).

## Why the rules hold

The protected checker `pqglow_gate` is the authority on every rule and budget and returned passed: true for this sheet. In brief:

- R1-R3: every vote and approval is a one-time signature, a hash reveal or a registry signature under a key only its sender holds; by-reference approvals inherit the properties of the referenced signed vote.
- R4: hash reveals are used only for messages that name no block, or for approvals sent by reference to the sender's own signed vote for the block in that slot.
- R5: the checker provisions one key per message instance of WP Table 14 (by-reference variants get their own keys).
- R6, R7: approvals mode with the fixed 20% / 60% thresholds; no aggregation on the voting path.
- R9: the largest message payload is 940 bytes, within 1,160.
- R11, R12: 24-byte hashes (NIST category 3) for all consensus evidence; each one-time signature keeps at least 128 chosen-message bits (listed above).
- Budgets: consensus verification 38.589 ms in a good slot (limit 50) and 199.794 ms in the worst slot (limit 200).

## The cost, as the checker computes it

| Part | Value |
| --- | ---: |
| Voting, good slot | 50,546,280 bit/s |
| Voting, skipped slot | 26,382,400 bit/s |
| Voting, worst slot | 556,368,840 bit/s |
| Validator keys | 4,586,940 bit/s |
| **Score: consensus_bits_per_sec** | **63,553,250 bit/s** |
| Starting submission (Quantumglow as published) | 155,905,959 bit/s |
| Classical Alpenglow in the same model (par, not post-quantum) | 67,469,408 bit/s |

The checker executed 9 message variants and 360 rejection tests. Every number here is the checker's own; it is repeated only so a reader can follow it.

## Limits

This is a statement about the rules, cost model and reference deployment of rules.md only. It does not claim security on a real network, optimality, or novelty. By-reference approvals rely on the paper's network model (the referenced vote reaches a node no later than the approval); the re-send cost when it does not is not priced by the model.
