# Nickel, Materials Data Series #6

An interactive data dashboard and LinkedIn carousel on the metal caught between two eras: the stainless steel it has always made, and the EV batteries it now powers. Plus the fastest resource takeover in modern mining, Indonesia.

Part of my Materials Data Series, where I take one material at a time and tell it as a materials engineer who works in data. Steel, aluminium, copper, rare earths and lithium came first. Cobalt is next.

**Live dashboard:** _(deploy `index.html` to Netlify/GitHub Pages)_

---

## What's inside

| File | What it is |
|------|-----------|
| `index.html` | Interactive Chart.js dashboard, 5 tabs: Production & Geography (with a highlighted world map), What 3.6 Mt Looks Like, Two Nickels, The Indonesia Story, Why It Matters |
| `fetch_data.py` | Reproducible Python pipeline that compiles the cited figures into `data/*.csv` |
| `data/*.csv` | Tidy datasets (production, Indonesia's rise, class split, demand, trend, price, metals comparison, content, processing, scale) |
| `carousel/index.html` | 9-slide LinkedIn carousel (1080x1080) |
| `Nickel_Materials_Carousel.pdf` | Exported carousel, ready to upload |
| `linkedin-post.txt` | Post caption, with LinkedIn document title and GitHub slug at the top |

## Reproduce the data

```bash
python fetch_data.py      # writes data/*.csv
```

The dashboard embeds the same numbers in JS so it runs from `file://` with no server. `fetch_data.py` documents where each figure came from and keeps it reproducible.

## What the data shows

- The world mines **~3.6 Mt** of nickel a year, the #4 metal. **Indonesia alone is 61%**, up from about 8% in 2015.
- **Two nickels:** Class 2 (cheap, for stainless, ~54%) and Class 1 (high-purity, the only kind batteries can use, ~46%). About **70% of demand is stainless steel**; batteries are the fast-growing slice.
- **The takeover:** Indonesia banned raw-ore exports in 2014 to force onshore smelting. It worked, but the smelters came with Chinese money, and **Chinese firms now run ~72% of Indonesia's refining**. The ore is Indonesian; the chain runs through China.
- **The crash:** the flood of supply pushed LME nickel down **~40% to a four-year low**, shutting higher-cost mines elsewhere.
- **Scale:** ~115 kg/second, ~90 million EV batteries' worth a year, but 70% becomes the stainless steel around you.

## Sources

USGS Mineral Commodity Summaries 2025 (mine production) · INSG World Nickel Factbook (grades, demand) · IEA (battery demand) · LME via Fastmarkets and Nasdaq (prices) · Benchmark Minerals.

Output in kt and Mt of contained nickel. Class and end-use shares are 2024 estimates; prices are approximate annual averages. Figures rounded and attributed.

---

*Built by Ibtisam Ahmed Khan · June 2026 · [linkedin.com/in/ibtisam-ahmed-khan](https://linkedin.com/in/ibtisam-ahmed-khan)*
