# Findings — liquidate.fun AI inference through data (25 Dec 2026)
Sources: liquidate.fun/, /about, /data/access/ public reads. ChatGPT share evidence: text fetch shell only, live-browser read pending.

SEEN: No own AI analyst; user's Claude/ChatGPT/Cursor connects via personal MCP address/key or JSON API/OpenAPI, AI picks tools and cross-checks, answers open with data-read timestamp.
SEEN: 93 tools all tiers: market/scan, liquidation heat/clusters/levels (~920 perps), walls/depth/order books (1s, ~40 books CLOBr), history/odds/after with case counts, flow/cascades/moment rewind, position stress-test, carry/options/macro/ETF/news, deep Hyperliquid account-level (forced vs TWAP vs chosen, holders, stops).
SEEN: Heat = estimate rebuilt 1/min from OI/leverage, multiple models, checked vs confirmed liquidations; confirmed prints Binance/Bybit/OKX/HL, estimated marked separate. Cover ratio = resting orders in path / cluster size; >=1.05 absorbable, <0.95 cascade risk.
SEEN: Pricing $19/30d 2k calls/day, $99/yr 6k/day, $350 lifetime 10k/day, 120/min, all tools. Solana wallet USDC/SOL/RUSH, wallet=account, sign message not transaction, key in connector address, sharing=withdrawn. Free lifetime SatRush miners >=$50k volume.
SEEN: Disclaimer not advice; cold probe quoted 9/10 richness, predictive edge unproven, 82% BTC armed clusters gone before price reached (30d).
INFERRED: Value = structured cross-checkable dataset + tool design + historical base rates; reasoning is user's AI. Patterns: decomposition before interpretation; normalise vs own history with sample size; adversarial position review.
UNKNOWN: Model formulas/error rates, independent accuracy/uptime/latency, operator/jurisdiction/refund/SLA, lifetime limits, Muse compatibility, actual quality without key, ChatGPT share contents.

Evidence read (live browser, 25 Dec 2026): ChatGPT share "Evaluate Trading Data", Nov 19-20 2026 examples. Connector already available in that chat, no setup shown. Richness 9/10, edge unproven. Key numbers: BTC cluster cover bands breach/cascade rates with n; 82% of 1,811 clusters disarmed without price reaching; estimated vs actual liquidations ~2-4% within 45s in samples; HL ledger lag ~22min, 5m history lag ~86min; ANT coverage inconsistency. Six playbooks proposed; conclusion: best for avoiding bad trades, validate cascade continuation + exhaustion reversal first.

Score: Evidence 2/2, Labels 2/2, Spec 1.5/2, Ours 1.5/2, Usefulness 1.5/2 = 8.5/10. Weakest: spec/ours not yet build-tested.
