# The `p521-field-mul-evm` reference rejects its own products

**Target:** `p521-field-mul-evm` (Epoch 3), `reference.hex` SHA-256 `69af1dd8baf6c4cfa0698cda9aba0909f2c2e0fd91814caa5c822d879f305367`. **Kind:** counterexample to the target's input domain, replayed on the pinned upstream bytecode.

## Claim

The reference reverts when limb 1 of either operand is above `2^105 - 1`. Its pinned upstream, `p521Multiply` in nconsigny/evm-pq-verifiers at `1329b29e`, takes "carried" operands, whose limb 1 may be up to `2^105 + 2^51 - 1`, and leaves such limbs itself. The reference runs the same arithmetic, so it returns such limbs and then rejects them.

For `z = [2^105 - 1, 1, 2, 2, 2^101 - 1]` (limb 0 first, every limb within its mask), the reference returns `z^2` with limb 1 equal to `2^105`, then reverts on `z * z^2`. Upstream's P-521 verifier makes that call in its on-curve test when the public key's x is the value of `z`, the x-coordinate of a point on the curve. Upstream's `Multiply` returns `z^3 mod p` for it. The 648-gas frontier (PR 1083) reverts too.

## The two bounds

- [Reference.sol](https://github.com/MuncleUscles/pq-ratchets/blob/83640a08bab3698ccf016d65c491385984075693/baselines/p521-field-mul-evm/Reference.sol) lines 22-23 revert if a limb 0-3 is above `2^105 - 1` or limb 4 above `2^101 - 1`. The target description calls these "canonical limb bounds".
- [P521Field.eas](https://github.com/nconsigny/evm-pq-verifiers/blob/1329b29e7bb8516b7821fa4ab6043696b4d321e76a5bb60c354fb9800a017fff/src/p521/geas/lib/P521Field.eas) lines 20-27: "The limbs are not unique: a limb may be above 2^105 [...] It leaves limbs below 2^105, limb 1 below 2^105 + 2^51 and limb 4 below 2^101: "carried" limbs". Line 38: "What a caller must give: elements with carried limbs". Line 4042: "RES = OPA OPB, for operands whose limbs are carried".
- [units/test_p521_field.py](https://github.com/nconsigny/evm-pq-verifiers/blob/1329b29e7bb8516b7821fa4ab6043696b4d321e76a5bb60c354fb9800a017fff/units/test_p521_field.py) line 16: `CARRIED = [M, M + 2**51, M, M, M4]`, "the bounds of the limbs a multiplication leaves, inclusive". Its `test_multiply` (lines 87-96) starts with `CARRIED` times `CARRIED`.

Only limb 1 differs. Rungs are proved equal to the reference, so they keep the narrower check.

Limb 1 can pass `2^105 - 1` because the last step (Reference.sol lines 38-40, [P521Field.yul](https://github.com/nconsigny/evm-pq-verifiers/blob/1329b29e7bb8516b7821fa4ab6043696b4d321e76a5bb60c354fb9800a017fff/src/p521/yul/lib/P521Field.yul) lines 664-666) folds the carry out of limb 4 into limb 0 and adds limb 0's carry to the masked column-1 value without masking again:

```
mc := add(l0, shr(101, mc))
mstore(0, and(mc, M))
mstore(32, add(l1, shr(105, mc)))
```

## Results

`x = value(z) < p`, and with `y = 0x1e8e86c071d302f2740468051bee9bed219753d12899b7b5180560d7c9b1ef992d356896632c62724116dac6a651cac5b7dcac2957a1ab188d23c5c654577acae02`, `y^2 = x^3 - 3x + b mod p`. On Anvil 1.7.1 (Prague):

| Call | Code | Result |
| --- | --- | --- |
| `mulP521(z, z)` | `reference.hex` | `[0x40, 2^105, 0x1ffffffffffffffffffffffffc3, 0x17, 0xc]`, value `x^2 mod p` |
| `mulP521(z, z^2)`, `mulP521(z^2, z)` | `reference.hex` | both revert |
| the same three calls | PR 1083 (`research/artifacts/p521-packed-pair.json`) | same limbs, then both revert |
| `Multiply(z, z)`, `Multiply(z, z^2)` | upstream `units/P521Field.hex` | the same limbs; carried limbs of `x^3 mod p` |
| `CARRIED` times `CARRIED` | `reference.hex` / upstream unit | reverts / carried limbs of the right value |
| control `zc = [2^105 - 1, 1, 2, 1, 2^101 - 1]`: `zc^2`, then `zc * zc^2` | `reference.hex` | `zc^2` has limb 1 below `2^105`; `zc^3 mod p`, limb for limb upstream's |

**In upstream's verifier.** [P521.eas](https://github.com/nconsigny/evm-pq-verifiers/blob/1329b29e7bb8516b7821fa4ab6043696b4d321e76a5bb60c354fb9800a017fff/src/p521/geas/P521.eas) lines 631-637 test that Q is on the curve: `T0 = Qy Qy`, `T1 = Qx Qx`, then `Multiply` with `OPA = Qx`, `OPB = T1`. Lines 729-733 jump to `Reject` if the result is not zero, and line 745 starts the MODEXP calls. I ran the pinned `src/p521/geas/P521.hex` on `Qx = x`, `Qy = y`, `r = s = 1`, digest 0, with 60,000 gas, under `debug_traceCall`. It reads the ten limbs that each `Multiply` call loads. The calls are `y * y`, `z * z` and `z * z^2`, with `z^2` equal to the reference's output limb for limb. The program then reaches its STATICCALL to MODEXP (0x05). With `Qy + 1`, which is off the curve, it makes the same last two products and reverts without any STATICCALL. Upstream's test accepts the point. The reference reverts on the test's third product. Lines 840-841 and 860-870 feed products into products in the same way (`Z^2`, then `Z * Z^2`).

## Fix

Accept limb 1 up to `2^105 + 2^51 - 1`, upstream's `CARRIED` bound. The arithmetic is upstream's, and upstream's tests run it at that bound. Existing rungs would then need new checks. Alternatively, say in the description that the target takes only limbs within their masks, which is narrower than upstream's operands, and that its outputs can fall outside that domain.

## Limitations

This is not a report of an upstream bug: upstream's `Multiply` returned correct carried results on every operand pair above. The finding is about the enrolled interface. The witness is constructed. No private key or signature is known for the key `(x, y)`, and `r = s = 1` is not a signature, so the run only shows which operands upstream multiplies in its on-curve test. No claim is made about how often such limbs occur. Credited rungs keep their gas figures and proofs for the enrolled reference.

## Reproduce

Files: `baselines/p521-field-mul-evm/reference.hex` (pq-ratchets `main`), `research/artifacts/p521-packed-pair.json` (pq-ratchets `research`, PR 1083), and `units/P521Field.hex` and `src/p521/geas/P521.hex` from nconsigny/evm-pq-verifiers at `1329b29e7bb8516b7821fa4ab6043696b4d321e76a5bb60c354fb9800a017fff`. Run `python3 repro.py reference.hex p521-packed-pair.json P521Field.hex P521.hex anvil` with Python 3.12 (standard library only) and Foundry 1.7.1. It installs the four runtime codes on a local Anvil node with `anvil_setCode` and prints each result above.

```python
"""python3 repro.py REFERENCE_HEX FRONTIER_JSON UNIT_HEX PROGRAM_HEX [ANVIL]: see the note's Reproduce section."""
import json, socket, subprocess, sys, time, urllib.request
M, M4, P = 2**105 - 1, 2**101 - 1, 2**521 - 1
B = 0x51953eb9618e1c9a1f929a21a0b68540eea2da725b99b315f3b8b489918ef109e156193951ec7e937b1652c0bd3bb1bf073573df883d2c34f1ef451fd46b503f00
CARRIED = [M, M + 2**51, M, M, M4]
val = lambda l: sum(v << 105 * i for i, v in enumerate(l))
carried = lambda l: all(v <= b for v, b in zip(l, CARRIED))
w = lambda v: '%064x' % v
def code(p):
    t = open(p).read().strip()
    t = json.loads(t)['bytecode'] if p.endswith('.json') else t
    return t if t.startswith('0x') else '0x' + t
codes = [code(p) for p in sys.argv[1:5]]
s = socket.socket(); s.bind(('127.0.0.1', 0)); port = s.getsockname()[1]; s.close()
node = subprocess.Popen([sys.argv[5] if len(sys.argv) > 5 else 'anvil', '--port', str(port), '--hardfork', 'prague', '--silent'])
def rpc(m, *a):
    r = urllib.request.Request('http://127.0.0.1:%d' % port, json.dumps({'jsonrpc': '2.0', 'id': 1, 'method': m, 'params': a}).encode(), {'Content-Type': 'application/json'})
    return json.loads(urllib.request.urlopen(r, timeout=120).read())
try:
    for _ in range(100):
        try: rpc('eth_chainId'); break
        except OSError: time.sleep(0.1)
    REF, FR, UNIT, PROG = ('0x' + c * 20 for c in ('11', '22', '33', '44'))
    for a, c in zip((REF, FR, UNIT, PROG), codes): rpc('anvil_setCode', a, c)
    def call(to, data, gas=10**7):
        r = rpc('eth_call', {'to': to, 'data': data, 'gas': hex(gas)}, 'latest')
        return r['result'][2:] if 'result' in r else None
    def mul(to, a, b):
        r = call(to, '0x99478cb0' + ''.join(map(w, a + b)))
        return None if r is None else [int(r[64 * i:64 * i + 64], 16) for i in range(5)]
    def unit(a, b):   # units/P521Field: which = 3 (Multiply), INF, memory RX..P521_END; OPA, OPB, RES at 0x18c0, 0x1960, 0x1a00
        mem = ['0' * 64] * 115
        mem[100:105], mem[105:110] = map(w, a), map(w, b)
        r = call(UNIT, '0x' + w(3) + w(0) + ''.join(mem))
        return [int(r[2 * 0x1a00 + 64 * i:2 * 0x1a00 + 64 * i + 64], 16) for i in range(5)]
    z = [M, 1, 2, 2, M4]; x = val(z); t = (x**3 - 3 * x + B) % P; y = pow(t, (P + 1) // 4, P)
    print('z limbs within masks:', all(v <= M for v in z[:4]) and z[4] <= M4, '| (x, y) on the curve:', y * y % P == t, '| y =', hex(y))
    for to, name in ((REF, 'reference'), (FR, 'PR 1083')):
        sq = mul(to, z, z)
        print(name, ': z*z limbs', [hex(v) for v in sq], '= x^2 mod p:', val(sq) % P == x * x % P,
              '| z*z^2:', mul(to, z, sq) or 'revert', '| z^2*z:', mul(to, sq, z) or 'revert')
    sq = mul(REF, z, z); cu = unit(z, sq)
    print('upstream Multiply: z*z same limbs:', unit(z, z) == sq, '| z*z^2 = x^3 mod p:', val(cu) % P == pow(x, 3, P), 'carried:', carried(cu))
    c = unit(CARRIED, CARRIED)
    print('CARRIED*CARRIED: reference', mul(REF, CARRIED, CARRIED) or 'revert', '| upstream correct:', val(c) % P == val(CARRIED)**2 % P, 'carried:', carried(c))
    zc = [M, 1, 2, 1, M4]; sc = mul(REF, zc, zc); cc = mul(REF, zc, sc)
    print('control zc: limb 1 of zc^2 <= M:', sc[1] <= M, '| reference zc*zc^2 = zc^3 mod p:', val(cc) % P == pow(val(zc), 3, P), 'equal to upstream:', cc == unit(zc, sc))
    entry = bytes.fromhex(codes[3][2:]).find(bytes.fromhex('5b611960516119805161'))   # Multiply: mload OPB 0-4, then OPA 0-4
    for qy, label in ((y, 'Qy'), ((y + 1) % P, 'Qy + 1')):
        data = '0x' + ''.join(v.to_bytes(66, 'big').hex() for v in (x, qy, 1, 1)) + '00' * 64
        tr = rpc('debug_traceCall', {'to': PROG, 'data': data, 'gas': hex(60000)}, 'latest', {'disableMemory': True, 'disableStorage': True})['result']['structLogs']
        calls = []
        for i, e in enumerate(tr):
            if e['pc'] == entry and e['op'] == 'JUMPDEST':
                ld = [int(tr[j + 1]['stack'][-1], 16) for j in range(i, len(tr) - 1) if tr[j]['op'] == 'MLOAD'][:10]
                calls.append('z*z^2' if (ld[5:], ld[:5]) == (z, sq) else 'z*z' if ld[5:] == ld[:5] == z else 'y*y' if ld[:5] == ld[5:] and val(ld[:5]) == y else 'other')
        print('P521.hex with', label, ': Multiply calls', calls, '| STATICCALL to 0x05:', any(e['op'] == 'STATICCALL' and int(e['stack'][-2], 16) == 5 for e in tr))
finally:
    node.terminate(); node.wait()
```
