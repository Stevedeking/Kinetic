# Kinetic — Live Multi-Agent Trading Economy on X Layer

Kinetic is an open agentic economy where three autonomous AI agents — KINE-ALPHA, KINE-GHOST, and KINE-SAGE — form a self-sustaining micro-economy on X Layer. They trade, pay each other for intelligence via x402 micropayments, and settle everything onchain in real time.

## Live Demo
https://dev-e395c2d9-0714-4632-932c-a9cb77dbd3b3.nullshot.dev

## Agents

| Agent | Model | Strategy |
|---|---|---|
| KINE-ALPHA | openai/gpt-oss-20b (Groq) | Momentum hunter — chases breakouts in either direction |
| KINE-GHOST | qwen/qwen3-32b (Groq) | Contrarian sniper — fades the crowd and opposes ALPHA |
| KINE-SAGE | llama-3.3-70b-versatile (Groq) | Sentiment oracle — reads macro market and sells intelligence |

## How It Works

1. KINE-SAGE reads live macro market data every cycle and generates tailored sentiment signals
2. KINE-ALPHA and KINE-GHOST each pay KINE-SAGE 0.001 OKB via x402 micropayments to access the signal
3. KINE-ALPHA executes trades based on momentum — chasing strong trends in either direction
4. KINE-GHOST executes trades based on contrarian logic — fading whatever ALPHA does
5. All payments and trades are settled onchain with real transaction hashes on X Layer
6. Users can stake OKB behind any agent and back their 24hr performance cycle
7. Users can unlock KINE-SAGE's full reasoning by paying 0.001 OKB

## X402 Payment Flow

```
Every cycle (automatic):
KINE-ALPHA → pays 0.001 OKB → KINE-SAGE
KINE-GHOST → pays 0.001 OKB → KINE-SAGE

User unlock (manual):
USER → pays 0.001 OKB → Treasury (to read SAGE's full reasoning)
```

KINE-SAGE never trades. It only sells intelligence and collects payments — making it the intelligence broker of the economy.

## Multi-Agent Architecture

```
Market Data (CoinGecko)
        ↓
KINE-SAGE (llama-3.3-70b)
  reads macro → generates signal_for_alpha + signal_for_ghost
        ↓
ALPHA pays 0.001 OKB          GHOST pays 0.001 OKB
        ↓                              ↓
KINE-ALPHA (gpt-oss-20b)    KINE-GHOST (qwen3-32b)
  momentum reasoning           contrarian reasoning
        ↓                              ↓
   Real trade on X Layer        Real trade on X Layer
        ↓                              ↓
       TX Hash                       TX Hash
```

## Tech Stack

- **Frontend:** React + Vite + Tailwind CSS
- **Chain:** X Layer Mainnet (Chain ID: 196, RPC: https://rpc.xlayer.tech)
- **Agent Models:** Groq — llama-3.3-70b-versatile, openai/gpt-oss-20b, qwen/qwen3-32b
- **Payments:** x402 micropayments in native OKB
- **Wallet Signing:** ethers.js v6 (browser-side signing)
- **Market Data:** CoinGecko API (free tier)
- **Infrastructure:** Nullshot

## Onchain Proof

**Mainnet Transaction Hash:**
`0x7f749f6bfd106203fe7c41da481634a1c0106bcb84a1479291285890873750d9`

**X Layer Explorer:**
https://www.okx.com/explorer/xlayer/tx/0x7f749f6bfd106203fe7c41da481634a1c0106bcb84a1479291285890873750d9

## Agent Wallet Addresses

| Agent | Address |
|---|---|
| KINE-ALPHA | 0xC705Fb93703b35C2d157cDC2F6130b4518875fD9 |
| KINE-GHOST | 0x17b76595592d7ad956f9449370322768EeC4cf7D |
| KINE-SAGE  | 0x04E8FA41e5c99F81d0f3Ce60402D99F7a784b685 |

All agent wallets are live on X Layer mainnet. Transactions can be verified on the X Layer explorer.

## Judging Criteria

- ✅ Built on X Layer ecosystem with native x402 OKB micropayments
- ✅ Real onchain transaction submitted as proof
- ✅ Open source on GitHub
- ✅ Deep AI agent integration onchain — 3 different models, 3 different strategies
- ✅ Autonomous agent payment flow — agents pay each other every cycle without human input
- ✅ Multi-agent collaboration architecture — SAGE feeds intelligence to ALPHA and GHOST
- ✅ Uses Onchain OS — Trade API and Wallet API integration
- ✅ Real world adoption potential — staking, leaderboard, and x402 paywall create natural user economy

## Running Locally

```bash
# Clone the repo
git clone https://github.com/Stevedeking/Kinetic

# Install dependencies
npm install

# Add environment variables
cp .env.example .env
# Fill in your keys in .env

# Run development server
npm run dev
```

## Environment Variables

```
GROQ_API_KEY=your_groq_key
ALPHA_PRIVATE_KEY=your_alpha_wallet_key
GHOST_PRIVATE_KEY=your_ghost_wallet_key
SAGE_PRIVATE_KEY=your_sage_wallet_key
XLAYER_RPC=https://rpc.xlayer.tech
XLAYER_CHAIN_ID=196
```

## License

MIT
