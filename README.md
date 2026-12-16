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

## Compare cities

Below the search bar, "Compare cities" lets visitors add up to four more cities (five in total) to the city in the search. Pressing **Compare Markets** shows:
- quick picks: lowest cost, deepest talent pool, fastest to hire, least competition, best overall opportunity;
- a side-by-side table of 15 measures with the best value in each row highlighted (pay, talent pool, open positions with LIVE/MODELED tags, days to fill, competition, difficulty, growth, work mode, opportunity, top employers);
- bar charts for median pay and opportunity score;
- "Full analysis" for any one city (with a link back to the comparison), "Download comparison (Excel)", and "Plan with these cities", which pre-fills the toolkit's Location Scorecard with every compared city.

Example chips: "Compare India tech hubs · Senior SWE" and "Compare US sales hubs · Enterprise AE". Analytics event: `market_compare` (`search_cities`, `city_count`, `search_role`, `search_industry`).

## Pay language: OTE, Total comp, CTC

Every pay view shows base pay plus one headline figure, chosen by context:
- **OTE** (on-target earnings) for sales roles: base plus commission at 100% of quota.
- **CTC** (cost to company) for Indian cities: fixed pay, target variable pay and employer retirement contributions (PF, gratuity). Indian figures also show **₹ LPA** (lakh per annum) at ₹92.2 per US$ (Bank of England rate, 14 Dec 2026; edit `FX.INR` to update).
- **Total comp** everywhere else: base plus target annual bonus.

This applies to the results table, KPIs, Command Center, PDF, Excel, comparison view and toolkit templates.

## India market data (refreshed Dec 2026)

- **22 Indian cities:** Bengaluru, Hyderabad, Pune, Chennai, Gurugram, Mumbai, plus new Noida, New Delhi, Kolkata, Ahmedabad, Kochi, Coimbatore, Thiruvananthapuram, Jaipur, Chandigarh (incl. Mohali), Indore, Mysuru, Bhubaneswar, Vadodara, Nagpur, Visakhapatnam and Lucknow. Common spellings work (Bangalore, Gurgaon, Bombay, Delhi, Calcutta, Cochin, Trivandrum, Mysore, Vizag, Baroda).
- **Pay recalibrated** so figures land in realistic CTC ranges. City factors are set for professional roles, with separate factors for executive and frontline pay. Professional pay is also scaled by how globally traded the skill is, so tech and sales sit closer to US levels than locally priced work, and healthcare is lower again.
- **Market size and attrition:** talent pools and openings are scaled by metro size. The Workforce Plan Builder defaults India attrition to 18% (Aon India Salary Increase Survey, Oct 2026: 9.0% increase in 2026, 9.1% projected for 2027).
- **Employers:** each new city has its own verified local employers, and nationwide employers (banks, telecoms, IT services) are scoped to the cities where they operate.

## Workforce Strategy Toolkit

A "Turn market data into a workforce plan" section sits right after the market search (top menu: "Toolkit"). It offers seven templates that follow the six steps of a workforce strategy: demand, supply, gap, build/buy/borrow/automate, location and pay, roadmap and tracking.

| Template | Format | What's inside |
|---|---|---|
| Workforce Plan Builder | Excel | Assumptions, three-year demand / supply / gap by role, Close the Gap (build / buy / borrow / automate with cost and time to productivity), Summary, Market Data |
| Skills & Succession Matrix | Excel | Critical-role risk score and bench strength, skills inventory with market scarcity and suggested lever, talent 9-box |
| Hiring Capacity & Cost Model | Excel | Recruiters needed, hiring funnel, cost of hiring and cost per hire, quarterly plan |
| Location Strategy Scorecard | Excel | Up to 10 cities scored on cost, supply, competition, speed and growth with adjustable weights and rank |
| Pay Band Builder | Excel | Bands from market P25/P50/P75, employee compa-ratio and in/out-of-band status, merit and catch-up budget |
| Workforce Strategy on a Page | Fillable PDF | Nine boxes from business priorities to leadership decisions |
| Quarterly Workforce Review | Excel | 12 KPIs with targets and automatic on-track / off-track status, 60-minute review agenda |

- **Generic and brandable:** templates carry no Global Workforce Grid branding. A "Make them yours" panel lets visitors enter company name, business unit, plan period, preparer, confidentiality and a logo; these are applied to every download and remembered only in that browser (localStorage key `gwg_tk_brand_v1`). Each Excel file opens on a Cover sheet with those details (or [bracketed] placeholders) and a marked spot for the logo; the PDF places the uploaded logo (or a "Your logo" box) in the header, and every title and box on it is an editable form field. File names start with the company name when one is entered. Pre-filled files add one line crediting the public market data.
- **Pre-filled vs. blank:** every template has a "Blank template" button. After a market search, "Download pre-filled" adds that search's market data: roles and market pay, time to fill, talent supply, competition, comparable cities, skills scarcity, KPI targets and a market snapshot.
- **Built in the browser:** files are generated on the visitor's device with the same libraries as the report exports (SheetJS and jsPDF). Nothing typed into a template is sent anywhere.
- **Formulas:** all calculations are live Excel formulas and work in Excel, Google Sheets and Numbers.
- **Analytics:** each download sends a `toolkit_download` event with `tool`, `prefilled`, `search_city` and `search_role`.

## Data Sources & Methodology section

A "Where the data comes from" section sits between Enterprise and Contact, linked from the top menu ("Data Sources") and the footer. It has:
- **Our public sources:** the full source list with links, built from the same `SOURCES` list used in the PDF and Excel exports, so it stays in sync.
- **How a market view is built:** public baselines → calibrated model → live job-board signals → employer map.
- **What we never use:** proprietary or licensed surveys, confidential employer data, personal data, and anything behind logins or paywalls.
- **How to read the labels:** LIVE, MODELED, LOCAL, NATIONAL and HIRING NOW.

Each search result's footnote now names the sources used for that search and links to this section. To add or change a source, edit `SOURCES` in the script.

## Talent Market Intelligence

### How to use it
1. Type a city or metro area. Autocomplete covers about 90 cities across the Americas, EMEA and APJ.
2. Type or pick a role. The type-ahead list has 350+ roles grouped by industry, plus cross-industry Executive Leadership, Sales, Human Resources, and Professional Services & Implementation groups, and All Roles. Each industry also has an "All [industry] roles" option. Typing an industry name shows that whole group.
3. Click **Analyze Market** or press Enter. You can also use one of the quick-search chips.

#### Industry filter
The **Industry** dropdown between City and Role narrows the search:

- **Role list:** shows that industry's own roles first, then the cross-industry Executive Leadership, Sales, Human Resources, and Professional Services & Implementation roles, labeled "· in [industry]".
- **Picking an industry with All Roles** runs "All [industry] roles". Picking an industry-specific role (e.g. Registered Nurse) sets the industry automatically. Switching to a different industry resets an incompatible role.
- **Cross-industry roles become industry-specific:** for example, Enterprise Account Executive in Healthcare shows healthcare competitors in that city, healthcare-weighted open positions, the industry's work-mode mix, demand chart and context, and an industry domain skill. **Pay stays role-based**, because base, OTE and pay mix are driven by the role more than the industry.
- **Live job-board data:** job boards can't be reliably filtered by industry, so with a filter on, the live count is labeled "Live postings for this role (all industries)", and live "hiring now" companies are hidden (verified local employers in the industry are still shown).
- The industry appears in the role label of the results, PDF and Excel (e.g. "Enterprise Account Executive · Healthcare & Life Sciences"), and as `search_industry` on the `market_search` analytics event.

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

### Sales and professional services roles
Two cross-industry groups sit next to Executive Leadership in the role search, and each of the 15 industries also has its own sales and implementation roles.

- **Sales · All Industries (20 roles):** SDR, BDR, Inside Sales Rep and Manager, Account Executive (SMB / Commercial, Mid-Market, Enterprise, Strategic / Global), Client Executive / Client Partner, Account Manager, Key Account Manager, Field / Outside Sales, Channel / Partner Sales, Sales Engineer / Solutions Consultant, Solutions Consulting Engineer / Pre-Sales Architect, Sales Manager / Regional Director, AVP of Sales, Sales Ops / RevOps, Sales Enablement and Renewals.
- **Human Resources · All Industries (55 roles, every city):** five disciplines, each with its own skills and "Job Demand by Role" group:
  - *Talent Acquisition:* recruiting coordinator, sourcer, recruiter, senior/technical/high-volume/healthcare/campus/executive recruiters, TA partner, employer brand, recruiting ops, TA manager, Director and VP of Talent Acquisition.
  - *HR Business Partners & Generalists:* HR coordinator, generalist, HR manager, HRBP and senior HRBP, employee relations, HR operations, HRIS, people analytics, Director of HR, VP Human Resources.
  - *Compensation & Total Rewards:* compensation analysts and managers, benefits specialist and manager, total rewards manager, executive/equity compensation, Director and VP of Total Rewards.
  - *Payroll:* payroll specialist, senior and global payroll specialists, payroll systems analyst, payroll manager, global payroll manager, Director of Payroll.
  - *Leadership & Talent Development:* L&D specialist, instructional designer, L&D manager, leadership development manager, talent management manager, OD consultant, succession planning lead, performance management, internal executive coach, Director of Leadership Development, Head of Learning / CLO.
  Pay is calibrated to BLS wage data for HR occupations plus published SHRM and WorldatWork salary data, then adjusted by city and (when an industry is selected) by industry. Live postings use the Adzuna "HR & Recruitment" category.
- **Professional Services & Implementation · All Industries (19 roles):** implementation consultants (SaaS, ERP, CRM), implementation project and program managers, onboarding and integration engineers, post-sales solutions architects, data migration, hardware deployment, field service and installation, commissioning, customer education, managed services transition, delivery operations, Director and VP of Professional Services.
- **Industry-specific (62 roles):** for example Medical Device Sales, Pharmaceutical Sales, Financial Advisor, Institutional Sales, CPG Key Account Manager, Freight Sales, Hotel Group Sales, Media Ad Sales, Capture Manager (defense), Residential Solar Sales, and implementation roles such as EHR Implementation Analyst, WMS / TMS Implementation Consultant, Core Banking Implementation and Network Deployment Engineer.

**Sales compensation** shows base pay (entry, P50, high), **OTE** (on-target earnings: base plus commission at 100% of quota) and **pay mix** (base / variable split) by level, on the site, in the Compensation tab (amber OTE markers), on PDF page 3 and in the Excel Compensation sheet. Pay is calibrated to public 2025-26 benchmarks (RepVue, Kore1, Payscale) and adjusted by city. Sales roles also get sales skills, sales perks (uncapped commission, quota quality) and an OTE recommendation. Implementation roles get delivery skills, PS perks and a delivery-model recommendation.

To add a role, edit `FUNCS` (cross-industry) or `IND_SALES_PS` (by industry) in `index.html`. Sales roles use `[title,'s',base P50 $K,demand weight,null,base share %]` (e.g. `52` = 52/48 mix); implementation roles use `[title,'i',base P50 $K,demand weight]`.

### Live job counts and companies hiring (Adzuna)
**Open positions** and **Hiring now** companies can come from live job-board data through the Adzuna API, which aggregates postings from thousands of job boards and employer sites. LinkedIn and Indeed don't offer public APIs for job counts.

- **How it works:** the website asks your Google Apps Script (`reviews-apps-script.gs`, `action=jobs`), which calls Adzuna with your private key, caches each search for 6 hours, and returns the total posting count plus the employers with the most postings in a 50-listing sample. Staffing agencies are filtered out.
- **Search terms:** role searches match the job title (e.g. "Registered Nurse" within 40 km of the city). "All [industry] roles" searches use Adzuna's industry category. Some role titles map to a common title (e.g. Head of AI uses "AI Engineer"); see `ADZ_TITLE` in `index.html`.
- **Coverage:** US, Canada, UK, Germany, France, Netherlands, Switzerland, Spain, Poland, India, Singapore, Australia, Brazil, Mexico and South Africa. Other markets (e.g. Tokyo, Dubai, Tel Aviv) fall back to modeled estimates.
- **Labels:** the Open Positions tile says **Live job-board postings** or **Modeled estimate**, so users always know which they're seeing. PDF and Excel exports carry the same label.

**Setup:** create a free key at developer.adzuna.com, add `ADZUNA_APP_ID` and `ADZUNA_APP_KEY` under Apps Script → Project Settings → Script properties, paste in the updated `reviews-apps-script.gs`, then Deploy → Manage deployments → Edit → New version. The URL stays the same, so the site needs no change. Check Adzuna's current free-tier request limits; caching keeps usage low.

### Verified employers only
The Competitive Landscape shows only companies confirmed to operate in that city: **Hiring now** (live postings) and **Local** (headquartered or major operations, from public company information). Companies are never padded in from other locations. If no verified employers exist for a city and industry, the panel says so.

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

## Contact form

The **Got a question or comment?** section (just above the reviews) lets visitors email you without ever seeing your address. The form posts to the same Apps Script as the reviews; the script sends the email from your Google account to the address in `CONTACT_TO`, which exists only in the script, never in `index.html`.

- **Reply directly:** each email's Reply-To is set to the visitor's address, so you can just hit Reply. The subject reads `Global Workforce Grid — <topic> from <name>`, and the body includes their company and the market/role they last searched.
- **Log:** every message is also saved to a *Messages* tab in the sheet.
- **Spam protection:** a hidden honeypot field, a limit of 3 messages per hour per sender and 30 per hour overall, plus Gmail's daily sending quota (about 100 a day on a free account).
- **Change the recipient or topics:** edit `CONTACT_TO` or `CONTACT_TOPICS` at the top of `reviews-apps-script.gs` and redeploy.
- **Setup:** paste the updated script into Apps Script, then Deploy → Manage deployments → Edit (pencil) → Version: *New version* → Deploy. Google will ask you to authorize the new "send email as you" permission. The URL doesn't change.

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
The site uses Google Tag Manager container **GTM-K36JNN39** and Google Analytics 4 property **G-V8J35YSP5R** (loaded directly with gtag.js), both with **Google Consent Mode v2**:

- **Before any choice:** `dataLayer` and `gtag()` are defined in the `<head>` with every consent type set to *denied*. Google's tag does **not** load, so nothing is tracked.
- **Accept all, or Analytics or Marketing switched on:** consent is updated to *granted* for the chosen categories and the GTM container loads. The choice is remembered on later visits.
- **Reject non-essential:** consent stays *denied* and GTM never loads. Turning a category off later in Cookie Settings sends a *denied* update.
- **Global Privacy Control:** browsers sending a GPC signal always keep advertising consent denied.

**Site events** are pushed to the data layer for use as GTM triggers (Custom Event):

| Event | When | Parameters |
|---|---|---|
| `market_search` | A market analysis is run | `search_city`, `search_industry`, `search_role` |
| `report_download` | PDF or Excel download | `file_type` (`pdf`/`xlsx`), `search_city`, `search_role` |
| `review_submitted` | A review is submitted | `rating` |
| `contact_submitted` | A contact message is sent | `topic` |
| `toolkit_download` | A toolkit template is downloaded | `tool`, `prefilled`, `search_city`, `search_role` |

GA4 receives page views and the events above directly, so it works without any GTM setup. **Avoid double counting:** don't also add a GA4 tag for G-V8J35YSP5R inside the GTM container. Use GTM for other tags (ads, heatmaps, etc.), or remove `loadGA4()` if you prefer to run GA4 through GTM. The standard GTM `<noscript>` iframe is intentionally not included, because it would track visitors who can't give consent.

---

## Before going live

- [ ] **Live job data:** add your Adzuna keys to the Apps Script and redeploy (see *Live job counts* above).
- [ ] **Shared reviews:** deploy `reviews-apps-script.gs` and set `REVIEWS_API` so reviews and the overall rating are public (see above).
- [ ] **Contact form:** redeploy the updated Apps Script as a new version and authorize email sending, then send yourself a test message.
- [ ] **Google Analytics:** GA4 (G-V8J35YSP5R) is live behind consent. In GA4, mark `report_download`, `review_submitted` and `contact_submitted` as key events if you want them tracked as conversions.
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
