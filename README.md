# Patent Quality vs. Patent Quantity

**Which better predicts future stock returns?**

ACCT3112 final project — Tang Jingcheng, Chen Tse Kin, Xue Zixuan · 26 November 2026

---

## What this is

An empirical asset-pricing study of whether corporate innovation predicts equity returns, and
whether the market prices patent *quantity* differently from patent *quality*.

Patent counts are easy to observe and widely used by investors; quality measures such as forward
citations and originality are costly to evaluate. If the market leans on counts, firms holding
high-quality patents may earn returns that a standard risk model cannot explain — the
**innovation mispricing** hypothesis.

## Research questions

| | Question |
|---|---|
| RQ1 | Do firms with more patents earn higher future stock returns? |
| RQ2 | Does patent quality predict returns better than patent quantity? |
| RQ3 | Do high-quality patent portfolios earn risk-adjusted abnormal returns? |
| RQ4 | Does the relation differ across industries? |

## Data and method

- **Patent data** — counts, forward citations and originality measures, matched to firm identifiers.
- **Returns and market data** — annual stock returns, market capitalisation, book-to-market and
  control variables.
- **Fama–French three factors** — used for risk adjustment of portfolio returns.
- **Methods** — panel regressions with firm characteristics as controls, nested-model comparison on
  a common sample, quintile portfolio sorts with FF3-adjusted alphas, and within-industry
  estimation with direct tests of cross-industry differences.
- **Tooling** — R (data cleaning, estimation, tables). The report is an R Markdown document knitted
  to a self-contained HTML page.

## Viewing the report

The full report is a single self-contained HTML file:

- **Live:** https://andychen050724-cyber.github.io/final-project/
- **Local:** open `index.html` in any browser — no server, no dependencies (all figures and tables
  are embedded).

## Repository layout

```
index.html      the full report (self-contained HTML, all figures embedded)
README.md       this file
```

## Limitations

Fiscal-year accounting variables are matched to calendar-year returns, and exact reporting release
dates are not observed, so some controls may not have been public at the start of the return window.
The FF3 adjustment also leaves residual exposure to omitted risk factors. Results are mixed and are
reported as such.