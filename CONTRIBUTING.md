# Contributing Pricing & Rate-Card Corrections

Thank you for helping keep CostPicks's rate-card datasets accurate for developers and AI teams!

## What Qualifies as a Pricing Correction PR

- Official vendor tier price changes (monthly, annual, hourly, or pay-as-you-go rates)
- Changed included quotas (vCPU, RAM, NVMe storage, outbound egress/transfer pools, tokens, credits, workflow executions, or tasks)
- Changed overage multipliers or billing rules (e.g., per-GB egress rates, credit top-up pricing, seat fees)
- Deprecated, renamed, or newly launched self-serve plans

## How to Submit a Pull Request

1. **Verify against the official vendor pricing page:** Every change **must** cite an official `https://` vendor pricing or documentation URL (not a third-party blog post or rumor).
2. **Edit the relevant JSON file(s):**
   - Calculator tier tables, metered unit rates, and assumptions live in `data/calculator-rate-cards.json`.
   - Tracked product plans and normalized specifications live in `data/catalog-pricing-snapshot.json`.
3. **Keep currencies and billing terms explicit:**
   - Preserve exact currency (`USD` vs `EUR`) and billing term (`monthly` vs `annual` / multi-year commitment).
   - Do **not** replace standard list pricing with temporary one-off promo codes or unverified discount percentages.
4. **Keep this repository strictly affiliate-free:**
   - Never add referral codes, affiliate links, UTM tracking parameters, or coupon codes to any JSON or Markdown file.
5. **Include a clear PR description** using the checklist below.

## Pull Request Checklist

- [ ] Affected calculator or product slug (e.g., `automation-cost`, `contabo-cloud-vps-4`, `make-pro`)
- [ ] Official vendor source URL (`https://...`)
- [ ] Date observed (YYYY-MM-DD)
- [ ] Exact old value(s) vs. new value(s) and billing cycle
- [ ] Confirmed valid JSON (`jq . data/calculator-rate-cards.json` / `jq . data/catalog-pricing-snapshot.json`)

## Prefer Not to Open a PR?

You can also report a pricing or spec correction directly at [https://costpicks.com/contact](https://costpicks.com/contact) or email `editorial@costpicks.com` with the official pricing URL.
