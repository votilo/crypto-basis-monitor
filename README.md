# Crypto basis and funding monitor

A one-page monitor of BTC and ETH carry across crypto venues, read live in the browser from public exchange endpoints (no keys, read only).

- **Dated futures basis**, annualised: `(F ÷ S − 1) × 365 ÷ days`, the same idea as FX forward points implying a rate gap.
- **Perpetual funding**, per period and annualised, with the next payment time.
- **Term structure chart** by days to expiry, with perp funding plotted at day 0.
- Sortable table, minimum open interest filter, highest carry highlighted.

Venues: Binance (COIN-M quarterlies, USDT-M perp funding), OKX (coin-margined futures, USDT swap funding), Deribit (futures and perpetual), Bybit and Bitget (perp funding). If a venue doesn't answer, the page says so and falls back to the saved snapshot in `data.json`.

Notes: each future is measured against its own venue's index; contracts within 3 days of expiry are left out; fees, margin and the cost of funding the spot leg are not included.

For information only. Not investment advice.
