<p align="center">
  <img src="https://raw.githubusercontent.com/ophis-fi/ophis/main/apps/frontend/apps/cowswap-frontend/public/ophis-logo-full.svg" alt="Ophis" width="240"/>
</p>

<h1 align="center">Ophis</h1>

<p align="center">
  <b>Intent-based DEX aggregation. MEV-protected, batch-settled swaps with natural-language trading.</b>
</p>

<p align="center">
  <a href="https://ophis.fi"><b>App</b></a> ·
  <a href="https://docs.ophis.fi"><b>Docs</b></a> ·
  <a href="https://explorer.ophis.fi"><b>Explorer</b></a> ·
  <a href="https://github.com/ophis-fi/ophis"><b>Source</b></a> ·
  <a href="https://github.com/ophis-fi/ophis/blob/main/SECURITY.md"><b>Security</b></a>
</p>

---

## What Ophis is

A self-hosted [CoW Protocol](https://cow.fi) stack — orderbook, autopilot, driver, baseline solver — running under Ophis-controlled settlement contracts, fronted by a rebranded CoW Swap UI with a natural-language intent layer.

Orders are **gasless**, **MEV-protected**, **batch-settled limit orders**. Users pay a fee only on **price improvement** (CIP-75 `priceImprovementBps`, capped by `maxVolumeBps`).

## Where it runs

| Chain | Chain ID | Status |
|---|---|---|
| Optimism | 10 | **Live** — settlement, solver, partner fee |
| HyperEVM | 999 | Contracts deployed; stack paused |
| MegaETH | 4326 | Contracts deployed; stack paused |

Cross-chain destinations (Solana, Bitcoin) are surfaced via [NEAR Intents](https://near.org/intents).

## For partners + agents

- **SDK:** [`@ophis/sdk`](https://github.com/ophis-fi/ophis/tree/main/packages/sdk) — partner-fee config, supported-chain registry, agent-safety helpers.
- **Intent API:** `POST https://ophis.fi/api/intent` — natural-language → order parameters (chain, sell/buy token, amount, slippage).
- **Rebates:** [`rebates.ophis.fi`](https://rebates.ophis.fi) — volume-tier + fee-rebate lookup.

## Security

Anything that could affect user funds, solver budget, or partner-fee accrual goes through the disclosure channel in [`SECURITY.md`](https://github.com/ophis-fi/ophis/blob/main/SECURITY.md) — not public issues.

