# <img src="https://raw.githubusercontent.com/ophis-fi/ophis/main/apps/frontend/apps/cowswap-frontend/public/ophis-lockup.svg" alt="Ophis" width="220">

Ophis is a decentralized exchange aggregator for stablecoins, tokenized stocks and other onchain assets. Get a quote in the swap app and trade from your wallet, or integrate Ophis into your own app or agent.

**[Open the swap app](https://swap.ophis.fi/)** · [Documentation](https://docs.ophis.fi/) · [Trade explorer](https://explorer.ophis.fi/) · [Service status](https://status.ophis.fi/)

## Trade on Ophis

- **EVM swaps.** Sign a limit order and let solvers compete to fill it. Ophis operates the orderbooks on Optimism, Robinhood Chain and Arc and uses CoW Protocol on other supported networks. [Network coverage](https://docs.ophis.fi/networks-assets)
- **Native Solana swaps.** Trade SOL and SPL tokens with a Solana wallet. The settlement program enforces the minimum you agreed to in the quote. [Solana guide](https://ophis.fi/swap/solana/)
- **Cross-chain transfers.** Move assets between networks using the routes available for your token and amount. NEAR Intents also connects the app to networks including Bitcoin and Solana. [Bridge and funding guide](https://docs.ophis.fi/networks-assets#externally-funded-swaps-through-near-intents)
- **Private swaps.** Trade from a RAILGUN shielded balance on Ethereum, Arbitrum One or BNB Chain. [Private wallet guide](https://docs.ophis.fi/privacy-pools)

Public batch auctions carry a base fee plus a capped share of any price improvement. Native Solana swaps, private swaps and bridges have their own pricing. [Fees by route](https://docs.ophis.fi/fees)

## Build with Ophis

| I want to… | Start here |
| --- | --- |
| Add swaps to an app | Embed the [swap widget](https://docs.ophis.fi/widget) or build wallet-signed EVM orders with the [TypeScript SDK](https://docs.ophis.fi/partners). |
| Connect an agent | Use the [hosted MCP server](https://docs.ophis.fi/ai-agents#connect-your-mcp-client) to quote and prepare EVM orders for wallet signing. The [Intent API](https://docs.ophis.fi/intent-api) turns a plain-language request into swap parameters. |
| Trade from a terminal | Run `npx @ophis/cli help` to explore quote, swap and bridge commands. [CLI guide](https://docs.ophis.fi/cli) |
| Integrate as a desk or platform | Explore integration options and partner terms at [Ophis for Business](https://business.ophis.fi/). |

The [Ophis monorepo](https://github.com/ophis-fi/ophis) contains the apps, solvers, contracts and SDK. Start with the [contributing guide](https://github.com/ophis-fi/ophis/blob/main/CONTRIBUTING.md) to work on the code. Report vulnerabilities privately through the [security policy](https://github.com/ophis-fi/ophis/blob/main/SECURITY.md#reporting-a-vulnerability).
