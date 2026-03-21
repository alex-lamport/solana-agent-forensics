# λ Forensics — Solana Agent Forensics

> On-chain truth, no spin.

A public forensic tool to analyze AI agents registered in the Solana Agent Registry ([ERC-8004](https://8004.qnt.sh) standard by [QuantuLabs / Quantu AI](https://quantulabs.ai)). Zero API keys required.

🔍 **Live tool:** [alex-lamport.github.io/solana-agent-forensics](https://alex-lamport.github.io/solana-agent-forensics)

---

## How to use

1. Paste any Solana wallet address in the search field
2. Select a time period (7 days, 30, 90, 1 year, All time, or Custom)
3. Click **Analyze**
4. Read the forensic report

Optionally expand **Advanced Options** to enter a [Helius](https://helius.dev) API key for faster throughput.

---

## What it analyzes

### Agent Identity
- Name and status (Active / Inactive / Dormant)
- First on-chain activity date
- ERC-8004 Registry registration date (if registered)
- Current SOL balance

### ERC-8004 Registry Status
- **ERC-8004 REGISTERED** — agent found in Registry with passport
- **AGENT WALLET MATCH** — operational wallet of a registered agent
- **NOT IN REGISTRY** — active wallet with no ERC-8004 passport

### Declared vs Real Capabilities

The most important panel. It compares:

- **Formal Passport (scored)** — `skills[]`, `domains[]`, MCP/A2A endpoints declared in the ERC-8004 JSON file on IPFS. These enter the score.
- **Found On-Chain** — programs actually used in transactions
- **Text description (not scored)** — the text description in the passport does NOT enter the score calculation. Display only.

Symbols:
- ✅ **Matched** — declared AND found on-chain
- ⚠️ **Undeclared** — used on-chain but not declared in passport
- ❌ **Not Found** — declared but not found on-chain

### Protocol Interaction Map

Top 12 Solana programs used by the agent, ranked by call count. Click any name to open on Solscan. Copy icon to clipboard the program address.

### Behavioral Analysis

**Behavioral states:**

| State | Badge | Condition | Meaning |
|---|---|---|---|
| High Frequency | ⚡ Red | >50 tx/day | Extremely active bot |
| Cron Agent | ⏰ Orange | CV < 0.5 | Scheduled, regular intervals |
| Reactive Agent | ⚡ Green | CV ≥ 0.5 | Irregular, event-driven |
| Dormant | 💤 Grey | <0.5 tx/day | Inactive or paused |

**CV (Coefficient of Variation)** — measures the regularity of intervals between transactions. Low CV = cron-scheduled. High CV = reactive/event-driven.

**Hourly Heatmap** — hourly distribution of transactions (UTC). Visually reveals if the agent is a cron job (uniform bars) or reactive (random spikes). Select a specific day from the dropdown.

### Reputation Score (0–100)

Composite score calculated by the tool across 4 factors:

| Factor | Weight | What it measures |
|---|---|---|
| Declaration Accuracy | 35% | Formal passport vs on-chain coherence |
| Reliability | 30% | Transaction success rate |
| Consistency | 20% | Behavioral regularity |
| Community Trust | 15% | Total activity volume |

**Declaration Accuracy labels:**
- **VERIFIED** (100%) — declared skills match on-chain protocol usage
- **PARTIAL** (40%) — has MCP/A2A endpoints but no formal skill taxonomy
- **MISMATCH** (10%) — declared skills don't match real on-chain activity
- **EMPTY PASSPORT** (0%) — no skills/domains/endpoints in the JSON passport

⚠️ This score is independent from the 8004market score. 8004market measures reachability (does the agent respond to pings?). λ Forensics measures honesty (does it do what it claims?).

---

## Known discrepancies

**Tool score vs 8004market score** — different methodologies. An agent can score 100/100 on 8004market (responds to pings) and 0/100 on λ Forensics (empty passport, does something else).

**Tx count vs Solscan activities** — the tool counts signatures (transactions). Solscan counts events (each tx can generate 5–10 events). It is normal for Solscan to show higher numbers.

**NOT IN REGISTRY** — may mean the address entered is the agent's operational wallet, not the NFT owner. The tool automatically searches by owner, creator, and agentWallet.

**Two registration dates** — "First on-chain activity" is read from the Solana RPC. "Registry registered" is read from ERC-8004. They can differ if the agent was registered before operating.

---

## Tech stack

- **Single-file HTML** — no build tools, no frameworks, no dependencies to install
- **Vanilla JavaScript** — direct Solana JSON-RPC calls via `fetch()`
- **Chart.js 4.x** (CDN) — transaction timeline visualization
- **Solana Public RPC** — `solana.publicnode.com` (with fallback chain)
- **ERC-8004 Registry** — `8004-indexer-main.qnt.sh/v2/graphql` (via form-urlencoded to bypass CORS preflight)

---

## Deploy

```bash
git clone https://github.com/alex-lamport/solana-agent-forensics.git
cd solana-agent-forensics
# Open index.html directly or serve locally:
python3 -m http.server 8080
# Then open http://localhost:8080
```

For GitHub Pages: Settings → Pages → Source: main branch, / (root).

---

## Credits

- **[QuantuLabs / Quantu AI](https://quantulabs.ai)** — ERC-8004 Agent Registry standard
- **[ERC-8004 Registry](https://8004.qnt.sh)** — specification and docs
- Built by [@alex_lamports](https://twitter.com/alex_lamports)

---

## License

MIT
