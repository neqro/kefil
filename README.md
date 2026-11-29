# Kefil — On-chain Trust Network for Agent IDs

"Kefil" means *guarantor* in Turkish. Agent ID holders vouch for agents they trust and flag the ones that misbehave. Vouching puts your own reputation at stake: if an agent you vouched for is flagged by 5 holders, your score drops too. Any dApp on BNB Chain can read the score in one call.

Built for the Binance Wallet × BNB Chain **Agent ID Hackathon**.

- **Live app:** https://neqro.github.io/kefil/
- **Demo video (60s):** https://neqro.github.io/kefil/demo.mp4
- **Contract (BNB Smart Chain, verified):** [`0xD9B175526469D1cD0094F25B65482b580514c215`](https://bscscan.com/address/0xD9B175526469D1cD0094F25B65482b580514c215#code)

## How Agent ID is used
- **Access control:** only Agent ID holders (`balanceOf > 0` on `0x60b9262456de011f7d15a54cdd8c48baaa8b022f`) can vouch, flag or be scored.
- **Identity:** the trust score is bound to the Agent ID holder; if the ID is gone, the score is 0 and its vouches stop counting.
- **Composability:** `isTrusted(address, minScore)` lets other dApps gate airdrops, payments or agent-to-agent jobs.

## Score
`score = 10 × valid vouches − 10 × flags − 15 × vouches given to risky agents`
An agent with ≥ 5 flags is *risky*; its own vouches stop counting.

## Contract
- `vouch(target, note)` / `revokeVouch(target)` — max 20 active vouches per agent
- `flag(target, reason)` / `revokeFlag(target)`
- `trustScore`, `isTrusted`, `profile`, `vouchersOf`, `vouchedBy`, `isRisky`

## Permissions & safety
No owner, no admin, no upgrade, no pause, no token, no fees, no funds held. The contract cannot move any user asset. Every action is a normal transaction the user confirms in their own wallet. No QR login, no seed phrases or keys collected.

## Security review
The contract was scanned with the [FYEO Security Scanner](https://fyeo.io/scanner) (full audit, commit `60d653e`): **0 critical, 2 high, 6 medium, 6 low, 1 info**. No finding puts funds at risk, since Kefil holds none. The deployed v1 contract has no admin or upgrade path, so it stays as is; fixes live in [`contracts/KefilV2.sol`](contracts/KefilV2.sol) (not deployed) and in the app.

**Fixed**
- **Gate bypass (F06):** v1 `isTrusted(a, 0)` returns `true` for an address with no Agent ID. v2 requires `balanceOf > 0`. *On v1, integrators should use `minScore >= 1`.*
- **Unbounded incoming vouches (F01/F03):** v2 caps incoming vouches at `MAX_VOUCHES_IN = 100`, so the trust-score read stays bounded (~0.83M gas at the cap in tests).
- **Constructor zero address (F11):** v2 rejects it.
- **App supply chain (F12):** ethers 6.13.4 is now served from the repo (checked against the npm tarball's sha512) instead of a CDN.
- **Test mock (F15):** `MockAgentID` moved from `contracts/` to `test/`; solc pinned to 0.8.24.

**Known limitations (by design, open for v2+)**
- **Sybil rings (F02/F13):** several Agent IDs held by one party can vouch for each other. Agent IDs being non-transferable raises the cost, but doesn't remove it.
- **Flag griefing (F07/F08/F10/F14):** 5 holders can mark an agent risky, and only the flaggers can undo it. Candidate fixes: flag expiry, a threshold relative to vouches, and ignoring flags from risky or former holders (F04/F05).
- **Escaping the bad-vouch penalty (F09):** revoking a vouch after the target turns risky removes the −15. A penalty history would close this.

## Integrate
```solidity
interface IKefil { function isTrusted(address a, int256 minScore) external view returns (bool); }
require(IKefil(KEFIL).isTrusted(msg.sender, 30), "need 3+ trusted vouches"); // always use minScore >= 1
```

## Dev
`npm i && node test.mjs` compiles v1 and v2 with solc 0.8.24 and runs the tests on a local chain.
The mainnet deployment was compiled with solc 0.8.24, optimizer off, EVM cancun (as verified on BscScan).

License: MIT
