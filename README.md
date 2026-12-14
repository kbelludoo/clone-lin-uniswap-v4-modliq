# clone-lin-uniswap-v4-modliq

Experimental **LIN** clone of Uniswap v4-core `Pool.modifyLiquidity` leftover
(uint64-scale three-region token demand + in-range `LiquidityMath.addDelta`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
  - `src/libraries/Pool.sol` sha256 `59c493035ad25d56f24a457e8b40d9d1e3784504b8ff13d171db1eb25c6f128e` blob `65a77a20344b700c200ea4d81e1dca050cc5a647` (BUSL-1.1)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_uniswap_v4_modliq.lin`](src/lin_uniswap_v4_modliq.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/uniswap_v4_modliq_c11.c`](test/oracles/uniswap_v4_modliq_c11.c)
- **Transpilable kernel:** [`test/oracles/uniswap_v4_modliq_kernel.c`](test/oracles/uniswap_v4_modliq_kernel.c)
- **Proofs (lin-open only):** `examples/uniswap_v4_modliq/` and `make uniswap-v4-modliq-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint128/int128/int24/uint160/Yul/CustomRevert/mapping. Not a production Uniswap v4 Pool.

Named goldens (uint64-scale leftover of `modifyLiquidity`):

| id | inputs | result |
|---|---|---|
| check(-8, 8) | leftover of checkTicks | **1** |
| check(8, -8) | leftover of TicksMisordered | **0** |
| region(0, -8, 8) | leftover of in-range [lo, hi) | **1** |
| region(-16, -8, 8) | leftover of below | **0** |
| region(16, -8, 8) | leftover of above | **2** |
| in-range mint a0,a1 | leftover of Q16 getAmount0/1Delta round-up | **31, 32** |
| in-range burn a0,a1 | leftover of round-down | **-30, -31** |
| below mint a0,a1 | leftover of full-range amount0 only | **63, 0** |
| above mint a0,a1 | leftover of full-range amount1 only | **0, 63** |
| liq in-range 1000+500 | leftover of addDelta | **1500** |
| liq below 1000+500 | leftover of no in-range write | **1000** |
| apply in-range mint | leftover of toBalanceDelta(31,32) | **2031648** |
| apply in-range burn | leftover of toBalanceDelta(-30,-31) | **4293066721** |
| WAD / I64MIN / misordered | leftover of uint128 / int128 | **ok=0** |

Tick, range, pool L and liquidityDelta are function arguments (Solidity uses storage).
Distinct from updateTick leftover, clearTick leftover, tickliq leftover, Position.update leftover, getFeeGrowthInside leftover, LiquidityMath.addDelta leftover as standalone, signedamt leftover as standalone, and BalanceDelta leftover.

## Reproduce proofs (in lin-open)

```
make uniswap-v4-modliq-proof
```

## Not claimed

uint128 / int128 / int24 / uint160 / Yul / CustomRevert / mapping.
LIN replacing Uniswap or the EVM. TVL or dollar savings. zk soundness.
updateTick leftover (cloned separately). clearTick leftover (cloned separately).
tickliq leftover (cloned separately). Position.update leftover (cloned separately).
LiquidityMath.addDelta leftover (cloned separately). signedamt leftover (cloned separately).
