# Solana Agent Forensics

Public forensic analysis tool for AI agents operating on the Solana blockchain. Inspect any wallet's on-chain behavior, protocol interactions, and registry status using the [ERC-8004 Agent Registry](https://8004.qnt.sh) standard by QuantuLabs / Quantu AI.

**Zero API keys required.** All data is fetched directly from Solana's public RPC. Optionally provide a [Helius](https://helius.dev) API key for faster, higher-throughput analysis.

> Live tool: [alex-lamport.github.io/solana-agent-forensics](https://alex-lamport.github.io/solana-agent-forensics)

---

## How to Use

1. Open the tool in any browser
2. Paste a Solana wallet address into the search field
3. Click **Analyze** (or press Enter)
4. Review the forensic report: identity, transaction timeline, protocol map, behavioral patterns, and reputation score

Optionally expand **Advanced Options** to enter a Helius API key for enhanced throughput (larger batches, lower latency).

---

## What It Analyzes

| Section | Description |
|---|---|
| **Agent Identity** | Registry metadata (name, collection, reputation) or on-chain owner program. Shows ERC-8004 registration status. |
| **Declared vs Real** | Compares capabilities declared in the Agent Registry against actual programs found on-chain. Flags mismatches. |
| **Transaction Timeline** | Chart.js line chart of daily transaction volume. Filter by All, Transfers, or Program Calls. |
| **Protocol Interaction Map** | Ranked bar chart of the top programs the agent interacts with (Jupiter, Raydium, Orca, Kamino, Marginfi, etc.). |
| **Behavioral Analysis** | Activity pattern, frequency, peak hours, transaction type breakdown, and hourly heatmap. |
| **Reputation Score** | Composite score (0–100) based on reliability, consistency, transparency, and community trust. |

---

## Behavioral States

The tool classifies each agent into one of four behavioral states:

| State | Badge | Condition | Meaning |
|---|---|---|---|
| **Cron Agent** | Orange | Gap CV < 0.5 | Transactions occur at regular intervals — likely a scheduled bot or automated strategy |
| **Reactive Agent** | Green | Gap CV >= 0.5, normal frequency | Irregular timing — responds to external events, market conditions, or user actions |
| **Dormant** | Grey | < 0.5 tx/day average | Very low activity — agent may be paused, deprecated, or awaiting triggers |
| **High Frequency** | Red | > 50 tx/day average | Extremely active — could be an MEV bot, arbitrage agent, or high-frequency trading system |

Gap CV (Coefficient of Variation) measures how regular the timing between transactions is. Low CV = scheduled. High CV = event-driven.

---

## Tech Stack

- **Single-file HTML** — no build tools, no frameworks, no dependencies to install
- **Vanilla JavaScript** — direct Solana JSON-RPC calls via `fetch()`
- **Chart.js 4.x** (CDN) — transaction timeline visualization
- **Solana Public RPC** — `api.mainnet-beta.solana.com`
- **ERC-8004 Registry** — `8004.qnt.sh/v2/graphql`

---

## Deploy to GitHub Pages

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Under **Source**, select **Deploy from a branch**
4. Choose `main` branch, `/ (root)` folder
5. Click **Save** — your site will be live at `https://<username>.github.io/solana-agent-forensics`

Or deploy manually:

```bash
git init
git add index.html README.md
git commit -m "Initial release: Solana Agent Forensics v1.0"
git branch -M main
git remote add origin https://github.com/<username>/solana-agent-forensics.git
git push -u origin main
```

Then enable GitHub Pages in the repository settings.

---

## Sister Tool

[Sail Money Forensics](https://alex-lamport.github.io/sail-forensics) — forensic analysis for Sail Money protocol

---

## Credits

- **[QuantuLabs / Quantu AI](https://quantulabs.ai)** — ERC-8004 Agent Registry standard
- **[ERC-8004 Registry Docs](https://8004.qnt.sh)** — Registry API and specification
- Built by [@alex_lamports](https://twitter.com/alex_lamports)

---

## License

MIT
