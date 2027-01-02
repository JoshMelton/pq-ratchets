# The keccak4y-round-evm reference is not a plain Keccak round: it runs on complemented lanes

**Claim.** The enrolled `keccak4y-round-evm` reference is described as a
"1-round 4-way parallel Keccak-f[1600] (theta + rho + pi + chi + iota)
operating on 25 256-bit words packing four independent 64-bit Keccak lanes
per word plus a 256-bit round constant". Read as plain lanes in and plain
lanes out, that is false. The reference is one round body lifted from
upstream's `keccak4y`, which holds five lanes of the state complemented
between rounds. Upstream complements those lanes before the first round and
after the last. The reference omits both masks, and neither its header nor
the target description mentions the representation.

With the zero state and round constant 1 in each sublane, a plain FIPS 202
round returns lane 0 = 1 and every other lane 0. The reference returns
`2^64 - 1` in lanes 6, 8, 9, 12, 13, 17 and 20. Complementing lanes
0, 9, 13, 18 and 24 on the way in and on the way out makes the reference
match the plain round on every lane, in the zero case and in 200 random
trials of four states each (18,400 of 20,000 plain sublanes mismatch,
0 complemented mismatches). Composing the reference 24 times on plain lanes
does not give Keccak-f[1600] of the zero state; composing it with the mask
applied at each call does.

## Where the mask lives upstream

`src/keccak/geas/lib/Keccak4y.eas` at the pinned commit says it directly:
five lanes `(x, y)` of the state are complemented between rounds, one per
plane, `(0, 0)`, `(4, 1)`, `(3, 2)`, `(3, 3)`, `(4, 4)`, and "the routine
complements them before the first round and after the last". As lane indices
`x + 5y` those are 0, 9, 13, 18 and 24. The reason is chi: a lane
`b ^ (~b' & b'')` needs no `not` when `b'` is held complemented, and the
row then hands one of its lanes on complemented.

The Yul lift the target pins, `src/keccak/yul/lib/Keccak4y.yul`, does the
same. Lines 8 to 18 complement the words at offsets 0, 288, 416 and 576
(lanes 0, 9, 13, 18) and load lane 24 complemented into a stack variable.
Lines 251 to 259 store lane 24 back complemented and complement lanes
0, 9, 13 and 18 again. The 24 round bodies in between, whose first round
the reference reproduces, assume that representation throughout. Theta
sums and rotations are complement-compatible, which is why the body works
unchanged; chi is where the representation is load-bearing, and its
expressions in the reference (for example `xor(v84, or(v91, v98))` in row 0)
are the complemented-lane form, not `b ^ (~b' & b'')` on plain lanes.

## Results

All four sublanes carry the same state; the round constant word carries
the same 64-bit constant in each sublane. Lane `i` is word `i`, sublane 0.

Zero state, round constant 1:

| Lane | FIPS 202 round | Reference, plain | Reference, masked in and out |
| ---: | ---: | ---: | ---: |
| 0 | 1 | 1 | 1 |
| 6, 8, 9, 12, 13, 17, 20 | 0 | `2^64 - 1` | 0 |
| all others | 0 | 0 | 0 |

Random states and round constants, 200 trials, four states per trial:
18,400 of 20,000 sublanes differ from the plain round; with lanes
0, 9, 13, 18 and 24 complemented before and after each call, 0 differ.

24 compositions on the zero state with the FIPS 202 round constants:
plain composition ends with lane 0 `0x0664afa2b5669280` and all 25 lanes
wrong; masked composition ends with lane 0 `0xf1258f7940e1dde7`, the
Keccak-f[1600] zero-state lane 0, and every lane right.

## Reproduce

`python3 repro.py baselines/keccak4y-round-evm/Reference.sol solc anvil`
with solc 0.8.37+commit.f401782d and Foundry 1.7.1. The script builds the
reference, installs it on a local Anvil node, and prints the zero-state
table plus the random mismatch counts. `Reference.sol` is the enrolled
source for `reference.hex` sha256
`a4a675ee6da453c76c53fd7efef4c00c7ef68ae6c231c98ffe10875e0a1f997f`.

### repro.py

```python
"""Usage: python3 repro.py Reference.sol [solc] [anvil]
Compares the enrolled keccak4y-round-evm reference with a plain FIPS 202
round, plain lanes against upstream's complemented-lane representation
(lanes 0, 9, 13, 18, 24 complemented, Keccak4y.eas at 1329b29e)."""
import json, random, subprocess, sys, time, urllib.request
path, solc, anvil = (sys.argv[1:] + ['solc', 'anvil'][len(sys.argv) - 2:])[:3]
M64 = (1 << 64) - 1
RHO = [[0,36,3,41,18],[1,44,10,45,2],[62,6,43,15,61],[28,55,25,21,56],[27,20,39,8,14]]
S = {0, 9, 13, 18, 24}
def rol(v, n):
    return ((v << n) | (v >> (64 - n))) & M64 if n else v
def spec_round(a, rc):
    c = [a[x] ^ a[x+5] ^ a[x+10] ^ a[x+15] ^ a[x+20] for x in range(5)]
    d = [c[(x-1) % 5] ^ rol(c[(x+1) % 5], 1) for x in range(5)]
    a = [a[x+5*y] ^ d[x] for y in range(5) for x in range(5)]
    b = [0] * 25
    for y in range(5):
        for x in range(5):
            b[y + 5 * ((2*x + 3*y) % 5)] = rol(a[x+5*y], RHO[x][y])
    a = [b[x+5*y] ^ ((~b[(x+1) % 5 + 5*y]) & M64 & b[(x+2) % 5 + 5*y])
         for y in range(5) for x in range(5)]
    a[0] ^= rc
    return a
out = subprocess.run([solc, '--evm-version', 'prague', '--optimize', '--optimize-runs', '200',
                      '--metadata-hash', 'none', '--no-cbor-metadata', '--bin-runtime', path],
                     capture_output=True, text=True, check=True)
code = '0x' + out.stdout.strip().split('\n')[-1]
node = subprocess.Popen([anvil, '--port', '18545', '--hardfork', 'prague', '--silent'])
def rpc(method, *params):
    req = urllib.request.Request('http://127.0.0.1:18545',
        json.dumps(dict(jsonrpc='2.0', id=1, method=method, params=params)).encode(),
        {'Content-Type': 'application/json'})
    r = json.load(urllib.request.build_opener(urllib.request.ProxyHandler({})).open(req))
    assert 'error' not in r, r
    return r['result']
try:
    for _ in range(50):
        try:
            rpc('eth_chainId'); break
        except OSError:
            time.sleep(.1)
    REF = '0x' + '11' * 20
    rpc('anvil_setCode', REF, code)
    def call(states, rcs, complement):
        words = []
        for i in range(25):
            w = 0
            for k in range(4):
                w |= (states[k][i] ^ (M64 if complement and i in S else 0)) << (64 * k)
            words.append(w)
        rcword = sum(rcs[k] << (64 * k) for k in range(4))
        data = '0x97b8d45d' + ''.join('%064x' % w for w in words) + '%064x' % rcword
        raw = bytes.fromhex(rpc('eth_call', {'to': REF, 'data': data}, 'latest')[2:])
        res = [[0] * 25 for _ in range(4)]
        for i in range(25):
            w = int.from_bytes(raw[32*i:32*i+32], 'big')
            for k in range(4):
                res[k][i] = ((w >> (64 * k)) & M64) ^ (M64 if complement and i in S else 0)
        return res
    states = [[0] * 25 for _ in range(4)]
    exp = spec_round(states[0], 1)
    plain = call(states, [1] * 4, False)[0]
    comp = call(states, [1] * 4, True)[0]
    print('zero state, rc=1: plain mismatched lanes',
          [i for i in range(25) if plain[i] != exp[i]],
          'complemented mismatched lanes',
          [i for i in range(25) if comp[i] != exp[i]])
    random.seed(20270102)
    plain_mm = comp_mm = total = 0
    for _ in range(200):
        states = [[random.getrandbits(64) for _ in range(25)] for _ in range(4)]
        rcs = [random.getrandbits(64) for _ in range(4)]
        exp = [spec_round(states[k], rcs[k]) for k in range(4)]
        plain = call(states, rcs, False)
        comp = call(states, rcs, True)
        for k in range(4):
            for i in range(25):
                total += 1
                plain_mm += plain[k][i] != exp[k][i]
                comp_mm += comp[k][i] != exp[k][i]
    print('random sublanes', total, 'plain mismatches', plain_mm,
          'complemented mismatches', comp_mm)
finally:
    node.terminate()
```

## What this does and does not mean

- Upstream's `keccak4y` is correct. It complements the five lanes before
  the first round and after the last, and this note reports no flaw in it
  or in the ML-DSA-65 verifier that uses it.
- The gas figures and equivalence proofs of the credited rungs stand for
  the enrolled reference. The 2,025-gas frontier (PR 1080) is a faster
  complemented-lane round, which is exactly what upstream's loop needs.
- What is wrong is the stated interface. A rung taken as a plain
  Keccak round, composed 24 times or dropped into a SHAKE implementation
  that holds plain lanes, computes a different function. It is only a
  drop-in for the round body inside upstream's masked loop.
- The fix is documentation, not a new reference: state in the target
  description and the reference header that lanes 0, 9, 13, 18 and 24 are
  held complemented on entry and exit, as upstream's header does. Changing
  the reference to plain lanes would change `reference_hash` and need a
  new ratchet configuration, and would make rungs slower to merge upstream,
  where the mask is already applied once per permutation.
