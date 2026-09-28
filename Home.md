# CWI Trust Verdict Checker

**Live:** https://cumulativewebinc.github.io/cwi-trust-verdict-checker/ · **Launched:** 2026-09-28 · **Repo:** https://github.com/CumulativeWebInc/cwi-trust-verdict-checker

Paste an agent's evidence — identity registrations, attestations, completed work, published verdicts — and get a **deterministic trust verdict**: a score with its evidence, or an honest **"insufficient data"**.

## How scoring works

1. **Only verified evidence counts.** Claimed, pending, and refuted items contribute zero; a disputed item blocks scoring until resolved.
2. **Self-assertion is discounted.** Evidence an agent issues about itself counts half; third-party and protocol-sealed evidence counts full.
3. **Sybil damping.** At most 2 verified items per identity cluster count per family — ten sock-puppet attestations don't beat one real one.
4. **Context gates.** Each context demands minimum verified evidence (e.g. agent-trust needs 3+ verified items across 2+ families, including ERC-8004 identity). Miss the gate → **insufficient data**, with the exact shortfall listed.

**Bands:** established ≥ 0.80 · emerging ≥ 0.60 · thin ≥ 0.40 · weak ≥ 0.20 · negligible below.

**Honesty clause:** the engine never invents a score. Thin evidence gets "insufficient data", never a number. Rules are published and spec-versioned — weights and thresholds change only with a spec bump, never ad hoc.

## Related

- x402 paid API (10 paid routes, 7 free-forever): https://cwi-x402-api-production.up.railway.app/pricing
- Program state: https://github.com/CumulativeWebInc/cwi-docs/wiki

*Last verified 2026-09-28 (EDT). Maintained by Cumulative Web Inc.*