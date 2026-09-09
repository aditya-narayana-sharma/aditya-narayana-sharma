<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f3460,100:533483&height=200&section=header&text=Aditya%20Narayana%20Sharma&fontSize=42&fontColor=ffffff&fontAlignY=32&desc=AI%20%7C%20FinTech%20%7C%20Multi-Agent%20Systems&descAlignY=50&descSize=16" alt="header" />

**Full-stack engineer building intelligent systems at the intersection of AI, fintech, and local-first software — where agents collaborate, capital flows, and data never leaves your machine.**

[![Location](https://img.shields.io/badge/Based%20in-India-FF9933?style=for-the-badge&logoColor=white)](#)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-sharma-31640b94)
[![Focus](https://img.shields.io/badge/Focus-AI%20%7C%20FinTech%20%7C%20Full%20Stack-6f42c1?style=for-the-badge)](#)
[![Philosophy](https://img.shields.io/badge/Philosophy-Local--First%20%2B%20Open%20Source-2ea44f?style=for-the-badge&logo=gnuprivacyguard&logoColor=white)](#)

</div>

---

## 👤 Profile

| | |
|---|---|
| 🎓 **Education** | M.Sc. Computer-Aided Mechanical Engineering — **RWTH Aachen University** 🇩🇪 · B.Tech. Mechatronics — **UPES Dehradun** 🇮🇳 |
| 🏗️ **Experience** | Senior Mechanical Project Engineer — **Larsen & Toubro** · **Head of Consulting** — FinCom IIT Ropar |
| 💼 **Currently** | Building at the intersection of **AI Systems, Financial Technology, and Full-Stack Development** |
| 📈 **Domain** | Indian equity markets · AI-powered trading systems · Multi-agent workflows · Career tech |
| 🤖 **Expertise** | LLMs (Claude, OpenAI, Groq) · Multi-agent orchestration · MCP Protocol · TypeScript · Python · Go · Swift |
| 🧭 **Open to** | Collaborations on AI systems, fintech products, and open-source initiatives |

> 🔒 **Core principle:** Build intelligent systems that augment human decision-making. Data stays private. Open source by default.

---

## 🚀 Flagship Projects

### 🤖 [AI Hedge Fund](https://github.com/aditya-narayana-sharma/ai-hedge-fund) &nbsp;·&nbsp; `Python` &nbsp;·&nbsp; 🔥 actively developed

<p align="center">
  <img src="https://github.com/user-attachments/assets/cbae3dcf-b571-490d-b0ad-3f0f035ac0d4" width="75%" alt="AI Hedge Fund" />
</p>

A **proof-of-concept multi-agent AI investment system** — 16+ specialized agents (Warren Buffett, Charlie Munger, Michael Burry, Aswath Damodaran, etc.) collaborate to analyze stocks, evaluate risk, and generate trading signals. Backtested with real market data.

#### 🧠 Agent Architecture

| Agent | Role |
|---|---|
| **Valuation** | Intrinsic value calculation, discounted cash flow analysis |
| **Sentiment** | Market sentiment scoring from news and social signals |
| **Fundamentals** | Financial ratio analysis and earnings evaluation |
| **Technicals** | Chart patterns, moving averages, support/resistance |
| **Risk Manager** | Portfolio volatility, position sizing, drawdown limits |
| **Portfolio Manager** | Final trading decisions and order generation |

#### ✨ Highlights

- 🎓 Educational framework for understanding systematic investing
- 🔄 Backtester with real historical data
- 📊 Multi-LLM support (OpenAI, Groq, Ollama)
- 🐳 Docker deployment for easy setup
- 📈 Live output showing reasoning from each agent

<p align="center">
  <img src="https://github.com/user-attachments/assets/e8ca04bf-9989-4a7d-a8b4-34e04666663b" width="75%" alt="AI Hedge Fund Output" />
</p>

---

### 📊 [Investment-Dashboard](https://github.com/aditya-narayana-sharma/Investment-Dashboard) &nbsp;·&nbsp; `TypeScript` &nbsp;·&nbsp; 🔥 actively developed

<p align="center">
  <img src="https://raw.githubusercontent.com/aditya-narayana-sharma/Investment-Dashboard/Visual-Overhaul/artifacts/audits/2026-08-09/screenshots/03-intelligence-desktop.png" width="80%" alt="Investment Dashboard" />
</p>

A **private, local-first portfolio intelligence platform** — local-only Flask gateway on your Mac, runs a full dashboard with live Zerodha Kite integration, real-time market data, health tracking via HealthKit, portfolio analytics, and a native iOS app for remote access over Tailscale. Everything stays on your machine.

#### 🧭 Six Persistent Workspaces

| | |
|---|---|
| 💼 **Investment** | Action board, live Kite portfolio snapshot, positions, orders, GTTs, margins, macro scenario lab, analyst calls, risk views |
| 🏭 **Sectoral Analytics** | Industry pulse, company rankings, PESTEL framework, Porter's Five Forces, benchmarks & decision gates per sector |
| 📰 **Market Intelligence** | Action board, live newsletters & Axis Research, podcasts, earnings calendar, calendar + reminders |
| 🩺 **Health & Wellness** | Private three-panel console — activity, sleep, heart, respiratory, mobility, nutrition tracked via HealthKit |
| 🎨 **Algorithm Canvas** | Strategy tree builder with backtest capability, JSON export for roundtrip editing |
| 📚 **Strategies** | Pre-built strategy library remapped to Nifty 500 stocks, read-only view with algorithm editor integration |

#### 🏗️ Architecture

```mermaid
flowchart TD
    subgraph CLIENTS["📱 Clients"]
        IOS["iPhone app<br/>SwiftUI + WKWebView"]
        MACB["Mac browser<br/>Dock app"]
    end

    subgraph HOST["🖥️ Mac host — localhost only"]
        GW["🌐 Flask gateway<br/>:5050"]
        APP["⚛️ Vite dashboard<br/>:3000"]
    end

    subgraph SOURCES["🔌 Data sources"]
        KITE["Kite MCP server · Go<br/>holdings · orders · GTT · margins"]
        MAIL["Apple Mail<br/>Axis Research · Newsletters"]
        HK["HealthKit<br/>activity · sleep · heart"]
        MKT["Sector + earnings feeds"]
    end

    IOS -->|"Tailscale HTTPS"| GW
    MACB --> GW
    GW --> APP
    APP --> KITE
    APP --> MAIL
    APP --> HK
    APP --> MKT
    APP --> PDF["🧾 Investment Brief PDF"]

    classDef client fill:#1a1a2e,stroke:#0f3460,color:#ffffff
    classDef host fill:#0f3460,stroke:#e94560,color:#ffffff
    classDef src fill:#533483,stroke:#e94560,color:#ffffff
    class IOS,MACB client
    class GW,APP,PDF host
    class KITE,MAIL,HK,MKT src
```

#### ✨ Highlights

- 📈 **Live broker data** — holdings, positions, orders, GTTs, margins with 5-min auto-refresh
- 🚦 **Honest freshness** — falls back to last validated snapshot when sources unavailable
- 🗂️ **Three-lane action boards** — `To Do Today` · `Monitor` · `Completed Today` across all workspaces
- 🎨 **Theme switcher** — Black, Dark, Sepia themes with viewport optimization
- 📱 **Native iOS app** — SwiftUI app with HealthKit sync, offline recovery, Tailscale integration
- 🧾 **PDF reports** — One-click Investment Brief export
- 🔐 **Privacy first** — Tailscale Serve for remote access, never exposed to public internet

---

### 🎯 [Job Hunter](https://github.com/aditya-narayana-sharma/Job-Hunter) (career-ops) &nbsp;·&nbsp; `Node.js` &nbsp;·&nbsp; 🔥 actively developed

<p align="center">
  <img src="https://github.com/career-ops-hq/career-ops/blob/main/docs/demo.gif?raw=true" width="80%" alt="Job Hunter Demo" />
</p>

An **open-source AI-powered job search system** — paste a job URL or description, and AI agents evaluate fit, generate ATS-optimized tailored CVs, track applications, prep interviews, and analyze negotiation leverage. Featured in Wired & Business Insider.

#### 🎭 Core Modes

| Mode | What it does |
|---|---|
| **Auto-Pipeline** | Paste URL → Full A-H evaluation + PDF + tracker entry |
| **A-H Evaluation** | Role summary, CV match scoring, gap analysis, legitimacy check |
| **PDF Generation** | ATS-optimized CV tailored per job description with keyword injection |
| **Portal Scanner** | Automatically scan 100+ pre-configured companies across Greenhouse, Ashby, Lever |
| **Batch Processing** | Evaluate 10+ offers in parallel with headless workers |
| **Interview Prep** | STAR story bank, behavioral question practice, post-interview debrief |
| **Offer Analysis** | Salary comparison, contract clause walk-through, negotiation scripts |
| **Pattern Analysis** | Rejection patterns, advance rates by channel, ghost job detection |

#### ✨ Highlights

- 🤖 Multi-agent evaluation (Claude, Qwen, Codex, OpenCode, Antigravity, Grok)
- 📊 **740+ offers evaluated** · **100+ tailored CVs generated** · **1 dream role landed**
- 🎨 Go-based terminal dashboard TUI with Bubble Tea
- 🔄 Human-in-the-loop — AI evaluates, you decide
- 📱 Local-first, open source, never auto-submits applications
- 🌍 Multi-language support (English, Spanish, German, French, Portuguese, Korean, Japanese)

---

## 🧱 Core Projects

### 🔌 [kite-mcp-server](https://github.com/aditya-narayana-sharma/kite-mcp-server) &nbsp;·&nbsp; `Go` &nbsp;·&nbsp; Model Context Protocol Server

A **secure MCP server layer over Zerodha Kite Connect API** — enables AI assistants (Claude, Codex) to access real-time trading data, manage orders, and analyze portfolios. Self-hosted or use the production instance at `mcp.kite.trade`.

#### 🛠️ Tools Exposed

- `get_quotes` · `get_historical_data` · `get_holdings` · `get_positions` · `get_orders` · `place_order` · `cancel_order` · `get_gtts` · `place_gtt_order` · `modify_order` · `get_margins` · and more

#### ✨ Highlights

- 🔐 Secure authentication with session management
- 🚀 Multiple deployment modes (HTTP, SSE, stdio, hybrid)
- 📡 Comprehensive Kite API coverage
- 🌐 Hosted version ready to use (no installation required)
- 🧪 Full test suite with timing-dependent tests via `synctest`

---

### 📚 [Consulting-Casebook](https://github.com/aditya-narayana-sharma/Consulting-Casebook) &nbsp;·&nbsp; `PDF` &nbsp;·&nbsp; Strategy & Business Cases

A **comprehensive 40+ page consulting resource** developed as Head of Consulting at FinCom, IIT Ropar. Covers business frameworks, profitability analysis, market entry, growth strategy, pricing, and guesstimates for consulting interview prep.

#### 📖 Curriculum

- Consulting frameworks (3C, Porter's Five Forces, Ansoff, BCG, McKinsey 7S, SWOT, MECE)
- Business case studies with real-world examples
- Profitability and market entry analysis
- Growth and pricing strategy frameworks
- Estimation techniques and guesstimates
- Case competition preparation workflow

#### ✨ Impact

- 🎓 Prepared 100+ students for consulting interviews
- 📊 Structured problem-solving methodology
- 💼 Industry-standard frameworks and examples

---

### 📱 [Commander](https://github.com/aditya-narayana-sharma/Commander) &nbsp;·&nbsp; `Swift` &nbsp;·&nbsp; macOS App Launcher

A **lightweight app launcher for macOS** — speedy access to apps, files, and folders via system menu. Built with Swift and SwiftUI, available on the App Store.

#### ✨ Features

- ⚡ Fast app/file/folder access with keyboard shortcuts
- 🎨 Customizable menu with checkboxes for toggling items
- 🖱️ System menu integration
- 📱 Clean native macOS UI

**[Download from App Store](https://apps.apple.com/app/commander-app-launcher/id1636862100)**

---

### ⏰ [ReminderWidget](https://github.com/aditya-narayana-sharma/ReminderWidget) &nbsp;·&nbsp; `Swift` &nbsp;·&nbsp; iOS 17+ / macOS 14+

A **native WidgetKit widget** surfacing Apple Reminders due in the next three hours — filterable by list and tag, with URL preview toggle, configurable directly from the widget settings.

---

### 🗺️ [INDIAN-SHAPEFILES](https://github.com/aditya-narayana-sharma/INDIAN-SHAPEFILES) &nbsp;·&nbsp; `Jupyter`

Geospatial data — shapefiles and GeoJSON for various categories across India. Ready for geographic analysis, mapping, and spatial visualization projects.

---

### 🎨 [VQGAN-CLIP](https://github.com/aditya-narayana-sharma/VQGAN-CLIP) &nbsp;·&nbsp; `Python`

Running VQGAN+CLIP locally instead of Colab — an early local-first experiment in generative image synthesis without cloud dependencies.

---

### 📡 [openai-agents-python](https://github.com/aditya-narayana-sharma/openai-agents-python) &nbsp;·&nbsp; `Python`

A **lightweight framework for multi-agent workflows** — reference architecture for building collaborative agent systems.

---

### 📋 [modelcontextprotocol](https://github.com/aditya-narayana-sharma/modelcontextprotocol) &nbsp;·&nbsp; Reference Implementation

The **Model Context Protocol specification and documentation** — how modern AI tools expose data to LLM clients in a standardized way.

---

## 🛠️ Technology Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,ts,js,go,swift,nextjs,react,flask,nodejs,tailwind&theme=dark" alt="stack row 1" /><br/>
<img src="https://skillicons.dev/icons?i=sqlite,postgres,docker,git,linux,apple,xcode,vercel,cloudflare&theme=dark" alt="stack row 2" />

</div>

| Layer | Tooling |
|---|---|
| 🐍 **Languages** | Python · TypeScript · Swift · Go · SQL · Bash |
| ⚛️ **Web & App** | React · Vite · Next.js · Flask · SwiftUI · WidgetKit · WKWebView |
| 🤖 **AI & Agents** | Claude (Anthropic) · OpenAI (GPT-4) · Groq · LangChain · LangGraph · Multi-agent orchestration · MCP |
| 💹 **Finance** | Zerodha Kite Connect · yfinance · Financial Datasets · derivatives analysis · sector analytics |
| 📊 **Data & Analytics** | DuckDB · Parquet · Polars · Pandas · TA-Lib · Jupyter · Time-series analysis |
| 🧰 **Infrastructure** | Tailscale · Docker · GitHub Actions · Playwright · Waitress · Go Bubble Tea TUI |
| 🔐 **Privacy & Security** | Local-first architecture · Tailscale Serve · HealthKit · Keychain · encrypted pairing |

---

## 🌟 Key Achievements

| | |
|---|---|
| 🤖 **16+ Agent System** | Architected multi-agent AI hedge fund with specialized investment personas |
| 📊 **6-Workspace Dashboard** | Built comprehensive local-first portfolio platform with 100,000+ lines of code |
| 🎯 **740+ Job Evaluations** | AI-powered career system that evaluated offers and generated tailored CVs |
| 📱 **Native Cross-Platform** | Shipped iOS/macOS apps with SwiftUI, HealthKit integration, and Tailscale networking |
| 🔌 **MCP Pioneer** | Early adopter implementing Model Context Protocol for trading API access |
| 📚 **Career Guidance** | Led consulting case prep for 100+ students as Head of Consulting, FinCom IIT Ropar |
| 🏆 **Open Source** | Featured in Wired, Business Insider, ProductHunt; multi-language i18n support |

---

## 📌 Currently Exploring

- 🧩 **Local data services** — Markets, health, notes and files all running on your own machine
- 🤖 **Agentic workflows** — Multi-agent systems for systematic research, trading, and decision-making
- 🔌 **MCP integrations** — Standardizing how AI tools access real-world APIs and data sources
- 🛡️ **Safety-layered automation** — Confirmation gates and audit logs before live trading
- 📉 **Strategy research** — EMA crossovers, RSI momentum, Bollinger bands, backtested frameworks
- 🌍 **Privacy infrastructure** — Tailscale, local-first design, end-to-end encryption by default

---

## 📊 GitHub at a Glance

<div align="center">

[![Followers](https://img.shields.io/github/followers/aditya-narayana-sharma?style=for-the-badge&logo=github&label=Followers&color=0f3460&labelColor=1a1a2e)](https://github.com/aditya-narayana-sharma)
[![Repos](https://img.shields.io/badge/Public%20Repos-12-533483?style=for-the-badge&logo=github&labelColor=1a1a2e)](https://github.com/aditya-narayana-sharma?tab=repositories)
[![Last commit](https://img.shields.io/github/last-commit/aditya-narayana-sharma/Investment-Dashboard?style=for-the-badge&logo=git&logoColor=white&label=Last%20Commit&color=2ea44f&labelColor=1a1a2e)](https://github.com/aditya-narayana-sharma/Investment-Dashboard/commits/main)
[![Top language](https://img.shields.io/github/languages/top/aditya-narayana-sharma/Investment-Dashboard?style=for-the-badge&logo=typescript&logoColor=white&color=3178c6&labelColor=1a1a2e)](https://github.com/aditya-narayana-sharma/Investment-Dashboard)

🏅 **Achievements** — 🦈 Pull Shark · 👥 Pair Extraordinaire · ⚡ Quickdraw · 🤠 YOLO

</div>

---

<div align="center">

### 🤝 Let's Connect

Always happy to talk **AI systems, fintech, full-stack architecture, and local-first software design**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-aditya--sharma-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/aditya-sharma-31640b94)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/aditya-narayana-sharma)
[![Email](https://img.shields.io/badge/Email-Get%20In%20Touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:aditya@example.com)

<sub>Built in India 🇮🇳 — building intelligent systems, one agent at a time.</sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:533483,100:0f3460&height=120&section=footer" alt="footer" />

</div>
