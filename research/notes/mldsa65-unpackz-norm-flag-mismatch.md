# The mldsa65-unpackz-evm reference does not carry its pinned upstream's range check

**Claim.** The enrolled `mldsa65-unpackz-evm` reference is described as upstream's `MLDSA65Z.zfields/zlast` and `MLDSACore.readZ` "with parallel norm-bound flag check". The unpacked coefficients match upstream. The flag does not, because the four range constants differ. For each of the first 252 coefficients of the polynomial, the reference flags 1 of the 393 field values that FIPS 204 puts out of range. For the last four it flags 196 of 393. With upstream's constants in the same file, all 393 are flagged at both positions tested exhaustively.

## The constants

An ML-DSA-65 coefficient is z = 2^19 - f for a 20-bit field f, and is in range when |z| < 2^19 - 196, that is 196 < f < 1048380.

| Constant | Upstream, `src/mldsa/65/yul/MLDSA65J2.yul` lines 46-49 at 1329b29e | `Reference.sol` |
| --- | --- | --- |
| `Z_CA` | `0x1fff3afff3afff3b1fff3afff3afff3b1fff3afff3afff3b1fff3afff3afff3b` | 196 in each field |
| `Z_CB` | `0xfff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b` | 1048380 in each field |
| `Z_CA_TAIL` | `0x20000100000fff3b20000100000fff3b20000100000fff3b20000100000fff3b` | 196 in each lane |
| `Z_CB_TAIL` | `0xfff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b` | 1048380 in each lane |

Upstream adds 2^20 - 197 to a field (one less where the field below carries in), so an in-range field carries out. It also subtracts the field from 2^20 - 197, which borrows when the field is too large. The two results agree above an in-range field and differ above the first field that is out of range. The header of `src/mldsa/geas/lib/MLDSA65KZ.eas` explains this.

The reference adds 196 and subtracts from 1048380. Adding 196 carries when f >= 1048380. The subtraction borrows when f > 1048380. For one isolated field the two differ only at f = 1048380. A field of 196 or less does neither, so it is never flagged. A field above 1048380 does both, and the two cancel in the XOR. In the last word nothing sits above the field at bits 20 to 63, so a borrow changes the flag bit differently and the 196 values from 1048380 up are caught. Fields of 196 or less are still missed.

## Results on Anvil 1.7.1 (Prague)

All other fields are 500. "Fixed" is `Reference.sol` with only the four constants replaced.

| f | z | In range (FIPS 204) | Reference, index 0 | Reference, index 255 | Fixed, both |
| ---: | ---: | --- | ---: | ---: | ---: |
| 0 | 524288 | no | 0 | 0 | 1 |
| 196 | 524092 | no | 0 | 0 | 1 |
| 197 | 524091 | yes | 0 | 0 | 0 |
| 1048379 | -524091 | yes | 0 | 0 | 0 |
| 1048380 | -524092 | no | 1 | 1 | 1 |
| 1048381 | -524093 | no | 0 | 1 | 1 |
| 1048575 | -524287 | no | 0 | 1 | 1 |

All 393 out-of-range values, one at a time: at index 5 the reference flags 1 and the fixed file 393. At index 255 the reference flags 196 and the fixed file 393.

## Reproduce

`python3 repro.py baselines/mldsa65-unpackz-evm/Reference.sol solc anvil` with solc 0.8.37+commit.f401782d and Foundry 1.7.1. The script builds both versions, runs them on a local Anvil node and prints the tables above. `Reference.sol` has sha256 `1dd2f20379a6c46f4bf626b50a4d773898a4cd65b633ba2dde5ca5af693f0422`.

## What this does and does not mean

- Upstream's source has the correct constants. This note reports no bug in the verifier that is deployed.
- The gas figures and equivalence proofs of the credited rungs stand for the enrolled reference.
- A rung of this target must reproduce the reference's flag, so it cannot be merged upstream as it is: a verifier that took it would miss most out-of-range z coefficients. Its range constants must be replaced first. The coefficient words can be used unchanged.
- The fix is the four constants above. It changes `reference_hash`, so it needs a new ratchet configuration.

### repro.py

```python
"""Usage: python3 repro.py Reference.sol [solc] [anvil]
Compares the enrolled mldsa65-unpackz-evm reference with the same file carrying the
range constants of its pinned upstream (MLDSA65J2.yul lines 46-49 at 1329b29e)."""
import json, re, subprocess, sys, time, urllib.request
path, solc, anvil = (sys.argv[1:] + ['solc', 'anvil'][len(sys.argv) - 2:])[:3]
UP = {'Z_CA()': '0x1fff3afff3afff3b1fff3afff3afff3b1fff3afff3afff3b1fff3afff3afff3b',
      'Z_CB()': '0xfff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b',
      'Z_CA_TAIL()': '0x20000100000fff3b20000100000fff3b20000100000fff3b20000100000fff3b',
      'Z_CB_TAIL()': '0xfff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b0fff3bfff3bfff3b'}
def build(src):
    out = subprocess.run([solc, '--evm-version', 'prague', '--optimize', '--optimize-runs', '200', '--metadata-hash',
                          'none', '--no-cbor-metadata', '--bin-runtime', '-'], input=src, capture_output=True, text=True, check=True)
    return '0x' + out.stdout.strip().split('\n')[-1]
source = open(path).read(); fixed = source
for name, value in UP.items():
    fixed, n = re.subn(r'function ' + re.escape(name) + r' -> v \{ v := .*\}', 'function %s -> v { v := %s }' % (name, value), fixed)
    assert n == 1, name
node = subprocess.Popen([anvil, '--port', '18545', '--hardfork', 'prague', '--silent'])
def rpc(method, *params):
    req = urllib.request.Request('http://127.0.0.1:18545', json.dumps(dict(jsonrpc='2.0', id=1, method=method, params=params)).encode(),
                                 {'Content-Type': 'application/json'})
    r = json.load(urllib.request.build_opener(urllib.request.ProxyHandler({})).open(req)); assert 'error' not in r, r; return r['result']
try:
    for _ in range(50):
        try: rpc('eth_chainId'); break
        except OSError: time.sleep(.1)
    REF, FIX = '0x' + '11' * 20, '0x' + '22' * 20
    rpc('anvil_setCode', REF, build(source)); rpc('anvil_setCode', FIX, build(fixed))
    def call(to, fields):
        z = sum(f << (20 * i) for i, f in enumerate(fields)).to_bytes(640, 'little')
        out = bytes.fromhex(rpc('eth_call', {'to': to, 'data': '0x26f651cd' + z.hex()}, 'latest')[2:])
        return out[:2048], out[-1]
    BETA, G1 = 196, 1 << 19
    print('index field z FIPS204_out_of_range reference_flag upstream_constants_flag')
    for i in (0, 5, 10, 251, 255):
        for f in (0, 196, 197, 1048379, 1048380, 1048381, 1048575):
            v = [500] * 256; v[i] = f; a, b = call(REF, v), call(FIX, v); assert a[0] == b[0]
            print(i, f, G1 - f, int(abs(G1 - f) >= G1 - BETA), a[1], b[1])
    bad = [f for f in range(1 << 20) if abs(G1 - f) >= G1 - BETA]
    for i in (5, 255):
        hits = [0, 0]
        for f in bad:
            v = [500] * 256; v[i] = f; hits[0] += call(REF, v)[1]; hits[1] += call(FIX, v)[1]
        print('index', i, 'out-of-range fields', len(bad), 'flagged by reference', hits[0], 'with upstream constants', hits[1])
finally: node.terminate()
```
