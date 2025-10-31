# zk-ecdsa (Noir)
Minimal Noir circuit that verifies an ECDSA signature by recovering the signer’s Ethereum address and asserting it matches an expected address.
The circuit checks that a given signature corresponds to a message and public key without revealing any private signing key or sensitive intermediate values.

## Project layout
```
.
├─ src/
│  └─ main.nr
├─ Nargo.toml
└─ (build artifacts in /target after compile)
```

## Inputs

- pub_key_x, pub_key_y: 32-byte secp256k1 affine coordinates (big-endian).
- signature: 64 bytes = r || s (no recovery id v).
- hashed_message: 32-byte digest of the message (match whatever your signer used).
- expected_address: Ethereum address as a field element.
Note on a v0.30.0 type-width error (and the fix)

## When using noir-array-helpers on Noir v0.30.0, nargo check may fail with:

```
Integers must have the same bit width LHS is 64, RHS is 8
.../noir-array-helpers/v0.30.0/src/lib.nr:7:22
.../noir-array-helpers/v0.30.0/src/lib.nr:14:22
```

Fix applied: change the shift amount casts from as u8 to as u64 in both lines:

```
value |= (arr_a[i * 8 + j] as u64) << ((56 - j * 8) as u64);
value |= (arr_b[(i - 4) * 8 + j] as u64) << ((56 - j * 8) as u64);
```

This aligns the shift operand widths with u64 and resolves the error.