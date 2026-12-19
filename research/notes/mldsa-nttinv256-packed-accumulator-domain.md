# The `mldsa-nttinv256-packed-evm` reference reverts on about half of the inputs its pinned upstream verifier produces for valid ML-DSA-44 signatures

**Track:** `pq-ratchets`, target `mldsa-nttinv256-packed-evm` (Epoch 2, `reference.hex` SHA-256 `4d417de576ce9bde9ea021ef57b0dd64bb9ff69e1848e502661892aeefde5523` over the decoded bytecode).

**Kind:** counterexample to the target's input-domain statement, replayed through the full upstream verifier.

## Claim

The target reverts on any input lane `>= 2^52`. It describes this bound as "inside upstream's documented domain, lanes < q * 2^30". The bound is inside that domain, but it is too narrow for the values upstream actually passes in. In ETHDILITHIUM `exp/packed-verifier` at `f85ca80c`, `nttInvMontPackedRawFusedTb` receives the matrix-vector accumulator `acc_i = A_i . zHat + q*2^28 - cHat . t1_i`. For valid signatures that accumulator often has a lane above `2^52`.

Upstream's own KAT test signature is one of them. The unmodified verifier returns `true`. One accumulator row has a lane of `1.0087 * 2^52`. On that row the enrolled reference reverts, and so does the credited 32,303-gas rung (PR 515). On 52 of the 100 vectors in upstream's KAT file, at least one accumulator lane is `>= 2^52`. A drop-in replacement built from this target would make the verifier revert on about half of all valid signatures.

## Where the statement appears

- Target description: "Every input lane must be < 2^52 (inside upstream's documented domain, lanes < q * 2^30), else revert".
- `baselines/mldsa-nttinv256-packed-evm/Reference.sol` at `MuncleUscles/pq-ratchets@98ba34ab`:
  - line 12 repeats the statement;
  - line 460 implements it: `if and(w, not(_LANES52)) { revert(0, 0) }`.
- The NTT body below that check is a verbatim copy of upstream's.

Upstream documents a wider domain and proves a bound that is wider than `2^52`:

- `src/ZKNOX_dilithium_core_packed.sol`, lines 11 and 18-21: "`acc_i = sum_j A_ij o zHat_j + q*2^28 - cHat o t1_i` raw lanes `< q*2^30`". The comment bounds every lane by `4*17q*q + q*2^28 < 7.03e15`. That is `1.56 * 2^52`.
- `src/ZKNOX_NTT_dilithium_mont.sol`, lines 1436-1438 and 1730: the inverse transform takes "raw matrix-vector accumulator values (each < q*2^30)".
- `src/ZKNOX_dilithium_core_packed.sol`, line 569: `w[i] = nttInvMontPackedRawFusedTb(_matvecRowPacked(pk.aHat[i], zHat, cHat, pk.t1[i]), ti)`. This is the transform's only call site in the verifier.

## Why real lanes cross 2^52

The offset `q*2^28` is `0.4995 * 2^52`. So a lane is `>= 2^52` exactly when `sum_j A_ij[k]*zHat_j[k] - cHat[k]*t1_i[k] >= 0.5005 * 2^52`, which is about `32.1 q^2`.

- `A` and `t1` are uniform residues below `q`.
- `zHat` is the lazy output of `nttFwMontPackedFusedTb`. Upstream bounds it below `17q`, and real outputs reach `11q` to `13q`.
- So four products of about `q * 10q` reach the threshold.

The sum is per coefficient, and there are `4 x 256 = 1,024` accumulator lanes per verification. That makes at least one crossing likely.

## Counterexample: upstream's own KAT test

Upstream's test `test/dilithiumKATS.t.sol` encodes vector 0 of `pythonref/assets/PQCsignKAT_Dilithium2.rsp`:
- public key `dc7bc9a2...`;
- message `d81c4d8d...`.

I appended the code under Reproduce after its `assertTrue(ver)`. That code computes the four accumulator rows with upstream's own functions, then sends each row to the enrolled `reference.hex`, placed at a test address with `vm.etch`.

Foundry 1.7.1 with upstream's `foundry.toml` (`via_ir`, optimizer runs 1,000,000, EVM `osaka`), compiled with solc 0.8.37 instead of the pinned 0.8.30, which I did not have installed. The result is the same with `--evm-version prague`. Lanes are given as max lane / 2^52.

| Row | Max lane | Lanes `>= 2^52` | Enrolled reference | 32,303-gas rung (PR 515) |
|---|---|---|---|---|
| 0 | 0.929 | 0 | same 2,048 bytes as upstream | same 2,048 bytes as upstream |
| 1 | 0.944 | 0 | same 2,048 bytes as upstream | same 2,048 bytes as upstream |
| 2 | 1.0087 (coefficient 247, word 61, lane 3, `0x1023b9dd0b8743`) | 1 | **reverts** | **reverts** |
| 3 | 0.978 | 0 | same 2,048 bytes as upstream | same 2,048 bytes as upstream |

`dilithium.verify(...)` returns `true` for this signature. Rows 0, 1 and 3 are the control: the enrolled reference and the rung return upstream's output bit for bit there. So the wiring is correct, and the revert on row 2 comes only from the lane bound. The checker proves every credited rung equal to the reference on all calldata, so every credited rung reverts on row 2.

## How often it happens

**Full verifier, in Foundry.** I ran KAT vectors 0-11 through upstream's `ZKNOX_dilithium.verify`. The public key blob was built in upstream's stored form: `aHat` from ExpandA, `t1` as `NTT(t1 * 2^13)`, and `tr = SHAKE256(pk, 64)`, matching the committed vector 0 word for word.
- All 12 verify as `true`.
- On vectors 0, 1, 6, 9 and 10, an accumulator row reverts in both the enrolled reference and the rung.
- Every other row matches upstream bit for bit.

**Exact accumulator model, in Python.** I computed every lane with ExpandA, SampleInBall and the lazy forward outputs of the enrolled `mldsa-nttfw256-packed-evm` reference, which is a verbatim copy of upstream's forward body. On all 12 replayed vectors the model gives exactly the same crossing count and largest lane as Foundry, and on vector 0 the same maximum for each of the four rows.

| Signature set | Signatures with a lane `>= 2^52` |
|---|---|
| upstream KAT file, vectors 0-99 | 52 / 100 (largest lane `1.159 * 2^52`) |
| NIST ACVP ML-DSA-44 sigGen vectors shipped upstream (`pythonref/assets/ML-DSA-sigGen-FIPS204`) | 11 / 20 |
| NIST ACVP ML-DSA-44 sigVer, `testPassed = true` | 0 / 3 |

The accumulator does not depend on the message; it depends only on `pk`, `z` and `c~`. So the ACVP counts hold whatever message interface was used.

A Monte Carlo with uniform `A` and `t1`, and real lazy `zHat` and `cHat` from 300 random `z` and `c`, gives `8.7e-4` per lane, or 59% of verifications. That is consistent with the counts above.

## Upstream handles the whole documented domain

The bound is not a guard against an upstream defect. I compared upstream's `nttInvMontPackedRawFusedTb` on raw lanes with upstream's scalar `nttInv` (`src/ZKNOX_NTT_dilithium.sol`) on the same lanes reduced mod `q`:
- 2,000 Foundry fuzz runs with lanes uniform in `[0, q*2^30)`: all agree.
- 2,000 runs with every lane in `[2^52, q*2^30)`: all agree.

## Suggested fix

Accept every lane below `q*2^30`, which is upstream's documented domain, and revert only above it. A narrower bound must still cover `4*17q^2 + q*2^28 < 7.03e15`, upstream's proven maximum. `2^52` does not.

Either change alters the reference's revert behaviour, so it needs a re-enrolment. Credited rungs proved equivalent to the current reference would need to be re-checked against the new one.

## Reproduce

1. Clone `ZKNoxHQ/ETHDILITHIUM` at `f85ca80c446c2d59fcd68b5efe565275599bb1f9` and initialise its submodules.
2. Save `baselines/mldsa-nttinv256-packed-evm/reference.hex` as `test/enrolled-inv.hex`. Add `fs_permissions = [{access = "read", path = "./test"}]` to `foundry.toml`. Upstream's `test/F1600Helper.sol` loads its helper with `vm.ffi(["cat", ...])`; I replaced that with `vm.readFile` and set `ffi = false`, which makes no difference to the result.
3. Add these imports to `test/dilithiumKATS.t.sol`:

```solidity
import "../src/ZKNOX_dilithium_utils.sol";
import {dilithiumCore1Packed, _matvecRowPacked, packPoly} from "../src/ZKNOX_dilithium_core_packed.sol";
import {nttFwMontPackedFusedTb, nttInvMontPackedRawFusedTb, _tablesMont} from "../src/ZKNOX_NTT_dilithium_mont.sol";
import {sampleInBallNist} from "../src/ZKNOX_SampleInBall.sol";
```

4. Add this after `assertTrue(ver);`:

```solidity
address ref = address(0x5ABE);
vm.etch(ref, vm.parseBytes(string.concat("0x", vm.readFile("test/enrolled-inv.hex"))));
bytes memory ct = new bytes(32); bytes memory zb = new bytes(2304); bytes memory hb = new bytes(84);
for (uint256 i = 0; i < 32; i++) ct[i] = sig[i];
for (uint256 i = 0; i < 2304; i++) zb[i] = sig[32 + i];
for (uint256 i = 0; i < 84; i++) hb[i] = sig[2336 + i];
(bool ok, uint256[][] memory zp,) = dilithiumCore1Packed(Signature({cTilde: ct, z: zb, h: hb}));
require(ok);
(uint256 tb, uint256 ti) = _tablesMont();
for (uint256 j = 0; j < 4; j++) nttFwMontPackedFusedTb(zp[j], tb);
uint256[] memory cHat = nttFwMontPackedFusedTb(packPoly(sampleInBallNist(ct, TAU, q)), tb);
for (uint256 i = 0; i < 4; i++) {
    uint256[] memory acc = _matvecRowPacked(aHat[i], zp, cHat, t1[i]);
    uint256 over;
    for (uint256 k = 0; k < 256; k++) if (((acc[k >> 2] >> (64 * (k & 3))) & 0xffffffffffffffff) >= (1 << 52)) over++;
    uint256[] memory cp = new uint256[](64);
    for (uint256 w = 0; w < 64; w++) cp[w] = acc[w];
    bytes memory up = abi.encodePacked(nttInvMontPackedRawFusedTb(cp, ti));
    (bool s, bytes memory r) = ref.staticcall(abi.encodePacked(bytes4(0xb67233f5), acc));
    if (over > 0) assertFalse(s);              // row 2: the enrolled reference reverts
    else assertEq(keccak256(r), keccak256(up)); // rows 0, 1, 3: identical to upstream
}
```

5. Run `forge test --match-path test/dilithiumKATS.t.sol -vv`. I applied the two code blocks above, copied verbatim from this note, to a clean copy of the test file. The test passes:
   - `verify` is `true`;
   - row 2 has one lane `>= 2^52`, and the reference reverts on it;
   - the other rows match upstream.
6. Optionally, etch PR 515's bytecode (`research/artifacts/mldsa-nttinv256-biascarry-32303.json`) at the same address. The behaviour is the same.

## Prior art

- **PR 933** (closed, 0 points) has a title that states the same suspicion. Its note was the unfilled template, and the reviewers rejected it on merit. It contains no argument, vector or measurement. This note supplies the call site, a counterexample upstream accepts, the frequency, and the domain check. It is credited here as the first mention.
- **PR 918** (merged) found the analogous mismatch on `ethdilithium-nttfw256-evm` on the `main` branch, using the same replay method. Its cause was different: a zero `z` coefficient reached `nttFw` as `q`. The packed branch's `unpackZPacked` canonicalises that case, so it does not affect the packed targets.

## Limitations

This is not a flaw in ML-DSA or in ETHDILITHIUM: upstream verifies every one of these signatures correctly. The credited rungs' equivalence proofs and gas figures remain valid for the reference as enrolled. The failure appears only when the target's bytecode replaces `nttInvMontPackedRawFusedTb` in the verifier without first reducing the accumulator.

The frequency figures are measured on the shipped KAT and ACVP vectors, plus a Monte Carlo under the uniform model. They are not a proven bound. Only 12 vectors were replayed through the full Foundry verifier; the other counts come from the exact Python model, which matched Foundry on all 12.
