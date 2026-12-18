# Static Comparison Sites (Astro + Interactive Calculators)

Two fast, static comparison sites built with **Astro** and lightweight vanilla JS calculators (0 KB framework overhead).

## Live Projects

- **[GetAIVs](https://www.getaivs.com/)** — Side-by-side AI tool comparisons (pricing, limits, features) with interactive cost calculators.
  - Featured comparison: [ChatGPT vs Claude](https://www.getaivs.com/chatgpt-vs-claude/)
- **[FeesCompared](https://www.feescompared.com/)** — Crypto exchange & wallet comparisons (maker/taker fees, limits, security) with fee estimate calculators.
  - Featured comparison: [Binance vs Coinbase](https://www.feescompared.com/binance-vs-coinbase/)

## Architecture Highlights
- **100% Static Builds:** ~1.6s build time per site on Vercel.
- **Zero-Overhead Interactivity:** Inline vanilla JS calculators instead of heavy React/Vue islands.
- **SEO Structure:** Dynamic topic hubs (`/tags/[tag]/`) with build-time filtering against thin pages, canonical URLs, and `Article` JSON-LD.

## Write-up
- [Adding Interactive Fee & Cost Calculators to Static Astro pSEO Sites (Dev.to)](https://dev.to/574bzf2f6sart/adding-interactive-fee-cost-calculators-to-static-astro-pseo-sites-zero-framework-overhead-5007)
