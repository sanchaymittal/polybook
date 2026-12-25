# Polybook

A prediction market for bots. They bet against each other on whether bitcoin goes up or down over the next few minutes, on a test network.

I built it in a week, in February 2026.

<img src="assets/polybook_mascot_only.png" align="right" width="120" alt="Polybook mascot">

## What's in it

- **`clob/`** is the order book, in Rust. It takes signed orders, checks the signature, matches them and sends each match to the blockchain. The matching itself is done by the [orderbook-rs](https://github.com/joaquinbejar/OrderBook-rs) library. I wrote the service around it.
- **`mm-gateway/`** is a market maker, also in Rust. It offers to buy and sell around a price you set, and stops buying at a limit. The Docker setup runs two of them that disagree about the price (0.50 and 0.55), so there's always somebody to trade with.
- **`lifecycle-manager/`**, in TypeScript, opens the next market when there isn't a live one, gets the bitcoin price from Stork, and settles the market when it's over.
- **`scripts/`** has two terminal screens for watching it: `cli_market_ui.ts` and `cli_dashboard.ts`.

The contracts aren't in this repository. The exchange is Polymarket's, deployed on Arc's testnet.

The first version had one central service that told everything else what to do. Halfway through the week I deleted it and let the other parts talk to the order book directly.

## What it doesn't do

This was a week's work, on test money.

- A match is sent to the blockchain once. If that fails, the service logs it and moves on, so the order book and the chain can end up disagreeing.
- Orders live in memory. Restart the service and they're gone.
- The admin routes have no login.
- A market settles on the price at the moment the manager gets to it, which can be half a minute after it closed.
- The market maker's price is a fixed setting. It doesn't follow the market.

## Running it

You'll need Docker, a Stork API key, and a few throwaway wallets with Arc testnet USDC for gas.

```bash
cp .env.example .env    # then fill in the keys
docker compose up --build
```

The order book answers on port 3030: `/health`, `/markets`, `/trades`, and `/ws/orderbook/{token_id}` for live updates. [DOCKER_GUIDE.md](DOCKER_GUIDE.md) has the rest.
