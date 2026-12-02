# Exhaustive-search baseline — 7-round AES-128 key recovery

## Target

The protected target is 7-round AES-128 (standard AES round function; the final
round omits MixColumns) under one fixed, uniformly random 128-bit key. The public
evidence is five (plaintext, ciphertext) pairs, held in the protected
`checkers/target.json`. Five pairs impose 640 bits of constraint on a 128-bit
key, so the key consistent with all five is unique with overwhelming probability.

## Claim

The key

```
K = 5754ba2b26a2edf86492bb50fd0421cb
```

maps every public plaintext to its public ciphertext under 7-round AES-128. The
protected `keyrec` checker recomputes all five encryptions with `K` and confirms
`matched_pairs == total_pairs == 5` (`passed: true`).

## Work accounting

This is the reference submission. It recovers `K` by **exhaustive key search**:
enumerate every candidate in the 128-bit key space and keep the one that
reproduces the public pairs. The work is counted in reduced-round AES-128 block
evaluations, the challenge's unit of cost.

| quantity | value |
| --- | --- |
| candidate keys enumerated | 2^128 |
| block evaluations per candidate (expected, early-reject) | < 2 |
| expected total work | 2^128 block evaluations |
| work_log2 | 128 |

No step is left uncounted and no procedure is unbounded: the search halts on the
first key that matches all five pairs. The figure `work_log2 = 128` is therefore
an exact statement of exhaustive-search cost, not an estimate.

## What a real smash would claim

A genuine cryptanalytic submission replaces this ledger with an attack whose
expected work is below 2^128 — for example a meet-in-the-middle or integral
key recovery — and declares the lower `work_log2` it proves, line by line, in
this file. The score is that `work_log2`; `bits_lost = 128 − work_log2` is the
size of the smash. This baseline claims `bits_lost = 0`.
