# Vexaro

**Vexaro** is a VEX token staking platform on **BNB Smart Chain**: token sale rounds, staking pools, licenses and a
partner network, all run by on-chain contracts whose source code is public and verified on BscScan.

[Website](https://www.vexaro.finance) · [Contracts](https://github.com/Vexaro-Group/vexaro-contracts) ·
[Telegram bot](https://t.me/vexaro_app) · [support@vexaro.finance](mailto:support@vexaro.finance)

---

## Repositories

| Repository | What it is |
|---|---|
| [vexaro-contracts](https://github.com/Vexaro-Group/vexaro-contracts) | The production Solidity contracts with their test suite (no deployment scripts), the mainnet deployment record (`deployments/bsc.json`), storage layouts and the upgrade manifest (`.openzeppelin/bsc.json`), and the audit pack (`docs/AUDIT.md`) |

## Contracts on BNB Smart Chain (chain id 56)

All contracts and every current proxy implementation are verified on BscScan, and `contracts/` in
[vexaro-contracts](https://github.com/Vexaro-Group/vexaro-contracts) compiles to the code that runs on-chain.

| Contract | Address |
|---|---|
| VEX token | [`0x1Ad467Fe33418fC873ad424eA5f954B7a1E5D550`](https://bscscan.com/address/0x1Ad467Fe33418fC873ad424eA5f954B7a1E5D550#code) |
| TokenSale | [`0x18019c1359D7b074F5Fb62570Ef8aa430E7460F1`](https://bscscan.com/address/0x18019c1359D7b074F5Fb62570Ef8aa430E7460F1#code) |
| Staking | [`0x259E7e4931662883D62fD867D4c5f035c5270E00`](https://bscscan.com/address/0x259E7e4931662883D62fD867D4c5f035c5270E00#code) |
| Rewards | [`0xA8353e89b8E10a7660bf715E5D60d8f0A8eD61F2`](https://bscscan.com/address/0xA8353e89b8E10a7660bf715E5D60d8f0A8eD61F2#code) |
| Network | [`0xB7dE8436F882989D068DE051eb6fD18B50106fCE`](https://bscscan.com/address/0xB7dE8436F882989D068DE051eb6fD18B50106fCE#code) |
| License | [`0xf5CE0C20316CD49b5dd6264255018a10F813EAf0`](https://bscscan.com/address/0xf5CE0C20316CD49b5dd6264255018a10F813EAf0#code) |
| LicenseSale | [`0xb15f6fFE89865b6e408c6cA8b5B5Dc3DF41631a4`](https://bscscan.com/address/0xb15f6fFE89865b6e408c6cA8b5B5Dc3DF41631a4#code) |
| Jump | [`0x917F801954Be1DB991f2f2c3Bc2641FCa2e5c2d4`](https://bscscan.com/address/0x917F801954Be1DB991f2f2c3Bc2641FCa2e5c2d4#code) |
| Treasury | [`0x9Ad9728931De68a439bf4a3E55B72a59436dFaF8`](https://bscscan.com/address/0x9Ad9728931De68a439bf4a3E55B72a59436dFaF8#code) |
| PriceFeed | [`0x92aEb630248881aAE2eD02381457735af3c79C10`](https://bscscan.com/address/0x92aEb630248881aAE2eD02381457735af3c79C10#code) |

## Governance

- **No single key controls the contracts.** The deployer renounced its admin roles on every contract after the
  hand-over; the transaction hashes are in `deployments/bsc.json`.
- **Admin changes are time-locked.** The admin role of every contract is held by a
  [TimelockController](https://bscscan.com/address/0xFA36924c08C87D825F887aD24bE972dE591FeD69#code) with a
  **24-hour delay**, so every upgrade or parameter change is public on-chain a day before it takes effect.
- **Multisig.** Only the [Safe](https://app.safe.global/home?safe=bnb:0x0c9840c7714DF9A0D97080701c834e90b8D29170)
  `0x0c9840c7714DF9A0D97080701c834e90b8D29170` (2 of 3 signatures) can propose and execute through the timelock. It
  also runs day-to-day operations, such as funding sale rounds and the rewards vault, which are not time-locked.
- **Token fee cap.** The VEX transfer fee can never exceed 1 %: `MAX_FEE_BPS = 100` is a constant in the token.

## Security

Found a vulnerability? Please report it privately to **admin@vexaro.finance** and do not open a public issue.
