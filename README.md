<div align="center">

# sp0oby

blood, solidity, uniswap v4 hooks, and autonomous agents.

</div>

right now: web3 tooling for the blood language, woolfi (a uniswap v4 hook and spread market on robinhood chain), and squiggle sim studio, a crew of claude agents that ships a doodle short a day. older intent and erc-4626 vault work is further down. everything here is public.

---

### stack

<div align="center">

![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Foundry](https://img.shields.io/badge/Foundry-FF6B35?style=flat-square&logo=ethereum&logoColor=white)
![Hardhat](https://img.shields.io/badge/Hardhat-FFF100?style=flat-square&logo=ethereum&logoColor=black)
![Uniswap v4](https://img.shields.io/badge/Uniswap%20v4-FF007A?style=flat-square&logo=uniswap&logoColor=white)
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
![WebAssembly](https://img.shields.io/badge/WebAssembly-654FF0?style=flat-square&logo=webassembly&logoColor=white)
![Blood](https://img.shields.io/badge/Blood-8A0303?style=flat-square)

</div>

standards i actually use: `ERC-20`, `ERC-721`, `ERC-1155`, `ERC-4626`, `ERC-4337`, `EIP-712`, `ERC-1271`, `ERC-20 Votes`, `UUPS Proxies`, `Uniswap v4 Hooks`, `EIP-6963`

---

### stuff i'm building

<table>
<tr>
<td width="50%" valign="top">

#### [BLOOD3](https://github.com/sp0oby/BLOOD3)
web3, but blood. typed contracts from an abi, browser wallets, batched reads, and every tx rehearsed against the chain before the wallet opens.

`blood` `wasm` `eip-6963`

</td>
<td width="50%" valign="top">

#### [BLOODLIPS](https://github.com/sp0oby/BLOODLIPS)
hashlips, but in blood. layered pngs in, nft collection out: images, erc-721 metadata, a rarity table and a provenance hash.

`blood` `nft` `generative-art`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [BLOODMINT](https://github.com/sp0oby/BLOODMINT)
an nft mint page you fork and make yours. the whole page is written in blood and compiles to a 280 kb wasm file. no html, css, js or npm.

`blood` `nft` `mint-page`

</td>
<td width="50%" valign="top">

#### [woolfi](https://github.com/sp0oby/woolfi)
a uniswap v4 hook that turns a pool into a continuously-rebalancing pair-trade vehicle. every swap is priced against oracle fair value, so you trade the spread.

`uniswap-v4` `hooks` `solidity`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### [urufu-labs/woolfi](https://github.com/urufu-labs/woolfi)
woolfi's home at urufu labs: a market for the spread on robinhood chain. the v4 hook plus an 18-pool market of stock tokens, weth and usdg. pre-launch, unaudited.

`robinhood-chain` `defi` `urufu-labs`

</td>
<td width="50%" valign="top">

#### [squiggle-sim-studio](https://github.com/sp0oby/squiggle-sim-studio)
the ai studio behind [squiggle sim](https://www.youtube.com/@SquiggleSim). one doodle "what if...?" short a day, made, checked and posted by a team of claude agents.

`ai-agents` `python` `youtube`

</td>
</tr>
</table>

---

### earlier work

- [intent-layer-protocol](https://github.com/sp0oby/intent-layer-protocol): cross-chain p2p swaps. sign once on eth, anyone can fill it on base (or vice versa). atomic settlement, no bridges.
- [intent-auction](https://github.com/sp0oby/intent-auction): solver marketplace. solvers bid onchain for signed intents, atomic settlement, no griefing. live on sepolia: [try it](https://intent-auction.vercel.app).
- [intent-escrow](https://github.com/sp0oby/intent-escrow): escrow that releases off an off-chain signature. erc-1271 friendly so smart wallets work too. live on sepolia: [try it](https://intent-escrow.vercel.app).
- [cadence-vaults](https://github.com/sp0oby/cadence-vaults): erc-4626 yield vaults with pluggable strategies and 4337 session keys for gasless recurring deposits. live on sepolia.
- [stakehold](https://github.com/sp0oby/stakehold): real-estate co-ownership where the cap table actually moves when co-owners contribute work. live on sepolia: [try it](https://stakehold.vercel.app).
- [receivable-factoring](https://github.com/sp0oby/receivable-factoring-smart-contracts): invoice factoring on-chain. erc-4626 vault, receivable NFTs, utilization-based pricing, optional chainlink settlement.
- [zkShare](https://github.com/sp0oby/zkShare): privacy api for AI agents. encrypt the source, expose only verifiable yes/no answers. ships as an mcp server.
- [dyor-cli](https://github.com/sp0oby/dyor-cli): pulls from defillama, coingecko, dune, explorers, and builds a reproducible diligence doc.

---

### top languages

`TypeScript` · `Solidity` · `Blood` · `JavaScript` · `Python` · `HTML`
