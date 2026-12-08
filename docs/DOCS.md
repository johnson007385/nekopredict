# NekoPredict Documentation

NekoPredict is a 3-minute HYPE price prediction simulator. All balances are virtual: no wallet, deposit, or real money is required.

- Website: https://nekopredict.pages.dev/
- White paper: [WHITEPAPER.md](WHITEPAPER.md)

## How to play

1. Start with **100 virtual HYPE**.
2. Each round lasts **3 minutes**.
3. Choose one of **6 price bands**, enter a stake, and press **Lock it in**.
4. Confirmed bets cannot be cancelled.
5. The settlement price is the **median price from the final 15 seconds**.
6. The band containing the settlement price wins.

## Price bands

| Band | Range from the opening price |
|---|---|
| Down a lot | Below −1.20% |
| Down a bit | −1.20% to −0.60% |
| Down a hair | −0.60% to 0% |
| Up a hair | 0% to +0.60% |
| Up a bit | +0.60% to +1.20% |
| Up a lot | Above +1.20% |

## Payout

A **1% protocol fee** is deducted from the total pool. The remainder is distributed proportionally among the winners:

```text
payout = stake × total pool × 0.99 / winning-band pool
```

Crowded bands usually pay less. Quiet bands can pay more, but they are generally less likely to win. Estimated payouts may change until the round ends.

## Important notes

- Live prices come from CoinGecko's public API.
- If the API is unavailable, the website uses a clearly labelled simulated feed.
- Other participants' pools are simulated, not real players.
- Balance and history are stored only in the browser through `localStorage`.
- Clearing browser data may delete the balance and history.
- The refill button restores the virtual balance to 100 HYPE.
- NekoPredict is not a trading platform, gambling service, investment product, or source of financial advice.
