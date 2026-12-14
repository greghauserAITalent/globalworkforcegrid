# Global Workforce Grid

**The World's Most Connected Talent Grid** — a single-page website with an interactive Talent Market Intelligence platform covering 190+ roles across 15 industries.

The entire site is one self-contained file, `index.html`. The logo and globe artwork are embedded, so there are no other files to upload. The only external requests are Google Fonts (Inter, Space Grotesk, JetBrains Mono). If those can't load, the page falls back to system fonts.

---

## What's on the page

| Section | Anchor | Description |
|---|---|---|
| Navigation | — | Logo and section links. Collapses to a menu on mobile. |
| Hero | `#top` | Headline, "Explore the Platform" button, open-data value statement with disclaimer link, and an animated dashboard preview. |
| Stats strip | — | Headline figures (cities, roles, shortlist time, passive talent share). |
| Solutions | `#solutions` | Six service cards. |
| Industries | `#industries` | 15 industry cards with workforce profiles. Clicking one runs a market analysis for that whole industry. |
| Platform | `#platform` | Interactive Talent Market Intelligence search and Command Center (see below). |
| Enterprise | `#enterprise` | Enterprise, security and reporting cards. |
| Feedback | `#feedback` | Overall rating, review form and public review wall. |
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
- **Competitive Landscape:** up to 10 employers competing for the talent. **Local** employers (headquartered or with major operations in that city, in the selected industry) are listed first, then **Global** national and global players. US-only employers are left out of non-US markets.
- **Work Mode Preferences** donut (remote / hybrid / in-office).
- **What Employees Want:** top perks by importance.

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

### Export the analysis
After a search, an **Analysis ready** bar appears at the top of the results with two downloads:

- **Download PDF report:** a 7-page, 16:9 deck with the Global Workforce Grid logo and dark theme.
  1. Talent Market Summary: KPI tiles, key takeaways, opportunity score
  2. Job Demand & Talent Supply: demand bars, talent availability, work-mode split, market signals
  3. Compensation Benchmarks: P25/P50/P75 table, pay-range chart, bonus and city multiplier
  4. Competitor Analysis & Skills: competitive landscape with scores, in-demand skills, candidate priorities
  5. Location Comparison & Recommendations: comparison markets and prioritized actions
  6. Data Sources: each source tagged in the report, what it was used for, and a clickable link
  7. Closing page: the globe logo, wordmark and full legal statement
- **Download Excel:** an .xlsx workbook with 12 sheets: Summary, Compensation (USD-formatted), Demand, Talent Supply, Work Mode, Competitors, Skills, Candidate Priorities, Locations, Recommendations, **Data Sources** (with clickable links) and **Legal**.

The source list and legal text live in the `SOURCES` and `LEGAL` arrays in `index.html`; edit them there and both downloads update.

Files are named `Global Workforce Grid - <City> - <Role>`. Both are built in the visitor's browser; nothing is sent to a server. The PDF and Excel libraries (jsPDF and SheetJS) load from cdnjs only when a download button is clicked, so the page itself stays fast.

### Ratings and public reviews
The **Was this information helpful?** section sits at the bottom of the page, just above the footer (anchor `#feedback`), and is always visible. If a visitor has run a search, their review is tagged with that market and role.

- **Overall rating:** the average score, a star display, the total number of reviews and a 5-to-1 star breakdown. When reviews exist, a compact rating badge also appears next to *Explore the Platform* in the hero.
- **Leave a review:** 1 to 5 stars plus first name, last name, company and a written review (all required). Each review records the market and role being rated.
- **What people are saying:** a public wall of reviews, sortable by newest, highest or lowest rating, six at a time with *Show more*.
- **Privacy:** reviews show first name and last initial only (e.g. "Jane D."), with company, rating, review, the market rated and the date. Full last names are never sent to the website. The form says this before submitting, and the Privacy Policy covers it.
- **Spam:** a hidden spam trap field, a 2,000-character limit, and all review text displayed as plain text.

#### Setting up shared reviews (required for others to see them)
A static site can't store shared data on its own, so reviews are kept in a Google Sheet you own, through `reviews-apps-script.gs`:

1. Create a Google Sheet, then open **Extensions → Apps Script**. Replace the sample code with the contents of `reviews-apps-script.gs` and save.
2. **Deploy → New deployment → Web app**, with *Execute as: Me* and *Who has access: Anyone*. Authorize it when asked.
3. Copy the Web app URL (it ends in `/exec`) and paste it into `index.html`:
   ```js
   var REVIEWS_API='https://script.google.com/macros/s/XXXX/exec';
   ```

**Moderation:** each review is a row in the sheet's *Reviews* tab. Set **Approved** to `FALSE` to hide a review; hidden reviews also stop counting toward the overall rating. To approve reviews before they go live, set `AUTO_APPROVE = false` in the script and redeploy. Set `NOTIFY_EMAIL` to get an email for every new review.

While `REVIEWS_API` is blank, reviews are saved only in each visitor's own browser, so nobody else sees them.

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

City employers live in the `CITY_COS` object: one line per city in the form `"Company|industry,industry;Company|industry"`, using the industry keys `tech, fin, health, mfg, aero, retail, logi, hosp, mktg, cons, edu, energy, agri, constr, care`. Edit a city's line to add or remove employers. `CITY_ALIAS` maps alternate names (for example Santa Monica to Los Angeles), and `US_ONLY` lists employers kept out of non-US markets. Employer lists reflect public information about headquarters and major sites (current as of December 2026), not live job postings, so review them periodically.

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

### Google Tag Manager / Google Analytics
The site uses Google Tag Manager container **GTM-K36JNN39** with **Google Consent Mode v2**:

- **Before any choice:** `dataLayer` and `gtag()` are defined in the `<head>` with every consent type set to *denied*. Google's tag does **not** load, so nothing is tracked.
- **Accept all, or Analytics or Marketing switched on:** consent is updated to *granted* for the chosen categories and the GTM container loads. The choice is remembered on later visits.
- **Reject non-essential:** consent stays *denied* and GTM never loads. Turning a category off later in Cookie Settings sends a *denied* update.
- **Global Privacy Control:** browsers sending a GPC signal always keep advertising consent denied.

**Site events** are pushed to the data layer for use as GTM triggers (Custom Event):

| Event | When | Parameters |
|---|---|---|
| `market_search` | A market analysis is run | `search_city`, `search_role` |
| `report_download` | PDF or Excel download | `file_type` (`pdf`/`xlsx`), `search_city`, `search_role` |
| `review_submitted` | A review is submitted | `rating` |

In GTM, make sure your Google Analytics 4 tag is published in the container and set up to respect consent (the built-in consent checks for Google tags handle this). The standard GTM `<noscript>` iframe is intentionally not included, because it would track visitors who can't give consent.

---

## Before going live

- [ ] **Shared reviews:** deploy `reviews-apps-script.gs` and set `REVIEWS_API` so reviews and the overall rating are public (see above).
- [ ] **Google Tag Manager:** publish your GA4 tag in container GTM-K36JNN39 and, if you want them, add Custom Event triggers for the site events above.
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
