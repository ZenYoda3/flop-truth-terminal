# FLOP Truth Terminal — Live Validator & Direct-Market Analytics

**Live terminal:** https://zenyoda3.github.io/flop-truth-terminal/

A public, zero-login, single-file analytics terminal for the **FLOP Testnet**, built strictly from public on-chain RPC state, public FLOPScan endpoints, public miner directories, and public BGP ASN lookups.

## What it shows

1. **Validator Seat Truth (1,000-Seat Genesis Race)**
   - Live finality signing share across all active Testnet validators against FLOP's **50% check threshold** (interactive 20-bin histogram + filterable leaderboard).
   - **Hosting provider concentration** against the **15% Testnet cap** and **10% proposed Mainnet cap (D-0507)**, with HHI and Nakamoto-33 decentralization metrics (raw DA IPs are discarded in memory after BGP ASN lookup and never stored or published).
   - Live Aleph committee rotation, reward-period payout, and on-chain campaign countdowns.

2. **Direct-Market Truth (100× vs 1× Fee Economics)**
   - Live `transactionPayment.nextFeeMultiplier` and exact `payment_queryFeeDetails` breakdown for `openChannel`, `timeout`, `finalize`, and `dropCapacityReservation` at live vs simulated `1×` fees.
   - Interactive **`Live 100× ↔ 1× Fee Cut`** efficiency frontier (`Settle Rate %` vs `Net G_n / FLOP`), session-size selector (`4 / 12 / 18 FLOP`), active model mix, and sortable fleet & miner tables with on-chain free capacity slots.

## Verification & privacy
- Single self-contained HTML (`index.html`, <500 KB, zero external JS/CSS/font CDNs).
- Every validator, miner, and fleet row links directly to `testnet.flopscan.io` for independent verification.
- Strictly public network data only — no wallets, logins, keys, or private operator state.

## License
Apache License 2.0. See [LICENSE](LICENSE).
