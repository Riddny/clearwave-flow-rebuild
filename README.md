# Growth Audit — Clear Wave

**Live:** https://riddny.github.io/clearwave-flow-rebuild/ · prototype: https://riddny.github.io/clearwave-flow-rebuild/?view=proto

Clear Wave's ads promise one thing: water (or dust) out of the speaker. The first launch never asks what is wrong, so every install meets the same "Choose your plan". This audit rebuilds the first launch in Clear Wave's own design: one question after the welcome, and every screen after it answers that question. Three phones side by side: an install from the water ad, one from the dust ad, and one from the App Store.

## The five ideas

| # | Idea | Screen | Expected impact |
| :-- | :-- | :-- | :-- |
| 1 | Ask what's wrong, then name it on the paywall | Paywall | CR +15–20% |
| 2 | Let the wait read their answer back | Loader | CR +10–15% |
| 3 | Put your rating next to the price | Paywall | CR +10–15% |
| 4 | Say what six months saves (₪3.84 a week, save 89%) | Paywall | ARPU +10–15% |
| 5 | Name the three free days on the button | Paywall | CR +3–8% |

Closing the paywall ("Limited version ›") goes straight into the app, on the tab that matches the answer. There is no second paywall.

## Grounding

Screens, copy, artwork and prices come from the Clear Wave iOS app as recorded on the Israeli App Store (3-day free trial then ₪34.90 a week, or ₪99.90 for 6 months). The rating (4.6 from 38K), US prices and English screens come from the US App Store listing. Ads come from the CLEAR WAVE - APP page in the Meta Ad Library. Savings arithmetic: 26 × ₪34.90 = ₪907.40; ₪99.90 ÷ 26 = ₪3.84 a week; 1 − 99.90 ÷ 907.40 = 89%.

*Impact ranges are Adapty's expected effect from teardowns and A/B tests across subscription apps — not measured lift for Clear Wave.*

## Run locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000/.

Prepared by Adapty · [Book a demo](https://calendly.com/d/cty4-37z-zqj)
