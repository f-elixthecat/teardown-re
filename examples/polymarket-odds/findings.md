# Findings — Polymarket odds view (25 Dec 2026)
Sources: polymarket.com event/home, docs.polymarket.com prices-orderbook/fees/resolution/liquidity-rewards, local playbook/signal skill.

SEEN display: percent headline = cents price, share $0-1 pays $1/$0. Displayed = bid-ask midpoint, spread >$0.10 shows last trade. Multi-outcome = bundle of binary Yes/No books, percents need not sum cleanly. Volume prominent, liquidity less so. Chart time filters, order book behind, comments/top holders/activity, resolution source/rules shown.
SEEN mechanism: peer-to-peer CLOB, offchain match onchain settle, complete set mint/merge. Taker-only fee C*rate*p(1-p), peaks at 50%, geopolitics free. UMA optimistic oracle: $750 bond, 2h challenge, dispute escalates DVM vote; 50-50 outcome possible. Markets curated by team, users cannot create. Liquidity rewards quadratic near midpoint, daily.
SEEN local: Operator interest divergences + UMA, playbook mechanical arb dead, information arb edge; Gamma API money signal in signal_research_30d; Singapore close-only, research only never VPN-trade.
INFERRED: percent = consumer language, cents = trading language. Trust stack volume/chart/comments/holders/rules around one %. Odds quality subsidised by rewards; fee taxes disagreement at 50%. Near expiry odds price resolution-rule risk.
UNKNOWN: live JS layout depth/liquidity display, neg-risk details, proposer whitelist, dispute frequency official, fee docs vs help disagreement.
Score: Evidence 2/2, Labels 2/2, Spec 1.5/2, Ours 2/2, Usefulness 2/2 = 9.5/10. Weakest: spec, live UI layout not seen.
