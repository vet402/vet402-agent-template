# vet402 Agent Template — check trust before you pay

A minimal, fail-closed x402 agent starter for hackathons: it looks a payee up
against [vet402](https://vet402.com)'s real-purchase verification record and
**refuses to pay without a clean ALLOW**. Fork it, add your agent logic, keep
the guard.

vet402 verifies the x402 economy by actually buying: real USDC purchases on
Base mainnet, every outcome published with tx hashes — failures with the same
weight as successes. Live numbers (each linked to the API that produces it):
<https://vet402.com/impact>.

## Quickstart (60 seconds)

```bash
git clone <your-fork> && cd vet402-agent-template
npm install
npx tsx index.ts          # runs in dry-run mode without any key: watch it fail CLOSED
```

Get a free API key at <https://vet402.com/signup> (3,000 keyed calls a month,
no card), then:

```bash
VOUCH_API_KEY=vouch_live_... npx tsx index.ts   # live verdicts
```

## What the template shows

1. **Payee trust lookup** — `getPayeeScore(payee)` against the real-purchase record
2. **SpendGuard** — per-tx cap + daily budget + trust verdict, fail-closed:
   no clean ALLOW → no payment, and lookup *failures* also deny (401 vs outage
   are distinguished, both fail closed for the right reason)
3. **Where the payment goes** — the x402 pay call is left as a commented,
   clearly-marked slot so the guard demonstrably runs *before* money moves

## Judging checklist (map your submission to prize criteria)

- [ ] **Working demo**: `npx tsx index.ts` runs end-to-end; record a 30s clip of a DENY and an ALLOW
- [ ] **Real data**: every verdict traces to public receipts — link the payee's page `vet402.com/observatory` in your README
- [ ] **Fail-closed safety**: show the dry-run (no key) refusing to pay — safety without configuration
- [ ] **On-chain evidence**: settled receipts carry Base mainnet tx hashes; judges can open them on Basescan
- [ ] **Reproducibility**: judges can re-probe any endpoint themselves — `vet402.com/playground` or the open-source CLI

## 3-minute demo script

1. (0:00) `npx tsx index.ts` with no key — narrate the DENY: "no verdict, no payment"
2. (0:40) Add the key, run again — ALLOW path, show the score payload
3. (1:20) Open `vet402.com/decisions` — "the same guard logic, run daily with real money; refusals and losses published alike"
4. (2:10) Open your payee's receipt page — tx hash → Basescan
5. (2:40) One sentence: what YOUR agent does with the money it now spends safely

## Ecosystem integrations

The same one-liner exists for [LangChain](https://github.com/vet402/vet402/tree/main/examples/langchain-tool),
[ElizaOS](https://github.com/vet402/vet402/tree/main/examples/elizaos-plugin),
[solana-agent-kit](https://github.com/vet402/vet402/tree/main/examples/solana-agent-kit-plugin),
MCP (Claude Desktop / Cursor), and [Python](https://github.com/vet402/vet402/tree/main/packages/python-sdk).

## License

MIT — see [LICENSE](./LICENSE). The verification layer itself is open source:
<https://github.com/vet402/vet402>.
