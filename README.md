# Global Workforce Grid

**The World's Most Connected Talent Grid** — a single-page website with an interactive Talent Market Intelligence platform covering 190+ roles across 15 industries.

The entire site is one self-contained file, `index.html`. The logo and globe artwork are embedded, so there are no other files to upload. The only external requests are Google Fonts (Inter, Space Grotesk, JetBrains Mono). If those can't load, the page falls back to system fonts.

---

## What's on the page

| Section | Anchor | Description |
|---|---|---|
| Navigation | — | Logo, section links, Sign In, Get Started (jumps to the Platform). Collapses to a menu on mobile. |
| Hero | `#top` | Headline, "Explore the Platform" button, open-data value statement with disclaimer link, and an animated dashboard preview. |
| Stats strip | — | Headline figures (cities, roles, shortlist time, passive talent share). |
| Solutions | `#solutions` | Six service cards. |
| Industries | `#industries` | 15 industry cards with workforce profiles. Clicking one runs a market analysis for that whole industry. |
| Platform | `#platform` | Interactive Talent Market Intelligence search and Command Center (see below). |
| Global Talent | `#global` | Passive-talent network overview. |
| Enterprise | `#enterprise` | Enterprise, security and reporting cards. |
| Footer | `#resources` / `#company` | About text, links, full informational-use disclaimer, privacy and cookie links. |

---

## Talent Market Intelligence

### How to use it
1. Type a city or metro area. Autocomplete covers about 90 cities across the Americas, EMEA and APJ.
2. Type or pick a role. The type-ahead list has 190+ roles grouped by industry, plus a cross-industry Executive Leadership group and All Roles. Each industry also has an "All [industry] roles" option. Typing an industry name shows that whole group.
3. Click **Analyze Market** or press Enter. You can also use one of the quick-search chips.

A city that isn't in the benchmark set still returns results. It uses the regional emerging-market baseline and the page says so.

### Industries covered
1. Technology, Software & Cybersecurity
2. Financial Services, Banking & Fintech
3. Healthcare, Biotech & Life Sciences
4. Manufacturing & Industrial Solutions
5. Aerospace, Aviation & Defense
6. Retail, Wholesale & E-Commerce
7. Logistics, Courier & Marine Operations
8. Hospitality, Food Services & Tourism
9. Marketing, PR, Media & Entertainment
10. Consulting & Professional Services
11. Education & EdTech
12. Energy, Chemicals, Mining & Water/Waste
13. Agriculture, Food & Beverage
14. Construction & Real Estate
15. Care, Social Services & Telecommunications

Each industry has its own role list, demand weighting by market tier, work-mode profile (remote / hybrid / on-site), in-demand skills and representative hiring companies.

Roles come in three types, which change how results are shown:
- **Executive:** pay bands by company size (large enterprise, mid-market, growth / PE-backed) with equity.
- **Professional:** Lead, Senior and Mid-level bands.
- **Frontline / hourly:** Supervisor, Experienced and Entry bands, annualized. These roles also get frontline perks (scheduling, shift pay), a mostly on-site work mode, and hiring-speed recommendations.

### Results
- **Market stats:** market type (tier), open positions, passive talent %, average days open.
- **Job demand** bar chart: by role within the selected industry, by industry for All Roles, or by function for executive roles. Shown next to a **Talent Availability** chart.
- **Industry context** card describing the selected industry's workforce model.
- **Salary Benchmarks:** entry, mid, senior/high and equity ranges per level, in USD, adjusted by city multiplier.
- **Top Hiring Companies** for the selected industry (or the market tier for technology and executive roles).
- **Work Mode Preferences** donut (remote / hybrid / in-office).
- **What Employees Want:** top perks by importance.
- **Insights strip:** Hiring Difficulty, Grid Advantage, Time to Hire.

### Talent Market Command Center (7 tabs)
| Tab | What it shows |
|---|---|
| Overview | Talent pool, open roles, median comp, hiring difficulty, availability, days to fill, opportunity-score gauge. |
| Compensation | P25 / P50 / P75 ranges by level, comparison to the US national baseline, target bonus, comp index. |
| Competitor Radar | Radar chart scoring the top five competing employers on six attributes. Click a name to highlight it. |
| Skills | In-demand skills with a demand index and scarcity rating. |
| Geography | Comparison markets with pool, P50 and opportunity score. Click a city to re-run the analysis there. |
| Strategy Simulator | Sliders for offer percentile, office days, time-to-offer and equity. Predicts acceptance rate, pool reach, time to fill and base pay. |
| Recommendations | Prioritized hiring actions generated from the market data. |

---

## Data and disclaimer

The Global Workforce Grid does not use proprietary information. Market figures are modeled from open-source, publicly available data, such as government labor statistics, public salary-transparency sources and published industry reports. Where public data is limited, figures are estimated.

All content is provided **for informational purposes only** and is not legal, financial, compensation or employment advice. The full disclaimer appears in the footer and in the Disclaimer window on the site.

### Updating the data
All market data lives in the `MI_DATA` object inside the `<script>` block of `index.html`:

| Key | Contents |
|---|---|
| `salaries` | Salary bands by role family (`ceo`, `cto`, `cfo`, `cro`, `chro`, `ai`, `swe`, `legal`, `it`, `all`), in $K at the US national baseline |
| `cities` | `"city": [multiplier, tier, display name, region]` |
| `demand` | Openings, growth, average days open and passive % by tier (1 to 3) |
| `topCompanies` | Representative employers by tier |
| `workMode` | Remote / hybrid / office split by tier |
| `perks` | Top employee perks by tier |
| `skills` | In-demand skills by role family (`h` = high, `m` = moderate, `l` = low scarcity) |

Industries and their roles live in the `IND` object, just after `MI_DATA`. Each industry has:

| Field | Contents |
|---|---|
| `n`, `s`, `d` | Full name, short name, workforce description |
| `share` | Demand weight in tier 1, 2 and 3 markets |
| `wm` | Baseline `[remote, hybrid, on-site]` % |
| `skills` | `[skill, demand index, scarcity]` |
| `cos` | Representative employers (`null` uses the market-tier list) |
| `roles` | `[title, type, US national mid salary in $K, demand weight]`. Type is `x` (executive), `p` (professional) or `f` (frontline). Roles that reuse a core salary family are written `[title, null, 0, weight, familyKey]`. |

To add a role, add a line to that industry's `roles` list. It appears in the search box, the industry card count and the role totals automatically. The cross-industry executive roles are in `EXECS`. The comparison cities on the Geography tab are listed in the `GEO` array.

---

## Cookies and privacy

- A consent banner appears on the first visit with three options: Accept all, Reject non-essential, or Manage preferences.
- **Categories:** Strictly necessary (always on), Functional, Analytics, Marketing.
- **Where choices are stored:** in the visitor's browser (`localStorage` key `gwg_cookie_consent_v1`). Visitors can change them any time via **Cookie Settings** in the footer.
- **US privacy opt-out:** turning off Marketing also opts the visitor out of the "sale" or "sharing" of personal information under US state privacy laws such as the CCPA/CPRA. Browsers that send a Global Privacy Control (GPC) signal are opted out of marketing automatically.

### Adding analytics or marketing tags
Put tag code inside these two functions in `index.html` so it loads only after the visitor consents:

```js
function activateAnalytics(){ /* analytics tag here */ }
function activateMarketing(){ /* marketing / ad tags here */ }
```

---

## Before going live

- [ ] **Sign In:** it currently shows a short message. Point it to the client portal once one exists.
- [ ] **Analytics and marketing tags:** add them to the consent functions above if needed.
- [ ] **Legal review:** have counsel review the disclaimer and the Privacy & Cookie Policy wording.
- [ ] **Data refresh:** review the `MI_DATA` figures periodically. The source note on the page says "Updated Q4 2026."

---

## Hosting

The site is static, so any static host works.

**GitHub Pages**
1. Create a repository and add `index.html` (and this `README.md`) to its root.
2. Go to **Settings → Pages**, set the source to the `main` branch, root folder, and save.
3. The site goes live at `https://<username>.github.io/<repo>/`. You can add a custom domain under the same Pages settings.

**Other options:** Netlify or Cloudflare Pages (drag and drop the file), or any web server.

## Browser support

Current Chrome, Edge, Safari and Firefox on desktop and mobile. The layout is responsive down to phone widths of about 360px.

---

© Global Workforce Grid. All rights reserved.
