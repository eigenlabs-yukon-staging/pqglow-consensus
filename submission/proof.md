# Six key groups: three single-key hot trees, three cold trees

## Summary

This sheet uses four target-sum one-time signature encodings, approvals by reference with a
shared datagram, and six key groups: three single-key hot trees that are fully cached and three
cold trees whose messages carry 6 path hashes. The protected checker `pqglow_gate` returns
`passed: true` and `consensus_bits_per_sec` 63,530,864 under the paper profile.

Every number below is the checker's own output for this sheet.

## The design, component by component

### One-time signatures (all target-sum, 24-byte hashes)

| Name | Radices | Target sum | Nonce | Signature | Verify (compressions) | Chosen-message bits |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| `nv` | 20 chains of radix 138, 7 of radix 139 (27 chains) | 2275 | 11 B | 659 B | 1,443 | 128.0057 |
| `fv` | 16 chains of radix 84, 14 of radix 85 (30 chains) | 1681 | 12 B | 732 B | 836 | 128.0505 |
| `na` | 25 chains of radix 73, 6 of radix 74 (31 chains) | 1501 | 12 B | 756 B | 750 | 128.0629 |
| `fa` | 25 chains of radix 73, 6 of radix 74 (31 chains) | 1501 | 12 B | 756 B | 750 | 128.0629 |

Each has 192 security bits. Expected signing work is at most 65,182 compressions (budget 65,536);
key generation is at most 3,744 compressions per key (budget 4,096).

### Key groups (all 24-byte hashes)

| Group | Leaves per slot | `path_levels` | Cached nodes per epoch |
| --- | --- | ---: | ---: |
| `notar` | `NotarVote` (1) | 0 | 18,000 |
| `final` | `FinalVote` (1) | 0 | 18,000 |
| `approve` | `NotarApproval`, by-reference variant (1) | 0 | 18,000 |
| `fallback` | `NotarFallbackVote` (3), `NotarApproval` `any` variant (1), `NotarFallbackApproval` (4): 8 leaves | 6 | 2,250 |
| `skip` | `SkipVote` (1), `SkipApproval` (1): 2 leaves | 6 | 563 |
| `skipfb` | `SkipFallbackVote` (1) | 6 | 282 |

Key list: 1,370,280 bytes per epoch, 14 one-time keys per slot (9 full signatures, 5 reveals).

### Votes

- `NotarVote`: one-time signature `nv` in group `notar` (no path carried).
- `NotarFallbackVote`: one-time signature `fv` in group `fallback` (carries 6 path hashes).
- `SkipVote`: 24-byte hash reveal in group `skip` (carries 6 path hashes).
- `SkipFallbackVote`: 24-byte hash reveal in group `skipfb` (carries 6 path hashes).
- `FinalVote`: 24-byte hash reveal in group `final` (no path carried).

### Certificates

Mode `approvals` (no certificate messages; nodes broadcast approvals), with the bundle
`["NotarApproval", "FinalVote"]`.

- `NotarApproval`: when the sender cast its own notar vote for the block, a 24-byte hash reveal in
  group `approve`, by reference to that `NotarVote` (no block hash); otherwise (`any`) one-time
  signature `na` in group `fallback`, with the block hash.
- `NotarFallbackApproval`: a single evidence, one-time signature `fa` in group `fallback`, with the
  block hash; no by-reference variant.
- `SkipApproval`: 24-byte hash reveal in group `skip`.

### Blocks

Granularity `block`, evidence `notar-vote`: shreds carry no signature and the block commitment is
the leader's notar vote (`nv` in group `notar`), sent through the 64 relays. Unchanged from the
starting submission.

### Transactions

Falcon-512 with the public key in a `registry` (checked and reported, not scored; 666 bytes of
authorization per transaction). Changed from the starting submission's `inline` key.

### Channels

ML-KEM-768 key exchange, handshake signed with SLH-DSA-SHA2-192s. Unchanged from the starting
submission.

### Finality proof

Mode `bundle`. The checker reports 766,924 bytes (20% notar approvals plus 60% final votes);
reported, not scored.

## What changes from the starting submission, and why each rule still holds

1. **Approvals by reference and the shared datagram** (`NotarApproval` by reference to the
   sender's own `NotarVote`; bundle with `FinalVote`). R4: the reveal signs no payload and names
   the block only through the sender's own signed notar vote in that slot, which is the first of
   the three by-reference cases of rules.md section 2. R1-R3: the variant inherits the referenced
   vote's properties (authentic, attributable, transferable). The bundle is
   `["NotarApproval", "FinalVote"]`, the only pair rules.md section 2 admits as a bundle; it shares a
   datagram only when both are sent.
   `NotarFallbackApproval` has no by-reference variant.
2. **Re-tuned one-time signatures** (four encodings instead of Ax). R11: 24-byte hashes, NIST
   category 3, hash family only. R12: every encoding has at least 128 chosen-message bits (table
   above). R5: the verifier provisions one key per message instance of WP Table 14; this sheet has
   14 keys per slot. R9: the largest message payload is 940 bytes, within 1,160.
3. **Key groups with paths**. Cold messages carry 6 path hashes and validators cache the nodes 6
   levels above the leaves; hot messages carry none. All cached nodes hash to a root
   registered on chain. This changes sizes and work only; the checker executes every hash-based
   variant against the full-depth tree and confirms the cached-node counts.
4. **Transactions with registry keys**. R13: a reference transaction is 817 bytes, within 4,096,
   signed with a stateless many-time scheme (Falcon-512, category 1, lattice).

Unchanged: R6 (approvals mode with the fixed 20% / 60% thresholds), R7 (no aggregation on the
voting path), R8 (the block commitment is the leader's notar vote, a one-time signature, so it is
attributable and transferable), R10 (bundle finality proof).

Budgets: consensus verification 38.589 ms of one core in a good slot (budget 50) and 199.794 ms
in the worst slot (budget 200); transaction verification 1.152 ms (budget 400); one-time key
generation 22,820 compressions per slot (budget 65,536).

## The cost, as the checker computes it

| Part | Value |
| --- | ---: |
| `votor_good_bits_per_sec` | 50,546,280 |
| `votor_skip_bits_per_sec` | 26,382,400 |
| `votor_worst_bits_per_sec` | 556,368,840 |
| `key_list_bytes_per_epoch` | 1,370,280 |
| `key_distribution_bits_per_sec` | 4,564,555 |
| **`consensus_bits_per_sec` (score)** | **63,530,864** |
| `stack_bits_per_sec` (reported) | 84,617,642 |
| Starting submission (Quantumglow as published) | 155,905,959 |
| Classical Alpenglow in the same model (par, not post-quantum) | 67,469,408 |

The checker executed 9 message variants and 342 rejection tests.

## Limits

This is a statement about the rules, cost model and reference deployment of rules.md only. It is
not a claim that the design is secure on a real network, that it is optimal, or that any idea in
it is new. By-reference approvals rely on the paper's network model (a referenced vote reaches a
node no later than the approval); the cost of re-sending a vote that did not arrive is not priced.
