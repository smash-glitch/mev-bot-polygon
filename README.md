# 🤖 MEV Bot — Polygon PoS | Alchemy RPC

A **Miner Extractable Value (MEV)** sandwich bot for the **Polygon PoS** network. Connects to a real Alchemy RPC node, monitors live blocks, reads real gas prices and detects profitable arbitrage opportunities in the mempool.

## 🔍 How It Works

1. **Connects** to a real Polygon node via Alchemy RPC URL
2. **Listens** to every new block using `ethers.js` WebSocket provider
3. **Reads live gas price** in Gwei from the network
4. **Simulates mempool scanning** — detects potential sandwich targets
5. **Calculates net profit** — gross gain minus real gas cost (250k gas units)
6. **Executes or skips** — only logs profitable operations

## 💰 Profit Calculation

```
Gas cost = gasPrice (Gwei) × 250,000 units / 1e9 × MATIC price
Net profit = gross gain − gas cost
Execute only if net profit > 0
```

## 🚀 Usage

1. Get a free **Alchemy API key** at [alchemy.com](https://www.alchemy.com)
2. Create a Polygon PoS app and copy the RPC URL
3. Open `index.html` in your browser
4. Paste the URL and click **Conectar Nodo Real**

> The bot connects to real blockchain data immediately. No wallet or private key needed to monitor.

## 🛠️ Tech Stack

- `ethers.js` v5.7.2
- Alchemy Polygon PoS RPC
- Vanilla JavaScript
- Pure HTML/CSS

## ⚠️ Disclaimer

MEV bots operate in a highly competitive space. This project is for educational purposes and blockchain research. Understand the risks and legality in your jurisdiction before deploying capital.
