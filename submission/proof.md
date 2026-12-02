# Exhaustive-search baseline — 7-round AES-128 key recovery

## Target

The protected target is 7-round AES-128 (standard AES round function; the final
round omits MixColumns) under one fixed, uniformly random 128-bit key. The public
evidence is five (plaintext, ciphertext) pairs `(p_i, c_i)`, `i = 1..5`, held in
the protected `checkers/target.json`.

## Claim

The key

```
K = 5754ba2b26a2edf86492bb50fd0421cb
```

satisfies `E_K(p_i) = c_i` for all `i = 1..5`, where `E_K` is 7-round AES-128.
The protected `keyrec` checker recomputes all five encryptions with `K` and
confirms `matched_pairs == total_pairs == 5` (`passed: true`).

## Attack: full exhaustive sweep (no early stop)

The attack is a deterministic full sweep of the 128-bit key space:

1. **First-pair sweep.** For each of the `2^128` candidate keys `k`, compute
   `E_k(p_1)` and keep `k` in a set `S` iff `E_k(p_1) = c_1`. This step performs
   **exactly `2^128`** reduced-round block evaluations (one per candidate).
2. **Confirmation.** For each `k` in `S`, test the remaining four pairs,
   at most `4` block evaluations per key. Output the `k` passing all five.

### Work bound (directed inequalities, exact products)

Model a wrong key's output on a fixed input as uniform over the `2^128` possible
128-bit blocks. Then:

- The confirmation set satisfies `K in S`, and the expected number of **wrong**
  keys in `S` is at most `(2^128 - 1) * 2^-128 < 1`.
- Step 2's expected cost is therefore at most `4 * (1 + (2^128 - 1) * 2^-128) < 8`
  block evaluations.

Let `W` be the total number of block evaluations. Combining the exact first-pair
cost with the confirmation bound:

```
2^128  <=  W  <=  2^128 + 8  =  2^128 * (1 + 8 * 2^-128)  <  2^128 * (1 + 2^-124).
```

Taking base-2 logarithms and using `log2(1 + x) < x / ln 2 < 2x` for `0 < x < 1`:

```
128  <=  log2(W)  <  128 + 2^-123.
```

Hence `work_log2 = 128` at integer precision, which is the exhaustive-search
reference. This baseline establishes `bits_lost = 128 - 128 = 0`: it is exactly a
brute-force key search and claims no improvement.

## Uniqueness of the recovered key

Under the same uniform model, for a key `k != K` the probability that
`E_k(p_i) = c_i` for all five pairs is at most `(2^-128)^5 = 2^-640`. By a union
bound over the at most `2^128 - 1` wrong keys, the expected number of wrong keys
consistent with all five pairs is at most `(2^128 - 1) * 2^-640 < 2^-512`. So `K`
is the unique key consistent with the public evidence except with probability at
most `2^-512`, and the recovery is well defined.

## What a real smash would claim

A genuine cryptanalytic submission replaces this sweep with an attack whose total
block-evaluation count `W` satisfies `log2(W) < 128`, declares the integer
`work_log2` it proves by a directed-inequality ledger of the same form, and so
establishes `bits_lost = 128 - work_log2 > 0`.
