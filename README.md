# CostPicks Open Pricing Rate Cards & Benchmarks

Transparent, version-controlled rate-card JSON tables, calculator assumptions, and hidden-overage benchmarks powering [CostPicks](https://costpicks.com).

Static vendor pricing pages frequently hide how outbound bandwidth egress, per-seat workspace rules, structured-JSON scraping multipliers, per-step workflow billing, or bring-your-own LLM/TTS costs scale in production. This repository publishes the exact deterministic rate cards and catalog snapshots behind our calculators so developers can audit the math and submit pull requests whenever a vendor changes a tier.

## Live Interactive Calculators

- **Cloud & App Hosting Cost Calculator:** [https://costpicks.com/calculators/cloud-hosting-cost](https://costpicks.com/calculators/cloud-hosting-cost) ([Markdown](https://costpicks.com/calculators/cloud-hosting-cost.md))
- **AI Credit Burn & Dev Stack Estimator:** [https://costpicks.com/calculators/ai-credit-burn](https://costpicks.com/calculators/ai-credit-burn) ([Markdown](https://costpicks.com/calculators/ai-credit-burn.md))
- **Workflow Automation Cost Calculator:** [https://costpicks.com/calculators/automation-cost](https://costpicks.com/calculators/automation-cost) ([Markdown](https://costpicks.com/calculators/automation-cost.md))

## Live Production Endpoints

- **Site Home:** https://costpicks.com
- **2026 Cloud & AI Pricing & Overage Report:** https://costpicks.com/benchmarks/cloud-ai-pricing-overage-report
- **Live Overage Benchmark JSON (with 90-day observed price history):** https://costpicks.com/data/benchmarks/cloud-ai-pricing-overage.json
- **Live Overage Benchmark Markdown:** https://costpicks.com/benchmarks/cloud-ai-pricing-overage-report.md
- **Live Open Catalog JSON (20 tracked tools):** https://costpicks.com/data/catalog.json
- **Editorial Policy & Verification Methodology:** https://costpicks.com/editorial-policy

## Repository Contents

| Path | Description |
| :--- | :--- |
| `data/calculator-rate-cards.json` | Deterministic pricing tiers, metered unit rates, defaults, presets, and official source URLs for all 3 CostPicks calculators. |
| `data/catalog-pricing-snapshot.json` | Public normalized specs and official self-serve pricing tiers for tracked tools (zero affiliate links or tracking params). |
| `data/overage-benchmark.json` | Structured JSON output of the 2026 Cloud & AI Pricing & Overage benchmark scenarios. |
| `benchmarks/2026-cloud-ai-pricing-overage-report.md` | Full Markdown version of the 2026 Cloud & AI Pricing & Overage report. |
| `CONTRIBUTING.md` | Step-by-step instructions for submitting a pricing-tier or formula correction pull request. |
| `LICENSE` | MIT License for all open rate-card data and report snapshots in this repository. |

## Methodology & Disclosure

- **Deterministic math only:** Every calculator output and benchmark scenario is computed deterministically in TypeScript from published self-serve vendor rate cards.
- **Not synthetic speed benchmarks:** Unless explicitly labeled as a hands-on hardware or live API benchmark, these snapshots represent deterministic rate-card models paired with sampled official pricing-page checks.
- **Clean open data:** This repository contains **only official vendor pricing URLs**—zero affiliate URLs, zero coupon codes, and zero tracking parameters. On `costpicks.com`, some outbound vendor CTAs use disclosed affiliate links.

## Spot an Outdated Pricing Tier?

Vendor pricing changes fast. If you notice an outdated tier, quota, egress fee, or credit multiplier, please open a Pull Request following [`CONTRIBUTING.md`](./CONTRIBUTING.md) with a link to the official vendor pricing page, or report a correction via [`costpicks.com/contact`](https://costpicks.com/contact).
