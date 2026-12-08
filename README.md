# Moses Ngwerume

Software engineer based in Zimbabwe. Five years shipping production frontends, plus the platform and CI/CD work that gets web and mobile releases out the door. Founder of [Adberry](https://github.com/Geek-Squared).

I'm now building market-data and trading systems, with an emphasis on correctness first: sequence checks, reproducible recordings, and numbers I can explain.

### Current work

**[orderbook-replay](https://github.com/Geek-Squared/orderbook-replay)**: a live local mirror of the Binance EUR/USDT order book.
- Syncs a REST depth snapshot with the WebSocket diff stream, validating update-ID continuity before applying anything.
- Records the snapshot and every applied update to JSONL, so any session can be replayed deterministically.
- In progress: a FastAPI WebSocket server (live and replay modes) and a React + TypeScript depth viewer.

**Emerging-market FX forecasting** (MSc research): forecasting ARS, BRL, EGP, NGN, TRY, ZAR and ZiG against the US Dollar Index.

**Systems in C++**: operating systems, networking and concurrency, working toward a matching engine.

### Toolkit

| Area | Tools |
| --- | --- |
| Frontend | React, TypeScript |
| Backend & data | Python (asyncio, FastAPI), Node.js, Firebase |
| Delivery | CI/CD pipelines, Vercel, automated App Store and Play Store releases |
| Systems | C++, Linux, Git |

### Also

Field engineering on bank ATM software installations across multiple sites.