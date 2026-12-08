# NekoPredict White Paper

**Call HYPE's next 3 minutes — without risking real money.**

Version 1.0 · 8 December 2026  
Live simulator: https://nekopredict.pages.dev/  
Repository: https://github.com/johnson007385/nekopredict

> NekoPredict is an educational simulator. Every HYPE balance, pool, bet, and payout inside the application is virtual. It does not connect to a wallet, accept deposits, execute trades, or provide financial advice.

## Abstract

Prediction markets turn opinions about the future into prices, but learning how they work usually requires an account, a wallet, and real money at risk. NekoPredict removes those barriers. It presents a short, repeatable market on the price of HYPE: every three minutes, the player predicts which of six price bands will contain the settlement price. The player starts with 100 virtual HYPE, studies the live chart and pool distribution, places a virtual stake, and receives a proportional share of the pool if the selected band wins.

The design is intentionally small. One asset, six outcomes, three minutes, one settlement rule, and one payout formula. That constraint makes the market understandable in a single round while preserving the central ideas of a prediction market: outcome bands, pool-based odds, proportional payouts, protocol fees, oracle risk, and settlement design.

## 1. Problem

Most people encounter prediction markets through interfaces designed for experienced traders. They are asked to understand wallets, collateral, order books, liquidity, spreads, resolution sources, and market rules before they can place even a practice prediction. The result is a steep learning curve and a real financial cost for experimentation.

Short-horizon crypto prediction products create a second problem: settlement can depend on a single final price print. A brief spike, stale quote, or temporary feed interruption can decide the result even when it does not represent where the asset traded for most of the closing period.

NekoPredict addresses both problems:

1. **No-money practice:** the complete market loop can be learned with virtual funds.
2. **Readable outcomes:** six named bands replace a dense order book.
3. **Visible pool odds:** the player can see how crowded each outcome is before staking.
4. **Median settlement:** the result uses the median of samples from the final 15 seconds rather than one last tick.
5. **Local-first privacy:** balance and history remain in the player's browser.

## 2. Product overview

NekoPredict is a single-page web application for predicting the short-term price of HYPE, the Hyperliquid token, quoted in US dollars.

Each round:

- lasts **3 minutes**;
- opens at the current reference price;
- divides the possible settlement range into **six bands**;
- gives the player a virtual balance beginning at **100 HYPE**;
- allows one or more virtual stakes during the round;
- closes staking when the countdown ends;
- settles using the **median price sampled during the final 15 seconds**;
- deducts a **1% protocol fee** from the total pool;
- distributes the remaining pool proportionally to winning stakes.

The interface shows the current price, price change, chart, band edges, pool sizes, estimated odds, estimated payout, the player's bets, and previous round results.

## 3. Market design

### 3.1 Opening price

At the start of a round, NekoPredict records the current HYPE/USD reference price as `P0`. All band boundaries are calculated from that opening price. The boundaries remain fixed for the entire round, even as the live price moves.

### 3.2 Six outcome bands

Each inner band is **0.6% wide**. Two outer bands capture larger moves.

| Band | Name | Settlement range relative to opening price |
|---:|---|---|
| 1 | Down a lot | Below −1.20% |
| 2 | Down a bit | −1.20% to −0.60% |
| 3 | Down a hair | −0.60% to 0% |
| 4 | Up a hair | 0% to +0.60% |
| 5 | Up a bit | +0.60% to +1.20% |
| 6 | Up a lot | Above +1.20% |

The exact dollar boundaries are:

```text
P0 × 0.988
P0 × 0.994
P0
P0 × 1.006
P0 × 1.012
```

This structure gives the player a directional choice and a magnitude choice at the same time. Predicting “up” is not enough; the player must also decide whether the move is likely to be small, moderate, or large.

### 3.3 Virtual pools

Every band begins with a simulated pool representing virtual activity from other participants. Additional simulated stakes may enter during the round. These pools make the odds move and demonstrate an essential prediction-market principle: popular outcomes generally pay less because more winners must share the pool, while unpopular outcomes can pay more when they occur.

The pools are part of the simulation. They are not deposits from other real users, and NekoPredict is not a multiplayer market in its current form.

### 3.4 Staking

The player selects a band and enters a virtual HYPE amount. Once confirmed:

- the amount is deducted from the virtual balance;
- the amount is added to that band's pool;
- the bet appears in the current-round bet list;
- the bet cannot be withdrawn or changed during the round.

A player may place additional stakes, including stakes in more than one band, subject to the available virtual balance.

## 4. Settlement

### 4.1 Median closing price

NekoPredict samples the reference price during the round. At settlement, it takes the samples recorded in the **final 15 seconds** and calculates their median. That median is the settlement price.

Median settlement reduces the influence of a single abnormal print. For example, if the final samples are:

```text
59.80, 59.82, 61.50, 59.81, 59.83
```

the median is `59.82`, while the mean would be pulled upward by the `61.50` spike. The winning band is the band containing the median settlement price.

### 4.2 Winning band

Exactly one band wins each completed round. If the player's stake is in that band, the player receives a proportional payout. Stakes in losing bands remain in the pool for distribution to winners.

## 5. Payout mathematics

Let:

- `T` = total virtual HYPE staked across all six bands;
- `W` = total virtual HYPE staked in the winning band;
- `S` = the player's winning stake;
- `F` = protocol fee rate, currently `1%`.

The distributable pool is:

```text
Distributable pool = T × (1 − F)
```

The player's payout is:

```text
Payout = S × T × (1 − F) / W
```

The displayed odds for a band are based on the same relationship:

```text
Odds = T × (1 − F) / W
```

### Example

Suppose:

- total pool: 600 virtual HYPE;
- winning-band pool: 150 virtual HYPE;
- player's winning stake: 10 virtual HYPE;
- fee: 1%.

Then:

```text
Distributable pool = 600 × 0.99 = 594 HYPE
Player payout      = 10 × 594 / 150 = 39.60 HYPE
Net result         = 39.60 − 10 = +29.60 HYPE
```

Odds shown before settlement are estimates because simulated pool activity and additional player stakes can change `T` and `W` before the round closes.

## 6. Price feed and fallback

When available, NekoPredict reads the HYPE/USD price from CoinGecko's public API. The interface labels the feed state so the player can distinguish live market data from fallback data.

If the public feed cannot be reached, the application switches to a clearly labelled simulated feed. This keeps the educational game playable during API outages or rate limits, but simulated-feed rounds should not be interpreted as predictions about the real market.

The current design depends on one public price source. A production market would require a stronger oracle design, such as multiple independent sources, freshness checks, deviation limits, signed observations, and a published dispute process.

## 7. Architecture

NekoPredict is deliberately lightweight:

- **Frontend:** one static HTML file containing the interface, styles, and JavaScript.
- **Hosting:** Cloudflare Pages.
- **Source control:** GitHub; pushes to the repository trigger deployment.
- **Price data:** CoinGecko public API from the browser.
- **Persistence:** browser `localStorage` for virtual balance and round history.
- **Backend:** none.
- **Wallet integration:** none.
- **Database:** none.
- **User accounts:** none.

This architecture minimizes operating cost and privacy risk. It also defines the current trust boundary: game state exists only in the player's browser and can be modified or erased by clearing site data.

## 8. Privacy and security

NekoPredict does not ask for:

- a wallet connection;
- a private key or seed phrase;
- an email address or password;
- a deposit;
- personal identification.

The virtual balance and round history are stored locally in the browser. They are not synchronized between devices and cannot be recovered after site data is cleared.

Because there is no backend or real asset custody, the main security concerns are ordinary web concerns: serving the page over HTTPS, keeping dependencies minimal, and ensuring external price data is treated as untrusted input.

## 9. Limitations

The current version is a simulator, not a complete prediction-market protocol. Its limitations are explicit:

1. **Virtual funds only.** No balance has monetary value.
2. **Simulated counterparties.** Pool activity does not come from other real players.
3. **Single price source.** CoinGecko availability and accuracy affect live rounds.
4. **Fallback simulation.** Offline rounds use generated prices and are labelled accordingly.
5. **Local state.** Balances and history are browser-specific and not tamper-proof.
6. **No market making.** There is no order book, automated market maker, or liquidity-provider position.
7. **No on-chain settlement.** Results are calculated in the browser and are not independently auditable on a blockchain.

These limitations are acceptable for education and product experimentation. They would not be acceptable for a real-money market without a substantially stronger oracle, custody, compliance, and audit design.

## 10. Roadmap

Potential future development, in order of increasing complexity:

### Phase 1 — Better simulator

- Add round replay and settlement-sample inspection.
- Add performance statistics: win rate, average odds, best band, and longest streak.
- Add configurable round length and band width for education.
- Add multiple assets while keeping the same six-band structure.
- Improve feed freshness and outage indicators.

### Phase 2 — Social simulation

- Add optional public leaderboards using virtual balances.
- Add shareable round-result cards.
- Add private rooms where friends use the same round parameters.
- Add historical challenges based on recorded price paths.

### Phase 3 — Research prototype

- Compare median settlement with last-tick and time-weighted average settlement.
- Study whether six bands produce better calibration than binary up/down markets.
- Publish anonymized aggregate statistics about band selection and accuracy.
- Test multi-source oracle aggregation without introducing real funds.

Any move toward real-money prediction would be a separate product requiring legal review, jurisdiction controls, robust oracle infrastructure, audited settlement, responsible-play safeguards, and a clear custody model.

## 11. Conclusion

NekoPredict turns a prediction market into a three-minute learning loop. The player makes a forecast, sees how pool crowding changes the payout, experiences settlement risk, and immediately learns from the result — all without a wallet or real money.

Its central idea is simple: people learn markets faster by participating in a safe, legible simulation than by reading rules alone. Six bands, a visible pool, a median settlement price, and a transparent payout formula are enough to teach that lesson.

## Disclaimer

NekoPredict is for education and entertainment. It is not a gambling service, investment product, trading platform, or source of financial advice. Virtual balances and payouts cannot be withdrawn, transferred, redeemed, or exchanged for real assets.
