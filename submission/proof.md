# Consensus key groups: 63,530,864 bit/s

The protected checker at `ffabbb0f404811f30b935c9830fcb5a10453e8f1` passed this sheet. The score measures the average validator’s upload in the challenge deployment; it is not a measurement from a running network.

## What changes and why

The starting design caches all 13 one-time keys per slot. Here a validator keeps frequently transmitted leaves at or close to the cache, but supplies Merkle paths for less frequently sent evidence. Separate groups avoid rounding up sparse subtrees unnecessarily. R5 still reserves a distinct key for every message instance, including conditional cases, per validator and per slot. Trees rotate after 18,000 slots. Cached nodes are distributed to the other 1,499 validators before each epoch; groups do not authorize reusing a key.

| Group | Hash bytes | Leaves/slot | Path hashes sent | Nodes cached/epoch |
|---|---:|---:|---:|---:|
| g0 | 24 | 1 | 0 | 18000 |
| g1 | 24 | 4 | 6 | 1125 |
| g2 | 24 | 1 | 6 | 282 |
| g3 | 24 | 1 | 0 | 18000 |
| g4 | 24 | 1 | 0 | 18000 |
| g5 | 24 | 2 | 6 | 563 |
| g6 | 24 | 4 | 6 | 1125 |

## Messages and evidence

R1–R4: signatures bind their payload to the sender. Reveals authenticate only a slot/type or refer to a prior signed vote from the same sender in the same slot for the same block. A receiver buffers a conditional approval until the referenced vote verifies. A fallback-vote reference identifies the vote signed by that sender with its matching fallback key. The final `any` case covers situations without the required reference. Each authenticated evidence type is attributable and transferable in this model.

| Message | When | Evidence | Group |
|---|---|---|---|
| NotarVote | any | ots nv | g0 |
| NotarFallbackVote | any | ots fv | g1 |
| SkipVote | any | reveal  | g1 |
| SkipFallbackVote | any | reveal  | g2 |
| FinalVote | any | reveal  | g3 |
| NotarApproval | own-notar-vote | reveal  | g4 |
| NotarApproval | any | ots na | g5 |
| NotarFallbackApproval | any | ots fa | g6 |
| SkipApproval | any | reveal  | g5 |

Instead of the starting Ax encoding, the one-time signatures below use the sheet’s encodings. The verifier derives the codeword metrics; a signer searches from a secret pseudorandom nonce start. R11 requires the track’s consensus security floor; R12 additionally requires ≥128 chosen-message bits.

| OTS | Radix:count | Target | Hash / nonce B | Signature B | Security / chosen bits | Verify / expected sign / keygen compressions |
|---|---|---:|---|---:|---|---|
| nv (target-sum) | {'138': 20, '139': 7} | 2275 | 24 / 11 | 659 | 192 / 128.0057 | 1443 / 6388.302 / 3744 |
| fv (target-sum) | {'84': 16, '85': 14} | 1681 | 24 / 12 | 732 | 192 / 128.0505 | 836 / 65181.978 / 2546 |
| na (target-sum) | {'73': 25, '74': 6} | 1501 | 24 / 12 | 756 | 192 / 128.0629 | 750 / 64325.941 / 2281 |
| fa (target-sum) | {'73': 25, '74': 6} | 1501 | 24 / 12 | 756 | 192 / 128.0629 | 750 / 64325.941 / 2281 |

R6–R7: validators broadcast approvals with fixed weak/strong thresholds of 20%/60%; no aggregate cert is built on the 20 ms response path. The 80% fast-final and 60% quorum thresholds and the fallback logic remain fixed. The sheet permits these pairs to share a good-slot datagram when sent together: [['NotarApproval', 'FinalVote']].

R8–R9: block granularity `block` uses evidence `notar-vote`. The leader’s attributable, transferable notar vote is relayed via 64 forwarders. The largest single message is 940 B (limit 1,160).

R10: `bundle` finality proof supplies third parties the necessary evidence and openings to on-chain keys; 766,924 B, reported outside the score.

R11/R13: transactions use `falcon-512` with public key `registry` rather than inline. Transaction size is 817 B (limit 4,096); authentication uses a stateless many-time signature. Channels use `ml-kem-768` and `slh-dsa-sha2-192s` for handshake authentication. The paper profile requires categories 3/3/1 for consensus/channels/transactions with hash-only consensus. The consensus score prices authentication of fixed reference blocks, not the sheet’s transaction bandwidth.

## Protected-checker costs

| Metric | Measured |
|---|---:|
| `consensus_bits_per_sec` | 63,530,864 |
| `stack_bits_per_sec` | 84,617,642 |
| `classical_consensus_bits_per_sec` | 67,469,408 |
| `votor_good_bits_per_sec` | 50,546,280 |
| `votor_skip_bits_per_sec` | 26,382,400 |
| `votor_worst_bits_per_sec` | 556,368,840 |
| `key_list_bytes_per_epoch` | 1,370,280 |
| `key_distribution_bits_per_sec` | 4,564,555 |
| `one_time_keys_per_slot` | 14 |
| `max_message_payload_bytes` | 940 |
| `finality_proof_bytes` | 766,924 |
| `transaction_auth_bytes` | 666 |
| `consensus_verify_core_ms` | 38.589 |
| `consensus_verify_worst_core_ms` | 199.794 |
| `executed_variants` | 9 |
| `modelled_variants` | 0 |
| `rejection_tests` | 336 |

Limits: good/worst consensus verification 38.589/199.794 ms versus 50/200; transaction verification 1.152 ms versus 400; slot keygen 22,820 versus 65,536; per-key generation ≤4,096 and expected signing ≤65,536 compressions. The deployment weights good/skip/worst at 988/2/10 per mille; epoch uploads are amortized across 18,000 slots. No real-network security, novelty or global optimality claim is made.
