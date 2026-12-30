# Autonomous Paper Trading Agent

> **Autonomous multi-asset paper trading and risk management execution system.**

An explainable, autonomous paper-trading system for observing markets, evaluating multi-timeframe setups, simulating execution, managing exits, and learning from outcomes. It is designed as a free-tier research and demonstration project, not as a real-money trading service.

**Demo video:** below | **Repository:** you are here | **Author:** [Tejas Hendre](https://www.tejashendre.com/)

https://github.com/user-attachments/assets/be156e6b-31d0-4174-99f6-d610850b90f1

<details>
<summary><b>On a phone?</b> Watch the vertical cut</summary>

https://github.com/user-attachments/assets/375bd351-b326-4059-bd95-7b7d154d9b24

</details>

<sub>Paper trading only; the film is an illustrative animation. Download: [16:9](media/ai-paper-trading-agent-16x9.mp4) · [9:16](media/ai-paper-trading-agent-9x16.mp4)</sub>

---

## 1. The Business Problem (Why I built this)

Risk management and algorithmic execution require ruthless discipline and precise systems. To demonstrate competence in building autonomous systems that handle live data streams, strict state-machine controls, and deterministic risk logic, I engineered a fully simulated paper trading platform. 

The system continuously watches nine assets across Crypto, Forex, and Commodities. It computes deterministic market signals, proposes entries only after data and risk checks, simulates fills and fees, monitors open positions, and records the reasoning and outcome of each decision.

---

## 2. System Architecture & Flow

The core decision path does **not** depend on an LLM. Optional language-model features can explain or summarize decisions, but deterministic indicators, admission checks, simulated execution, and exits remain resilient.

```mermaid
graph TD
    A[Market Data Providers] -->|Bybit v5 / Yahoo| B(Data Ingestion Service)
    B -->|Normalizes OHLCV| C[(Redis State Store)]
    C -->|Feed| D{Signal Generator}
    
    D -->|Deterministic Indicators| E[Admission Check]
    E -->|Approved Setup| F[Execution Engine]
    F -->|Simulated Fills & Fees| C
    
    C -->|Watchdog| G[Exit Manager]
    G -->|Trailing Stops / Take Profit| H[Close Position]
    H --> C
    
    C -->|Telemetry| I[Telegram Notifications]
    C -->|Real-time state| J[Next.js Dashboard]
    
    style D fill:#f9f,stroke:#333,stroke-width:2px
    style F fill:#bbf,stroke:#333,stroke-width:2px
```

---

## 3. Core Principles & Execution (How I do my work)

This is an autonomous **swing-trading simulator**, not an HFT engine. It is built on strict operational constraints:

- **Strict State Management:** No open positions are lost if the server restarts. State is managed deterministically through Redis.
- **Fail-safe Design:** Entry scans run approximately every 60 seconds. The exit watchdog checks open positions approximately every 5 seconds. If data is stale, the engine refuses to trade.
- **Explainability:** Every trade records the reasoning and outcome of each decision. It is an explainable system, not a black box.

---

## 4. Tech Stack

- **Framework:** Next.js 15, TypeScript
- **Database/Cache:** Redis
- **Data Integrations:** Bybit v5 public API (crypto and commodities), Yahoo Finance (forex). Kraken, Binance and Bybit websockets supply redundant realtime crypto prices. No API keys, no paid tiers.
- **UI:** Lightweight-Charts
- **Alerts:** Telegram API

---

## 5. Usage / Installation

**1. Clone the repository**
```bash
git clone https://github.com/tejashendre/AI-paper-trading-agent.git
cd AI-paper-trading-agent
```

**2. Install Dependencies**
```bash
npm install
```

**3. Configure Environment**
Copy `.env.local.example` to `.env.local` and set the Redis URL. The market data needs no API keys.

**4. Run Development Server**
```bash
npm run dev
```
Open **[http://localhost:3000](http://localhost:3000)** to view the dashboard, or see the [live one](https://trader.tejashendre.com/).

**5. Run the checks**
```bash
npm run test:upgrade
npm run audit:strategy
```
The tests run offline against a fake exchange and a temporary ledger. The same checks run on every pull request, and a release goes out only when they pass.
