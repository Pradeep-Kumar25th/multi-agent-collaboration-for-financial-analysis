<div align="center">

# 📈 Multi-Agent AI System for Indian Stock Market Analysis

### *An autonomous AI-powered long-term investment analysis system for NSE/BSE markets*

---

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-0.28.8-FF6B6B?style=for-the-badge&logo=robot&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--3.5-412991?style=for-the-badge&logo=openai&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-0.0.29-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Market](https://img.shields.io/badge/Market-NSE%20%7C%20BSE-0052CC?style=for-the-badge&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-22C55E?style=for-the-badge)

---

> 💡 *"I wanted to understand the Indian stock market better — so I built an AI system that does the research, strategy, and risk analysis for me, automatically."*
>
> **— Pradeep Kumar**

---

![Banner](https://images.unsplash.com/photo-1590283603385-17ffb3a7f29f?w=1200&h=400&fit=crop&q=80)

</div>

---

## 📌 Table of Contents

- [🌟 Why I Built This](#-why-i-built-this)
- [✨ Key Features](#-key-features)
- [🏗️ System Architecture](#-system-architecture)
- [🤖 The AI Agents](#-the-ai-agents)
- [🛠️ Tools Used](#-tools-used)
- [📋 Tasks Breakdown](#-tasks-breakdown)
- [⚙️ Installation & Setup](#-installation--setup)
- [🚀 How to Run](#-how-to-run)
- [📊 Example Output](#-example-output)
- [🧠 How It Works](#-how-it-works)
- [📁 Project Structure](#-project-structure)
- [🔮 Future Improvements](#-future-improvements)
- [👤 Author](#-author)

---

## 🌟 Why I Built This

As someone interested in the Indian stock market, I always found it overwhelming to research stocks properly — tracking fundamentals, reading news, assessing risk, and deciding when to invest. I wanted a smarter way to approach long-term investing on NSE/BSE.

So I built this system from scratch: **four AI agents that collaborate like a real investment research team** — one analyzes the market, one develops strategy, one plans execution, and one manages risk — all working autonomously and sharing insights with each other.

I tested it on **Reliance Industries (RELIANCE.NS)** with a ₹5,00,000 capital allocation and a medium-risk, long-term investing approach — because that reflects how I personally think about investing.

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🤖 **4-Agent Hierarchical System** | Four specialized agents managed by an LLM supervisor |
| 🇮🇳 **India-Focused Analysis** | NSE/BSE specific — considers SEBI, RBI, Nifty 50, Sensex |
| 🔍 **Live Market Research** | Real-time search via SerperDev for up-to-date Indian stock data |
| 🌐 **Web Scraping** | Scrapes Moneycontrol, NSE India, Economic Times for deep insights |
| 💡 **Long-term Strategy** | Built for buy-and-hold investors with medium risk appetite |
| ⚡ **Entry/Exit Planning** | Recommends optimal accumulation zones and exit price targets |
| 🛡️ **India-Specific Risk Assessment** | Covers SEBI regulations, RBI policy, rupee risk, FII/DII flows |
| 🔧 **Fully Configurable** | Change stock ticker, capital, risk level, and strategy anytime |

---

## 🏗️ System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│              HIERARCHICAL CREW (GPT Manager LLM)                 │
│                                                                  │
│  ┌─────────────────┐   ┌──────────────────┐                     │
│  │  Market Data    │──▶│  Investment      │                     │
│  │  Analyst 📊     │   │  Strategist 💡   │                     │
│  └─────────────────┘   └────────┬─────────┘                     │
│                                 │                                │
│                    ┌────────────▼──────────┐                    │
│                    │  Execution Advisor ⚡  │                    │
│                    └────────────┬──────────┘                    │
│                                 │                                │
│                    ┌────────────▼──────────┐                    │
│                    │  Risk Advisor 🛡️       │                    │
│                    └────────────┬──────────┘                    │
│                                 │                                │
│         ┌───────────────────────▼──────────────────┐            │
│         │  TOOLS: SerperDevTool | ScrapeWebsiteTool │            │
│         └──────────────────────────────────────────┘            │
└──────────────────────────────────────────────────────────────────┘
                              │
                              ▼
           📊 Full Investment Analysis Report (NSE/BSE)
```

---

## 🤖 The AI Agents

### 📊 Agent 1 — Indian Market Data Analyst
- **Role:** Tracks NSE/BSE stocks, Nifty 50, Sensex, FII/DII activity in real-time
- **Goal:** Identify long-term trends and growth catalysts in Indian equities
- **Tools:** ScrapeWebsiteTool, SerperDevTool

### 💡 Agent 2 — Long-Term Investment Strategy Developer
- **Role:** Builds long-term investment strategies for medium-risk Indian investors
- **Goal:** Balance growth and capital preservation with fundamentals-based strategies
- **Tools:** ScrapeWebsiteTool, SerperDevTool

### ⚡ Agent 3 — Trade Execution Advisor
- **Role:** Identifies optimal entry price zones, accumulation levels, and exit targets
- **Goal:** Maximize long-term returns through smart entry and exit timing
- **Tools:** ScrapeWebsiteTool, SerperDevTool

### 🛡️ Agent 4 — Risk Management Advisor
- **Role:** Evaluates India-specific risks — SEBI compliance, RBI policy, rupee volatility
- **Goal:** Protect the portfolio from sectoral downturns and macro headwinds
- **Tools:** ScrapeWebsiteTool, SerperDevTool

---

## 🛠️ Tools Used

| Tool | Purpose |
|------|---------|
| 🌐 SerperDevTool | Live Google search — NSE/BSE prices, earnings, news, analyst reports |
| 🔬 ScrapeWebsiteTool | Scrapes Moneycontrol, NSE India, ET Markets for detailed data |
| 🧠 ChatOpenAI Manager | GPT-3.5 manager LLM that oversees all agents via Process.hierarchical |

---

## 📋 Tasks Breakdown

### 📊 Task 1 — Market Data Analysis
Deep-dives into the target stock's fundamentals, quarterly results, promoter holdings, FII/DII flows, and sector outlook.

### 💡 Task 2 — Investment Strategy Development
Develops a tailored long-term investment strategy considering medium risk tolerance, capital allocation, and Indian macroeconomic environment.

### ⚡ Task 3 — Execution Planning
Pinpoints optimal entry price ranges, SIP accumulation opportunities, and long-term exit targets based on technical levels and upcoming market events.

### 🛡️ Task 4 — Risk Assessment
Covers SEBI regulations, RBI monetary policy, currency risk, promoter pledging, and global macro risks — with actionable mitigation strategies.

---

## ⚙️ Installation & Setup

### Prerequisites
- Python 3.10+
- OpenAI API Key → [Get one here](https://platform.openai.com)
- Serper API Key → [Get one here](https://serper.dev)

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Configure API Keys

```bash
cp .env.example .env
```

Then open `.env` and fill in your keys:
```
OPENAI_API_KEY=your-openai-api-key-here
OPENAI_MODEL_NAME=gpt-3.5-turbo
SERPER_API_KEY=your-serper-api-key-here
```

---

## 🚀 How to Run

```bash
git clone https://github.com/Pradeep-Kumar25th/multi-agent-collaboration-for-financial-analysis.git
cd multi-agent-collaboration-for-financial-analysis
pip install -r requirements.txt
cp .env.example .env
jupyter notebook "Multi-Agent Collaboration for Financial Analysis.ipynb"
```

### 🎯 Try Other Indian Stocks

```python
'TCS.NS'        # Tata Consultancy Services
'INFY.NS'       # Infosys
'HDFCBANK.NS'   # HDFC Bank
'TATAMOTORS.NS' # Tata Motors
'WIPRO.NS'      # Wipro
```

---

## 📊 Example Output

```
📊 MARKET ANALYSIS — RELIANCE.NS
Long-term Trend: Bullish — Jio and Retail segments driving growth
FII Activity: Net buyers over last 3 quarters

💡 LONG-TERM STRATEGY
Buy on dips toward ₹2,400–₹2,500 zone with a 3–5 year horizon...

⚡ EXECUTION PLAN
Accumulate in 3 tranches: 40% now, 30% on 5% dip, 30% on next correction...

🛡️ RISK ASSESSMENT
Key Risks: Telecom competition, global oil prices, regulatory changes
Mitigation: Diversify across 3–4 sectors, set 15% stop-loss on total allocation...
```

---

## 🧠 How It Works

```
1. Set NSE/BSE stock + capital + risk preference
2. Market Analyst researches using live web search and scraping
3. Investment Strategist builds a long-term strategy
4. Execution Advisor identifies best entry zones and exit targets
5. Risk Advisor assesses India-specific risks
6. Manager LLM coordinates all agents via Process.hierarchical
7. Full investment research report rendered as Markdown
```

---

## 📁 Project Structure

```
multi-agent-collaboration-for-financial-analysis/
 ┣ Multi-Agent Collaboration for Financial Analysis.ipynb
 ┣ README.md
 ┣ requirements.txt
 ┣ .env.example
 ┗ .gitignore
```

---

## 🔮 Future Improvements

- [ ] 🔁 Extend Process.hierarchical with an agent feedback loop
- [ ] 📡 Connect to NSE/BSE APIs directly (Zerodha Kite, Upstox, Angel One)
- [ ] 📱 Build a Streamlit dashboard for real-time Indian stock monitoring
- [ ] 🔔 Add WhatsApp/email alerts for buy/sell signals
- [ ] 🧪 Backtest strategies against 5-year NSE historical data
- [ ] 💼 Expand to mutual funds and SIP optimization

---

## 👤 Author

<div align="center">

**Built with ❤️ by Pradeep Kumar**

*Passionate about AI, investing, and building tools that make financial decisions smarter.*

[![GitHub](https://img.shields.io/badge/Follow_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Pradeep-Kumar25th)
[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pradeep-kumar-a765b0219/)

*Made with 🤖 CrewAI • 🧠 OpenAI • 🔍 SerperDev • 🐍 Python • 🇮🇳 NSE/BSE*

</div>
