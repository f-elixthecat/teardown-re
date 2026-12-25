# Findings — Variational funding-rate display (25 Dec 2026)
Sources: omni.variational.io header, variational.io, docs.variational.io/omni/trading/funding-rates, help.variational.io, local funding log/snapshot.

SEEN display: header "8hr Funding / Countdown" per-interval % + settlement countdown, beside mark/index/OI. No annualised in header; homepage no funding. Interval 1h-8h by market (match Bybit else Binance else 1h); mostly 4h/8h across ~598 markets.
SEEN mechanism: positive longs pay shorts. Dampened premium from impact bid/ask RFQ ($7,500 notional, base spread only) vs index, sampled 60s time-weighted, fixed interest 0.01%/8h, cap stated 2%/hour (docs example reads 2%/settlement, unresolved). Hourly field 0 in intervening hours, settles at window close.
SEEN structure: peer-to-peer pools, Omni counterparty always OLP sole maker RFQ no order book; funding settles user vs OLP, no crowd netting. Zero fees, revenue spread; true holding cost = spread + funding.
SEEN local: Daily 09:49 check, annualised, 7d avg, HL spread, sign-flip alerts; 24 Dec ETH +10.95% pinned, spread vs HL 0.0pp; 67.1% of perps pinned 10.95%.
INFERRED: premium = OLP quoted basis, dealer-set carry price not crowd imbalance. Display trap: mid-window hourly 0 understates carry; rate without interval meaningless; pinned rate without flag misleads. Annualisation is data-layer/third-party, not UI.
UNKNOWN: history UI (login-gated), predicted vs settled, annualised toggle, cap semantics, OLP internals, API basis comparability.

Score: Evidence 2/2, Labels 2/2, Spec 1.5/2, Ours 2/2, Usefulness 2/2 = 9.5/10. Weakest: spec, history UI unknown login-gated.
