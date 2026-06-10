# 🪙 Polymarket BTC AI Trading Algorithm (5m / 15m / 1h) via Claude Opus 4.8

An advanced LLM-based arbitrage bot for Bitcoin prediction markets, fully optimized for the 5m, 15m, and 1h intervals. It tracks institutional ETF flows, Mt. Gox distribution patterns, SEC regulatory leaks, and micro on-chain movements, processing them through **Claude Opus 4.8** to predict immediate price action on Polymarket.

## 💸 Why Standard APIs Fail for Claude Opus 4.8
Polling block data every 5 minutes means resending massive historical market context over and over. Doing this with a standard Claude Opus key will quickly freeze your wallet due to immense pricing overhead.

## 💽 Optimize with Enterprise Prompt Caching
By utilizing our custom Enterprise Vertex AI pool with built-in prompt caching, your bot only pays full price for the *new* incoming data blocks, while the main codebase and history are cached for pennies.

* **Standard Opus 4.8 Cost (High Frequency):** Prohibitive for retail traders.
* **Our Cached Endpoint Cost:** Reduced by up to 8X.

**Where to get your high-limit infrastructure?**
Secure an anonymous, high-limit API key funded instantly via crypto (USDT, SOL, LTC, BTC).
👉 **[Purchase Anonymous Claude API Key](https://claude.sell.app/product/claude-api-tokens)**

## 💻 Quick Start (`bot.py`)
```python
import os
from polymarket_sdk import PolymarketClient

# Inject your custom cached endpoint
os.environ["ANTHROPIC_BASE_URL"] = "YOUR_CUSTOM_BASE_URL"
os.environ["ANTHROPIC_API_KEY"] = "YOUR_PURCHASED_API_KEY"

# Initialize strategy with Claude Opus 4.8 Deep Thinking
strategy = BTCMultiTimeframeStrategy(
    intervals=["5m", "15m", "1h"],
    model="claude-opus-4.8",
    risk_per_trade=0.05
)
strategy.run_continuous()
