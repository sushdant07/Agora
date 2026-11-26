# Agora
An agent-based stock market simulator where prices come from traders' orders meeting in a real order book, not from random numbers.

**Status:** Just started. Currently setting up the project and building the order book (working toward v0.1).

## Goals

These are planned, not built yet:

- **A real matching engine:** a limit order book that matches buy and sell orders by price, then by arrival time.
- **Resource-driven companies:** 10+ companies that depend on limited shared resources like oil, steel and chips, so shortages ripple through their stock prices.
- **Customizable traders:** 10 traders with different strategies (momentum, value, news-driven and more), each with adjustable settings and their own performance charts.
- **News and sentiment analysis:** traders read generated headlines and score them with sentiment models, from a simple word list up to FinBERT.
- **Monte Carlo analysis:** run the same market hundreds of times to see the range of outcomes for each strategy, not just one lucky run.
- **A full-stack web app:** a React frontend, FastAPI backend and PostgreSQL database, so anyone can set up and run a market in the browser.
