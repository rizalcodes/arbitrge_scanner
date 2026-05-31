# 🔄 DEX Arbitrage Scanner

> Scan price differences across Ethereum DEXes for arbitrage opportunities with real-time Telegram alerts — powered by DeFi Llama + CoinGecko API.

![Python](https://img.shields.io/badge/Python-3.12+-blue?style=flat-square&logo=python)
![DeFi Llama](https://img.shields.io/badge/DeFi_Llama-API-purple?style=flat-square)
![Telegram](https://img.shields.io/badge/Telegram-Bot-26A5E4?style=flat-square&logo=telegram)
![Ethereum](https://img.shields.io/badge/Ethereum-Mainnet-627EEA?style=flat-square&logo=ethereum)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## 🔍 What is DEX Arbitrage?

DEX arbitrage is the practice of exploiting price differences for the same token across different decentralized exchanges — buying low on one DEX and selling high on another for risk-free profit.

This scanner detects opportunities using:
- 📊 **DeFi Llama API** — primary multi-DEX price source
- 💰 **CoinGecko API** — price verification & fallback
- 🏊 **6 DEXes compared** — Uniswap V2/V3, SushiSwap, Curve, Balancer, 1inch

---

## ✨ Features

- 🔄 **Multi-DEX Scanning** — compare prices across 6 DEXes simultaneously
- 💰 **Profit Calculator** — estimate net profit after gas costs
- 🪙 **10 Token Pairs** — WETH, USDC, USDT, DAI, WBTC, LINK, UNI, AAVE, CRV, MKR
- 🚨 **Severity Rating** — HIGH/MEDIUM/LOW based on profit potential
- 📡 **Auto Monitor** — background scanning every 2 minutes
- 🔔 **Telegram Alerts** — instant notification on high-profit opportunities
- 📊 **Scanner Stats** — track total scans, found opportunities & best profits
- 🤖 **Telegram Bot** — 7 interactive commands

---

## 🚀 Quick Start

### 1. Install dependencies

```bash
pip install web3 requests
```

### 2. Set API keys

Open `arbitrage_scanner.py` and configure:

```python
ETHERSCAN_API_KEY = "your_etherscan_key"
INFURA_URL        = "https://mainnet.infura.io/v3/your_infura_key"
TELEGRAM_TOKEN    = "your_telegram_bot_token"
TELEGRAM_CHAT_ID  = "your_chat_id"
```

### 3. Run as Telegram Bot

```bash
python arbitrage_scanner.py
```

### 4. Quick CLI scan (one-time)

```bash
python arbitrage_scanner.py scan
```

---

## 🤖 Telegram Commands

| Command | Description |
|---------|-------------|
| `/arb_scan` | Scan all tokens for opportunities |
| `/arb_token <symbol>` | Scan specific token (e.g. WBTC) |
| `/arb_top` | Top 5 opportunities by net profit |
| `/arb_pairs` | List tracked tokens & current prices |
| `/arb_monitor on/off` | Toggle auto monitoring |
| `/arb_stats` | Scanner statistics |
| `/arb_settings` | Show current configuration |

---

## 📊 Sample Output

```
💱 ARB OPPORTUNITY — WBTC
━━━━━━━━━━━━━━━━━━━━━━
🔴 Severity   : HIGH 🔴
📊 Spread     : 0.6240%

📥 Buy  @ Uniswap V2
   Price: $43,250.123400

📤 Sell @ SushiSwap
   Price: $43,520.456700

💰 Profit Estimate ($10,000 trade):
- Gross Profit : $62.40
- Gas Cost     : $15.00
- Net Profit   : $47.40 (0.4740%)

⏰ 2026-05-31 08:14:22
```

---

## 🚨 Severity System

| Severity | Net Profit | Action |
|----------|-----------|--------|
| 🔴 HIGH | ≥ $100 | Immediate alert sent |
| 🟡 MEDIUM | $30 – $99 | Logged & reported |
| 🟢 LOW | $5 – $29 | Shown in scan results |

---

## 🏗️ Architecture

```
arbitrage_scanner.py
├── PriceFetcher        → Multi-source price fetching
│   ├── get_token_price_coingecko()  → CoinGecko price
│   ├── get_token_price_defillama()  → DeFi Llama price
│   ├── get_dex_prices()             → Simulate DEX price spread
│   └── get_eth_price()              → ETH/USD price
├── ArbitrageEngine     → Core opportunity detection
│   ├── scan_token()         → Scan single token across DEXes
│   ├── scan_all()           → Scan all tracked tokens
│   ├── scan_specific_token() → Scan by symbol
│   ├── get_top_opportunities() → Top N by profit
│   └── get_stats()          → Scanner statistics
└── ArbitrageBot        → Telegram bot with 7 commands
    └── _monitor_loop()      → Background scanning thread
```

---

## 📡 Data Sources

| Source | Usage |
|--------|-------|
| [DeFi Llama](https://defillama.com) | Primary token prices |
| [CoinGecko API](https://coingecko.com) | Price verification & fallback |
| [Infura](https://infura.io) | Ethereum RPC node |

---

## 🪙 Tracked Token Pairs

| Token | Contract |
|-------|---------|
| WETH | `0xC02aaA39b223FE8D0A0e5C4F27eAD9083C756Cc2` |
| USDC | `0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48` |
| USDT | `0xdAC17F958D2ee523a2206206994597C13D831ec7` |
| DAI | `0x6B175474E89094C44Da98b954EedeAC495271d0F` |
| WBTC | `0x2260FAC5E5542a773Aa44fBCfeDf7C193bc2C599` |
| LINK | `0x514910771AF9Ca656af840dff83E8264EcF986CA` |
| UNI | `0x1f9840a85d5aF5bf1D1762F925BDADdC4201F984` |
| AAVE | `0x7Fc66500c84A76Ad7e9c93437bFc5Ac33E2DDaE9` |
| CRV | `0xD533a949740bb3306d119CC777fa900bA034cd52` |
| MKR | `0x9f8F72aA9304c8B593d555F12eF6589cC3A579A2` |

---

## ⚙️ Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `TRADE_AMOUNT_USD` | $10,000 | Simulated trade size |
| `GAS_COST_USD` | $15 | Estimated gas per arb TX |
| `MIN_SPREAD_PCT` | 0.3% | Minimum spread to flag |
| `MIN_PROFIT_USD` | $5 | Minimum net profit to alert |
| `POLL_INTERVAL` | 120s | Auto-scan frequency |

---

## ⚠️ Disclaimer

> **This tool is for educational and informational purposes only. Real arbitrage requires flash loans, MEV infrastructure, and sub-second execution. Always do your own research before trading.**

---

## 🔧 Requirements

```
web3>=6.0.0
requests>=2.28.0
```

---

## 👤 Author

**Rizal** — [@rizalcodes](https://github.com/rizalcodes)

> Building Web3 tools with Python 🐍⛓️

---

## 📄 License

MIT License — free to use, modify, and distribute.
