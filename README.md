# Mountain Biking & Inflation

Interactive dashboard comparing bicycle and sporting-goods price trends against overall US
inflation, built from public BLS, BEA, FRED and Eurostat data. Part of the
[Post Millennium Renaissance](https://www.postmillenniumrenaissance.com/) tool suite.

**Live:** <https://postmillennium-mtb.github.io/MTB-inflation/>
**Embedded at:** <https://www.postmillenniumrenaissance.com/MTB-inflation/>

A personal educational project. It is not purchasing advice or financial advice.

## What's inside

Seven tabs, all driven by one dataset. Each opens with a one-to-two sentence "In plain English"
takeaway built from the data on that tab.

| Tab | What it shows |
|---|---|
| **Annual % Change** | Year-by-year inflation, US CPI vs. the BLS bicycle CPI, plus the spread between them. Play sweeps the chart left to right. |
| **Cumulative Index** | Both series compounded forward from a 2000 = 100 baseline, plus long-run (1978 on) figures |
| **COVID Era** | A 2017–2025 zoom-in with COVID, peak and bust markers, and a timeline of the tariff / freight / demand events behind them |
| **Key Findings** | Six written findings, each tagged with how it is supported (see "Claim tiers"), plus a comparison table |
| **Compare** | 10 adjacent series as scorecards; the price series can be re-indexed to any base year and ranked in a bar chart. Spending and volume series are shown as scorecards but flagged "not a price" and left out of the price comparison |
| **Affordability** | Hours of work to buy a bike (entry / mid / premium), a calculator for your own hourly wage, a year-by-year table. The price-basis switch (MSRP, −15%, −30% from 2023) is a what-if, not observed transaction data |
| **Correlation** | Correlation matrix across categories, an "Exclude COVID years" switch, faded light-italic cells where the coefficient cannot be told from zero at 95%, a click-through scatter |

### Sharing a view

The **LINK** button copies the address of the PMR page plus a `#fragment` describing the view
(tab, comparison series, base years, COVID switch, price basis, wage), e.g. `#tab=correlation&excovid=1`.
Add a shareable setting with one entry in `SHARE_PARAMS`.

The page also reacts when the fragment changes while it is open:

- `hashchange` (someone edits the address, or the page is opened standalone);
- `postMessage({ type:"pmr-hash", hash:"tab=compare&base=2019" })` from the PMR wrapper, honoured
  only from the origins in `SITE.pmrOrigins`. Today the wrapper forwards the fragment once, at load;
  this is the hook if it should forward later changes too.

Inside the iframe the browser's address bar belongs to the parent page, so the tool only ever
rewrites its own address relatively. The PMR wrapper's `<iframe>` carries
`allow="clipboard-write"` so the button can use the modern copy method; on a site that frames the page without it, the button falls back to an older copy method that still works.

## Data source and confidence

**Method (the same for every series).** Annual value = the average of the calendar year's monthly
values, kept only if at least 11 of 12 months exist (10 for 2025: October and part of November 2025
were never published because of the federal-shutdown collection gap). A year that fails the test is
left blank on purpose, a gap rather than a guess; the charts bridge it. Series were last re-read from
their sources in December 2026 (`SITE.checkedOn`).

| Series | ID | Source |
|---|---|---|
| US All-Items CPI | [FPCPITOTLZGUSA](https://fred.stlouisfed.org/series/FPCPITOTLZGUSA); levels from CPI-U (CUUR0000SA0) | World Bank / BLS via FRED |
| Bicycle CPI ("Sports vehicles incl. bicycles") | CUUR0000SERC01 | BLS |
| Admission to sporting events CPI | CUUR0000SS62032 | BLS |
| PPI: Sporting & Athletic Goods Mfg | [PCU339920339920](https://fred.stlouisfed.org/series/PCU339920339920) | BLS via FRED |
| PPI: Golf Equipment | [PCU3399203399204](https://fred.stlouisfed.org/series/PCU3399203399204) | BLS via FRED |
| PPI: Sporting Goods Retailers | [PCU451110451110](https://fred.stlouisfed.org/series/PCU451110451110) | BLS via FRED |
| PCE: Sporting Equipment Spending ($) | [DSPGRC1A027NBEA](https://fred.stlouisfed.org/series/DSPGRC1A027NBEA) | BEA via FRED |
| PCE Price Index: Sports & Recreation | [DODRRG3A086NBEA](https://fred.stlouisfed.org/series/DODRRG3A086NBEA) | BEA via FRED |
| PCE Price Index: Other Sporting Goods | [DORIRG3A086NBEA](https://fred.stlouisfed.org/series/DORIRG3A086NBEA) | BEA via FRED |
| Real PCE: Sporting Equipment | [DSPGRX1A020NBEA](https://fred.stlouisfed.org/series/DSPGRX1A020NBEA) | BEA via FRED |
| Average hourly earnings (wages) | AHETPI | BLS via FRED |
| EU sport equipment (HICP) | Eurostat CP0932 | Eurostat |
| Aluminum mill shapes PPI (optional "Compare with" series) | [WPU102501](https://fred.stlouisfed.org/series/WPU102501) | BLS via FRED |
| Aluminum ingot price (optional "Compare with" series) | [PALUMUSDA](https://fred.stlouisfed.org/series/PALUMUSDA) | IMF via FRED |
| Spectator-sports price index (optional "Compare with" series, 2020–2025 only) | [DSPERG3A086NBEA](https://fred.stlouisfed.org/series/DSPERG3A086NBEA) | BEA via FRED |

The optional "Compare with" series (steel, aluminum, titanium, footwear, new and used vehicles,
durables, import prices, rubber and plastics, recreation CPI, wages ECI and others) each name their
own ID beside their entry in `EXTRA_SERIES`.

### Confidence tiers (lines, chips and scorecards)

- **Exact** (solid line on the Compare chart): published values, or annual averages computed from the monthly source data.
- **† Approximate:** annual averages approximated from monthly data.
- **‡ Estimated:** shape or earlier years estimated, not read from a source series.
- **§ Modeled** (dash-dot line): published by an agency, but built by its own model or imputation rather than a direct price survey.

After the December 2026 re-read every series in this file is graded Exact, with two exceptions. The
BEA spectator-sports series is § Modeled (see below). **The bike-MSRP ladder
behind the Affordability tab is the other exception: it is this tool's own ‡ estimate of representative
model-class prices (entry hardtail, mid-range full-suspension, premium enduro), not a price index, and
not taken from a published series.** Where a sentence quotes it, the sentence says so.

### Claim tiers (Key Findings)

- **● Computed from the series on this page:** the figures are inserted from the data (`{tokens}`), so the sentence cannot drift from the chart.
- **◐ Reported figure:** a dated figure from a named report or article; the link is on the card.
- **○ This tool's own estimate, not sourced.**

### Known data limits

- 2025 is a partial-year average for US CPI and bicycle CPI (11 months) and sporting-event tickets (10 months). For US CPI, filling the missing October with September's or November's level would move the 2025 change from +2.63% to +2.69–2.71%, so the gap is under 0.1 point. I could not measure the same sensitivity for the bicycle index (its monthly series was not available to check).
- Sporting-event tickets: 2020 is blank (not published) and 2021 is a two-year change. BEA's spectator-sports price index is offered as a separate § Modeled series for 2020–2025 only. Through 2019 it matches the BLS series to within a few hundredths of a point (it appears to be built from it), so earlier years would add no information. Its 2020 figure (+6.05%, a year with almost no fans in venues) is BEA's model, and it differs from BLS in later years (2023: +3.5% against +8.3%), so it is a comparison, not a replacement. It is left out of the Correlation tab (six years).
- Golf PPI: 2014 and 2017 are blank (too few published months).
- Aluminum: the tool's earlier aluminum PPI (sheet and strip, WPU10250105) stopped in September 2023, so the series is now the broader mill-shapes PPI (WPU102501), which is still published. Over 2006–2022 the two moved the same direction in all 17 years (correlation of yearly changes 0.99; the new one's moves are on average 1.7 points smaller), so the history reads the same. A separate "Aluminum Ingot Price (LME, IMF)" series is a different measure, the raw-metal price: over 2000–2025 it moved the same direction as the mill-shapes PPI in 24 of 26 years (correlation 0.88) but about twice as far.
- Wages: the 2025 average ($31.34) is deliberately not used because the MSRP ladder has no 2025 row; the calculator opens on the 2024 average.
- Long-run figures (1978 to 2025) use CPI-U and the bicycle index annual averages; Finding 01 and the Cumulative Index long-run card are computed from them.
- 2026 bicycle CPI months (January–November) appear in Finding 05 as a monthly series, not as an annual average.
- The "median wage" calculator preset ($23.80, the all-occupations median hourly wage in BLS OEWS, May 2024) was confirmed in December 2026 against the BLS May 2024 release as quoted by a search engine; the BLS table itself could not be opened from the build environment. It is consistent with the release's mean annual wage of $67,920.
- External links were re-checked in December 2026 and all 23 opened. thebikeshoplist.com dropped one connection attempt from the build environment but otherwise returned the expected article, so treat it as occasionally slow, not dead.

### On the headline "US CPI since 2000" figure

Header cards, Cumulative Index cards and Finding 01 all use the newest year both series share
(`TOTALS.endYear`), so the comparison is like with like. "Base year = 100" means the level at the END
of the base year, and only later years' changes are compounded.

## What this tool does not do

- It is not a price index for mountain bikes. The BLS series covers all bicycles, budget bikes included; the MSRP ladder is an estimate.
- It does not show what people actually paid. MSRP is not a transaction price, and the −15% / −30% switch is a scenario.
- It does not forecast.
- Correlation is not causation, and with 17–26 annual points per series a few pairs will look related by chance.
- It does not adjust for quality: a 2024 premium bike is better than a 2005 one in ways a price series cannot show.

## Reporting a mistake, and contact

Open an issue: <https://github.com/postmillennium-MTB/MTB-inflation/issues>. Name the tab, the figure
and the source you think says otherwise. Corrections are noted in the commit history.

## License

© 2026 Post Millennium Renaissance. All rights reserved. Patent documents and third-party images are not covered.

Earlier copies: versions of this repository published before this notice were offered under the MIT License. Copies already obtained under that license keep the rights it gave them.

See [LICENSE](LICENSE). The notice covers this repository's code and text. The underlying
figures come from BLS, BEA, FRED and Eurostat and remain subject to those sources' own terms; the
Chart.js library and Google Fonts that the page loads have their own licenses.

## Runtime dependencies

The tool is one file with no build step. Two outside files are loaded at run time, both deliberate
exceptions to the "zero dependencies" rule:

1. **Chart.js 4.4.1** (every chart). Loaded from cdnjs with an `integrity=` hash (a swapped or altered
   file is refused). If cdnjs fails, the same release loads from jsDelivr under its own hash (that file is a
   different build). If both fail, each chart shows a one-line notice and everything else (numbers,
   tables, cards, links, calculator) keeps working.
2. **Google Fonts** (IBM Plex Mono, Oswald), via `<link>`. If they fail the page falls back to Courier
   New and the system sans-serif: same layout, different letterforms.

**Upgrading Chart.js:** change the version in both URLs and recompute BOTH hashes:

```
curl -s <url> | openssl dgst -sha384 -binary | openssl base64 -A     # prefix the result with sha384-
```

The jsDelivr URL must be the package file `dist/chart.umd.js` (its `.min.js` has a different hash).

## How the file is organised

The first comment in `index.html` is a file map; search for an ALL-CAPS label to jump to a section.

| Search for | What's there |
|---|---|
| `THEME ENGINE` | `PALETTE` (accents) and `THEMES` (surfaces); every colour comes from here |
| `READABILITY ENGINE` | Measures contrast and keeps muted and accent text readable on every theme |
| `STYLES` / `ADDED LAYERS` | The stylesheet; the added layers cover focus, motion, phone and print |
| `MARKUP` | Header, tab strip, seven tab panels (`tab-0` … `tab-6`), footer |
| `DATA` … `END OF DATA` | `SITE`, `CONFIG`, every series, registries, findings, events, header cards |
| everything below `END OF DATA` | Logic: helpers, derived series, `{token}` filler, state, shared chart builders, `TAB 0` … `TAB 6`, tab nav, share links, page initialisation, printing |

### Colours and themes

Accent colours are for lines, fills and borders. For **text** use the text-safe version: `var(--ink-orange)`
in CSS, `inkOf(PALETTE.orange)` in JavaScript. A theme change rebuilds the visible tab (the others when
next opened) so every colour is read fresh.

**To add a theme:** add one entry to `THEMES`. The header dots and the contrast fixes follow.

### Adding a tab

1. Add `<section class="tab-panel" id="tab-7">` in MARKUP.
2. Write `initTab7()`.
3. Add one entry to `TAB_CONFIG` (`title`, `slug`, `panelId`, `init`, `takeaway`). Nav, lazy loading, ARIA roles and share links read from it.

### Adding a chart

Use `makeLineChart` / `makeBarChart` and pass `alt:` so the canvas gets a text description built from the data.

### Adding a series or a claim

Add one entry to `EXTRA_SERIES` (a "Compare with" chip and a Correlation row appear). For a sourced claim add
an entry to `FINDINGS` or `EVENTS`, using `{tokens}` for every figure the data can supply.

### Updating for a new year

Follow the checklist at the top of the DATA block (new year in every series, raise `CONFIG.compareLatestYear`
and the `LONG_RUN` anchors, set `SITE.checkedOn` / `SITE.dataThrough`, re-read every dated fact). Charts, tables,
scorecards, header cards and `{token}` prose follow from there.

## Accessibility and phones

Tabs are a WAI-ARIA tablist (arrow keys, Home, End). Charts carry a text description. Controls are at least
40px tall on phones (the three theme dots are 26px drawn with a 46px tappable area). Text is never below 10px,
and measured contrast is at least 4.5:1 on all three themes (checked in a browser on every tab). Known limits:
correlation-matrix cells respond to mouse and touch only, and chart tooltips are not keyboard-reachable. The
stylesheet is desktop-first with phone overrides, the reverse of the PMR standard; converting it would touch the
whole file, so it has not been done.

## Working with Claude on this file

Jon edits through GitHub's web editor and pastes whole files, so changes are delivered as the complete
`index.html`. Ask for the PMR build standard to be applied; keep data above `END OF DATA`, logic below; never add
a number that cannot be traced to a source.

## Deploying

Commit `index.html` to `main`: GitHub Pages serves from it. No build step.

```
MTB-inflation/
├── index.html            everything: data, styling, charts, seven tabs
├── LICENSE
├── favicon.ico
├── favicon-32x32.png
├── apple-touch-icon.png
└── README.md
```
