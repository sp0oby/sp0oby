<div align="center">

# sp0oby

solidity, dapps, zk, and autonomous agents.

</div>

mostly heads-down on intent-based protocols, erc-4626 vaults, and a few DAO experiments. everything here is open source.

---

### stack

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Foundry](https://img.shields.io/badge/Foundry-FF6B35?style=flat-square&logo=ethereum&logoColor=white)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=flat-square&logo=ethereum&logoColor=black)
![OpenZeppelin](https://img.shields.io/badge/OpenZeppelin-4E5EE4?style=flat-square&logo=openzeppelin&logoColor=white)
![The Graph](https://img.shields.io/badge/The%20Graph-6F4CFF?style=flat-square&logo=thegraph&logoColor=white)
![Chainlink](https://img.shields.io/badge/Chainlink-375BD2?style=flat-square&logo=chainlink&logoColor=white)
![IPFS](https://img.shields.io/badge/IPFS-65C2CB?style=flat-square&logo=ipfs&logoColor=white)

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![wagmi](https://img.shields.io/badge/wagmi-1C1B1B?style=flat-square&logo=ethereum&logoColor=white)
![viem](https://img.shields.io/badge/viem-FFD22F?style=flat-square&logo=ethereum&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![WalletConnect](https://img.shields.io/badge/WalletConnect-3B99FC?style=flat-square&logo=walletconnect&logoColor=white)

standards i actually use: `ERC-20`, `ERC-721`, `ERC-1155`, `ERC-4626`, `ERC-4337`, `EIP-712`, `ERC-1271`, `ERC-20 Votes`, `UUPS Proxies`

---

### stuff i'm building

<table>
<tr>
<td width="50%" valign="top">

#### [intent-layer-protocol](https://github.com/sp0oby/intent-layer-protocol)
cross-chain p2p swaps. sign once on eth, anyone can fill it on base (or vice versa). atomic settlement, no bridges.

`solidity` `cross-chain` `intents`

</td>
<td width="50%" valign="top">

#### [intent-auction](https://github.com/sp0oby/intent-auction)
solver marketplace. sealed-bid auctions on signed intents, atomic settlement, no griefing. live on sepolia.

`foundry` `eip-712` `wagmi`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [cadence-vaults](https://github.com/sp0oby/cadence-vaults)
erc-4626 yield vaults with pluggable strategies. session keys via 4337 so users don't sign every harvest. ships with a subgraph.

`erc-4626` `account-abstraction` `the-graph`

</td>
<td width="50%" valign="top">

#### [stakehold](https://github.com/sp0oby/stakehold)
real-estate co-ownership where the cap table actually moves when co-owners contribute work. uups + erc-20 votes for governance.

`dao` `rwa` `governance`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [intent-escrow](https://github.com/sp0oby/intent-escrow)
escrow that releases off an off-chain signature. beneficiary signs, anyone can submit. erc-1271 friendly so smart wallets work too.

`escrow` `erc-1271` `eip-712`

</td>
<td width="50%" valign="top">

#### [receivable-factoring](https://github.com/sp0oby/receivable-factoring-smart-contracts)
invoice factoring on-chain. erc-4626 vault, receivable NFTs, utilization-based pricing, optional chainlink settlement.

`chainlink` `erc-4626` `rwa`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [zkShare](https://github.com/sp0oby/zkShare)
privacy api for AI agents. encrypt the source, expose only verifiable yes/no answers. agents get the truth without seeing the data.

`zk` `ai-agents` `privacy`

</td>
<td width="50%" valign="top">

#### [dyor-cli](https://github.com/sp0oby/dyor-cli)
pulls from defillama, coingecko, dune, explorers, and builds a reproducible diligence doc. markdown + json, optional pdf.

`cli` `analytics`

</td>
</tr>
</table>

---

### stats

<div align="center">

![GitHub stats](https://github-readme-stats.vercel.app/api?username=sp0oby&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true)
![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=sp0oby&layout=compact&theme=tokyonight&hide_border=true&langs_count=8)

</div>
