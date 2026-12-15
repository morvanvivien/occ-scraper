# How to Scrape OCC Mundial: Mexico Job Vacancies with Employer, City, State, Monthly Salary in Pesos and Contract (OCC API)

> **Run it now, no code: [occ-jobs-scraper on the Apify Store](https://apify.com/bibian/occ-jobs-scraper)** &nbsp;|&nbsp; $0.0012 per job vacancy ($1.20 per 1,000) &nbsp;|&nbsp; no login, no proxy to set up

OCC Mundial scraper: jobs in Mexico (empleos, bolsa de trabajo, vacantes) from occ.com.mx with company, city, monthly salary in pesos, as JSON, CSV or Excel, by keyword or URL, with no login. [OCC Mundial](https://www.occ.com.mx/) is the biggest job board of Mexico: it listed about 47,000 open vacancies on 13 December 2026. The site shows its vacancies as a searchable list, not as a file you can download. This guide shows how to export them as a clean dataset instead of writing a scraper: one row per vacancy with the employer, the municipality and the state, the monthly salary range in pesos when the employer shows it, the contract (permanent, temporary, fees, internship), the working hours, on site, hybrid or remote, the category, the education asked, the posting and closing dates and the link to the advertisement, plus the full text when you ask for it. It filters by keyword, state or city, category, work mode, contract, hours, education and salary, or reads any search address copied from the site. It uses a free-to-try Apify Actor, from the console or from code, with nothing to configure.

Searches this page answers: OCC scraper, OCC Mundial API, occ.com.mx scraper, Mexico job postings dataset, Mexican jobs data, how to scrape OCC Mundial, empleos México data, bolsa de trabajo México data, vacantes en Guadalajara, vacantes en Monterrey, Mexican salaries in pesos, remote jobs Mexico, monitor new Mexican jobs daily.

## What you get from the OCC scraper

- **Filter like on the site, or paste a search.** Type keywords (Spanish or English), a state or a city, pick a category, a work mode, a contract, the hours, the education, a minimum and a maximum monthly salary and a publication window, or paste the address of any search on occ.com.mx, or of one employer (`https://www.occ.com.mx/empleos/bolsa-de-trabajo-Adecco`). Several keywords in one run are read in turn and a vacancy found twice is kept once. With nothing typed in, the run reads the newest vacancies of the whole country.
- **The monthly salary as numbers, when the employer shows it.** `salaryMin` and `salaryMax` are numbers in pesos, `MXN` per `month`, and `salaryText` keeps the site's own line (`$17,000 - $19,000 Mensual`), with `salaryPlusCommission` when the advertisement adds commissions.
- **Contract, hours and work mode as fields.** `employmentType` is the unified value (`full_time`, `part_time`, `freelance` for "honorarios", `temporary`, `internship`), `contractLabel` and `workHours` keep the site's words, and `remote` is `onsite`, `hybrid`, `remote` or `unknown`.
- **Exact filters.** The state, city, work mode, contract, hours, salary and age filters are applied by the site and checked again on each vacancy: the paid, highlighted vacancies the site pins at the top of every list are dropped when they do not match.
- **The full text on request.** With `includeDescriptions` the text of each vacancy (requirements, duties, schedule) comes in `description`; the salary, dates, contract, work mode, category and skills are always there.
- **A daily watch that charges only for what is new.** Tick `onlyNew`, set `publishedWithin` and schedule the Actor: each run delivers, and bills, only the vacancies no earlier run of that search delivered.
- **No contact data.** Phone numbers, e-mail addresses, chat links and the names of contact persons are taken out of every text, the recruiter's contact block is never read, and advertisements published by a private person are skipped. The CV, candidate and login pages are never opened.

Export the dataset as JSON, CSV or Excel, or read it through the Apify API. A real sample (five vacancies from a live run on 15 December 2026, 01:03 UTC, no personal data) is in [`sample-output.json`](sample-output.json). It comes from the pre-filled input, which does not ask for the text of the vacancies, so it has no `description`.

## Output fields

The unified job fields (the same names as the other job scrapers in this series, following schema.org `JobPosting`) come first; the OCC fields come after them.

| Field | What it is |
|---|---|
| `id`, `sourceId`, `source` | Stable identifier (`occ.com.mx:<number>`), the vacancy number, and `occ.com.mx`; the same from one run to the next |
| `url`, `title` | The public page of the advertisement (the link to cite) and the title as the employer published it |
| `companyName`, `confidentialCompany`, `companyUrl`, `companyLogoUrl` | The employer and its page on OCC; `null` with `true` when the employer is hidden ("Empresa confidencial"); the employer's logo |
| `locationLabel`, `city`, `region`, `country` | The place as the site writes it (`Miguel Hidalgo, Ciudad de México`), the municipality, the state and `MX`; `postalCode` is not published and stays `null` |
| `remote` | `onsite`, `hybrid`, `remote`, or `unknown` when the employer did not say |
| `employmentType`, `contractLabel`, `workHours` | `full_time`, `part_time`, `freelance`, `temporary` or `internship`; the contract as the site names it (`Permanente`, `Temporal`, `Honorarios`, `Nómina`) and the hours (`Tiempo completo`) |
| `salaryMin`, `salaryMax`, `salaryCurrency`, `salaryPeriod` | Monthly salary in pesos (`MXN`, `month`); `null` when the employer does not show it |
| `salaryText`, `salaryPlusCommission` | The salary as displayed (`$17,000 - $19,000 Mensual`) and whether the advertisement adds commissions |
| `datePosted`, `validThrough` | Posting and closing date-time, in Mexico City time with its offset (`2026-12-14T00:03:21-06:00`) |
| `industry`, `subcategory`, `educationLevel` | The category of the site (`Ventas`, `Contabilidad - Finanzas`), the subcategory, and the education asked (`Universitario titulado`) |
| `experienceLevel`, `skills`, `benefits` | `experienceLevel` is not published by the site and stays `null`; `skills` and `benefits` list what the employer ticked, when it did (a minority of the vacancies) |
| `isSponsored` | Whether the vacancy is a paid, highlighted ("Recomendada") one |
| `searchUrl`, `scrapedAt` | The address you pasted when the vacancy came from one, and the extraction time |
| `description` | Only with `includeDescriptions`: the text of the vacancy as plain text, contact data removed |

Five real rows from the pre-filled test run (the accountants search of the site, newest first, titles shortened):

| Title | Employer | City / state | Contract | Salary (MXN per month) | Published |
|---|---|---|---|---|---|
| Contador Jr / General para Despacho Contable | M&A TAX SOLUTIONS | Cuauhtémoc / Ciudad de México | full_time (Permanente) | 15,000 to 17,000 | 2026-12-14 |
| Contador general | hidden | San Luis Potosí / San Luis Potosí | full_time (Permanente) | not shown | 2026-12-12 |
| Contador general | GUVAL COMERCIAL | Guadalajara / Jalisco | full_time (Permanente) | 22,000 to 25,000 | 2026-12-14 |
| Auxiliar contable | EMPACADORA KIPI | Gustavo A. Madero / Ciudad de México | full_time (Permanente) | 14,000 to 15,000 | 2026-12-14 |
| Contadora general | OPERADORA BUSINESS TOWER SA DE CV | San Luis Potosí / San Luis Potosí | full_time (Permanente) | 30,000 to 35,000 | 2026-12-14 |

The first two are highlighted vacancies (`isSponsored` is `true`). The second one has a hidden employer (`companyName` is `null`, `confidentialCompany` is `true`) and no salary: `salaryMin`, `salaryMax` and `salaryText` are `null`.

## Use cases

- **Watch the Mexican job market.** Who is hiring, in which state and city, how many vacancies a category holds, newest first.
- **Compare salaries.** The monthly range in pesos on the vacancies that show one, by title, city, category or employer, with the contract and the work mode next to it.
- **Feed a job alert or an aggregator.** A stable `id`, `datePosted`, `validThrough` and the advertisement page (`url`) on every row, and `onlyNew` so each scheduled run only pays for fresh vacancies.
- **Follow an employer.** Paste the employer page (`https://www.occ.com.mx/empleos/bolsa-de-trabajo-Adecco`) and get all its open vacancies.
- **Build a recruitment lead list.** Every vacancy names the company behind it (when the employer does not hide it), its OCC page, its city and what it is hiring for.
- **Copy a search from the site.** Run a search on occ.com.mx, copy the address bar into **Search URLs** and get exactly what the page lists.

## Input

| Field | What it does |
|---|---|
| `searchUrls` | Search pages of OCC: `https://www.occ.com.mx/empleos/de-contador/?sort=2`, with any filter the site puts in the address (keywords `de-...`, state `en-...`, city `en-la-ciudad-de-...`, work mode, contract, hours, level, category `trabajo-en-...`, salary `smin`/`smax`, age `tm`, one employer `bolsa-de-trabajo-...`). The page number is ignored: the Actor reads every page itself. A pasted address keeps its own order (relevance unless it says `sort=2`). Up to 50 addresses. |
| `keywords` | Words of the job title, in Spanish or English: `contador`, `auxiliar administrativo`, `ingeniero de software`, `chofer`. Several searches at once: separate them with a comma. |
| `location` | A state (`Jalisco`, `Nuevo León`, `CDMX`, `Estado de México`, `Querétaro`, `Yucatán`...), a big city (`Guadalajara`, `Monterrey`, `Tijuana`, `Mérida`, `Puebla`...) or `City, State` (`Zapopan, Jalisco`). Empty means the whole country. |
| `category` | One of the 23 categories of the site (`ventas`, `administrativo`, `contabilidad-finanzas`, `tecnologias-de-la-informacion-sistemas`, `ingenieria`, `recursos-humanos`...), or `any`. |
| `workMode` | `any`, `onsite`, `hybrid` or `remote` (the site calls it "desde casa"). |
| `contractType` | `any`, `permanent`, `temporary`, `fees` (honorarios, independent work) or `internship`. |
| `workingHours` | `any`, `full_time` or `part_time`. |
| `education` | `any`, `secondary`, `high_school`, `technical`, `university_unfinished`, `university_degree` or `postgraduate`. |
| `minSalary`, `maxSalary` | Keep the vacancies whose monthly salary reaches the minimum, or starts at the maximum or less, in pesos. A vacancy with a hidden salary is kept only when the site itself lists it for the range. |
| `publishedWithin` | `any`, `1`, `3`, `7`, `14` or `30` days. The site keeps vacancies for about two months. Applies to pasted addresses too. |
| `sortBy` | `date` (newest first, the default) or `relevance`. A pasted address keeps its own order. |
| `maxItems` | The run stops once this many vacancies are saved (default 50, at most 50,000; the site lists about 47,000 open vacancies, 22 per page). |
| `onlyNew` | For scheduled runs: skip vacancies an earlier run of this same search already delivered. The memory is a key-value store in your own Apify account. |
| `includeDescriptions` | Off by default: add the full text of each vacancy in `description`. |

The fields make a search of their own when you fill them in next to a pasted address; they do not narrow it (except `publishedWithin`, which always applies). Leave everything empty to read the newest vacancies of the whole country.

Ready-to-copy inputs. The four searches below were run on the Apify cloud on 15 December 2026 (01:03 to 01:07 UTC) with `maxItems` lowered to 10 and nothing else changed (`onlyNew` included).

A daily watch charged only for what is new: developers and software engineers in the IT category in Monterrey, posted in the last 24 hours (set it on a daily schedule; 200 is a safety cap). The test returned 8 vacancies, fewer than the 10 asked: that was everything this search matched in the last 24 hours. It took 8 seconds and $0.0121 at the free-plan price: 7 in Monterrey and 1 only in the state of Nuevo León, 6 `full_time` and 2 `temporary`, 4 `onsite` and 4 `hybrid`, 1 with a hidden employer, and only 2 with a salary (35,000 to 40,000 and 12,000 to 15,000 pesos). A second run with the same input, started right after, returned no vacancy in 7 seconds for $0.0025, the start fee alone: `onlyNew` kept the first eight out.

```json
{
  "keywords": "desarrollador, ingeniero de software",
  "location": "Monterrey",
  "category": "tecnologias-de-la-informacion-sistemas",
  "publishedWithin": "1",
  "onlyNew": true,
  "maxItems": 200
}
```

Accountants in Guadalajara, with the text of each vacancy. The test returned 10 vacancies with their description in 7 seconds for $0.0145, all in Guadalajara (Jalisco), 9 `full_time` and 1 `freelance` (honorarios), 8 `onsite`, 1 `hybrid` and 1 `unknown`, 6 with a salary (from 13,200 to 55,000 pesos), 2 with a hidden employer, published between 27 November and 14 December. One of the ten is a cashier job that the site's word matching returned for `contador`.

```json
{
  "keywords": "contador",
  "location": "Guadalajara",
  "includeDescriptions": true,
  "maxItems": 50
}
```

A wider export with a salary floor: sales vacancies in the state of Jalisco paying at least 10,000 pesos a month, posted in the last 30 days. The test returned 10 vacancies in 9 seconds for $0.0145: 6 in Guadalajara and 4 in Zapopan, Tequila, Zapotlanejo and Cuquío, all in the sales category, 9 `full_time` and 1 `temporary`, 9 `onsite` and 1 `hybrid`, 9 with a salary (from 9,000 to 30,000 pesos), 4 of them with commissions on top, none with a hidden employer, all posted on 14 December (the list is newest first, so a quota of 10 says little about the rest of the month).

```json
{
  "category": "ventas",
  "location": "Jalisco",
  "minSalary": 10000,
  "publishedWithin": "30",
  "maxItems": 500
}
```

The accountants search of the site, pasted (this is the pre-filled input of the Actor, and the run behind [`sample-output.json`](sample-output.json)). The test returned 10 vacancies in 9 seconds for $0.0145: 9 in accounting and finance and 1 in administration, from six states (Ciudad de México, San Luis Potosí, Jalisco, Guanajuato, Querétaro and the State of Mexico), all `full_time` and `onsite`, 7 with a salary (from 11,000 to 35,000 pesos), 1 with a hidden employer, 5 highlighted, posted between 12 and 14 December:

```json
{
  "searchUrls": [
    "https://www.occ.com.mx/empleos/de-contador/?sort=2"
  ],
  "maxItems": 50
}
```

## Three ways to use it

### 1. Apify console, no code

1. Open [the Actor page](https://apify.com/bibian/occ-jobs-scraper) and click **Try for free** (a free Apify account is enough). The form is already filled with the accountants search of the site (newest first) and 50 vacancies; type keywords and a place and the run searches that instead.
2. Add keywords, a state or a city, a category, a work mode or a salary floor, or paste an OCC search address, then click **Start**.
3. When the run finishes, open the **Output** tab, then **Export** as CSV, Excel or JSON.
4. For a daily watch, open **Schedules**, create a daily schedule for the Actor, and tick **Only new results** with **Published within** set to the last 24 hours in the input.

### 2. Apify API with JavaScript

Nothing to install: Node 18 or later has `fetch`.

```bash
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
node examples/run.js
```

```js
// Minimal example: run the occ-jobs-scraper Actor on the Apify API and print five job vacancies.
// Usage: APIFY_TOKEN=... node run.js   (Node 18 or later, no dependency: it uses the built-in fetch)
const token = process.env.APIFY_TOKEN;
if (!token) {
    console.error('Set the APIFY_TOKEN environment variable first.');
    process.exit(1);
}

const API = 'https://api.apify.com/v2';
const ACTOR = 'bibian~occ-jobs-scraper'; // the API writes owner~name
const headers = { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' };

// Accountant jobs ("contador") in Guadalajara. Five vacancies keep this test quick and cheap: raise maxItems for a real export.
const input = {
    keywords: 'contador',
    location: 'Guadalajara',
    maxItems: 5,
};

async function api(path, options = {}) {
    const response = await fetch(`${API}${path}`, { headers, ...options });
    if (!response.ok) {
        throw new Error(`Apify API answered ${response.status} for ${path}: ${(await response.text()).slice(0, 200)}`);
    }
    return response.json();
}

async function main() {
    // 1024 MB is enough for this Actor and keeps the start fee low.
    let { data: run } = await api(`/acts/${ACTOR}/runs?memory=1024`, { method: 'POST', body: JSON.stringify(input) });
    console.log(`Run ${run.id} started`);

    // The API holds each of these requests for up to 60 seconds while the run is going.
    const finished = ['SUCCEEDED', 'FAILED', 'ABORTED', 'TIMED-OUT'];
    while (!finished.includes(run.status)) {
        ({ data: run } = await api(`/actor-runs/${run.id}?waitForFinish=60`));
    }
    if (run.status !== 'SUCCEEDED') {
        throw new Error(`Run ${run.id} ended with status ${run.status}`);
    }

    const jobs = await api(`/datasets/${run.defaultDatasetId}/items?clean=true&limit=5`);
    console.log(`${jobs.length} job vacancies`);
    for (const job of jobs) {
        // The salary is monthly, in pesos. It stays null when the employer hides it.
        const pay = job.salaryMin ? `${job.salaryMin}-${job.salaryMax ?? '?'} ${job.salaryCurrency}/${job.salaryPeriod}` : 'pay not stated';
        const posted = (job.datePosted ?? '').slice(0, 10) || 'date not stated';
        console.log(`${job.title} | ${job.companyName ?? 'employer hidden'} | ${job.locationLabel ?? 'place not stated'} | ${job.employmentType} | ${pay} | posted ${posted}`);
    }
}

main().catch((error) => {
    console.error(error.message);
    process.exit(1);
});
```

The same file is [`examples/run.js`](examples/run.js). If you prefer a client library, the official `apify-client` package does the start and the wait in one call.

### 3. Apify API with Python

```bash
pip install requests
export APIFY_TOKEN="your token from Apify console, Settings, Integrations"
python examples/run.py
```

```python
"""Minimal example: run the occ-jobs-scraper Actor on the Apify API and print five job vacancies.

Usage: APIFY_TOKEN=... python run.py   (pip install requests)
"""
import os
import sys

import requests

token = os.environ.get("APIFY_TOKEN")
if not token:
    sys.exit("Set the APIFY_TOKEN environment variable first.")

API = "https://api.apify.com/v2"
ACTOR = "bibian~occ-jobs-scraper"  # the API writes owner~name
HEADERS = {"Authorization": f"Bearer {token}"}

# Spanish titles can hold characters the Windows console code page cannot print: write UTF-8.
sys.stdout.reconfigure(encoding="utf-8")

# Accountant jobs ("contador") in Guadalajara. Five vacancies keep this test quick and cheap: raise maxItems for a real export.
run_input = {
    "keywords": "contador",
    "location": "Guadalajara",
    "maxItems": 5,
}


def api(path, **kwargs):
    response = requests.request(headers=HEADERS, url=f"{API}{path}", timeout=90, **kwargs)
    response.raise_for_status()
    return response.json()


# 1024 MB is enough for this Actor and keeps the start fee low.
run = api(f"/acts/{ACTOR}/runs?memory=1024", method="POST", json=run_input)["data"]
print(f"Run {run['id']} started")

# The API holds each of these requests for up to 60 seconds while the run is going.
while run["status"] not in ("SUCCEEDED", "FAILED", "ABORTED", "TIMED-OUT"):
    run = api(f"/actor-runs/{run['id']}?waitForFinish=60", method="GET")["data"]
if run["status"] != "SUCCEEDED":
    sys.exit(f"Run {run['id']} ended with status {run['status']}")

jobs = api(f"/datasets/{run['defaultDatasetId']}/items?clean=true&limit=5", method="GET")
print(f"{len(jobs)} job vacancies")
for job in jobs:
    # The salary is monthly, in pesos. It stays null when the employer hides it.
    if job.get("salaryMin"):
        pay = f"{job['salaryMin']}-{job.get('salaryMax') or '?'} {job.get('salaryCurrency')}/{job.get('salaryPeriod')}"
    else:
        pay = "pay not stated"
    posted = (job.get("datePosted") or "")[:10] or "date not stated"
    print(f"{job['title']} | {job.get('companyName') or 'employer hidden'} | {job.get('locationLabel') or 'place not stated'} | {job.get('employmentType')} | {pay} | posted {posted}")
```

The same file is [`examples/run.py`](examples/run.py). Never put your token in the code: read it from the `APIFY_TOKEN` environment variable as above. On Windows, the file switches the console output to UTF-8, because Spanish titles hold characters the default code page cannot print.

## Pricing

Pay per result: **$0.0012 per job vacancy** ($1.20 per 1,000 vacancies), plus a start fee of $0.0025 per GB of run memory, with no monthly subscription. These are the free-plan prices; the higher paid Apify plans get lower ones (the price list the API returned goes down to $0.00096 per vacancy, $0.96 per 1,000, and $0.002 per GB; the Store page shows the one for your plan). Platform usage, the residential proxy included, is part of that price. A run that saves 100 vacancies costs about $0.12 plus the start fee. The Actor's default memory is 4 GB, which counts four start events ($0.01) when you start it from the console without changing it; the API examples above ask for 1 GB, one start event, and the test runs used less than 100 MB. Apify's free plan includes monthly credits, enough to try it. Prices are those the Apify API returned when this guide was written (15 December 2026); the [Store page](https://apify.com/bibian/occ-jobs-scraper) is the reference.

## Limits and honest notes

- **Not every vacancy shows its salary.** The employer can hide it, and then the four pay fields and `salaryText` are `null`; nothing is estimated. In the three tests that do not filter on pay, 15 of the 28 vacancies had one (7 of 10 for the pre-filled input, 2 of 8 for the daily watch and 6 of 10 for the accountants): the IT vacancies in Monterrey showed it least. With a salary filter, a vacancy with a hidden salary is kept only when the site itself lists it for the range (1 of the 10 in the third test).
- **Employers are often hidden.** The site publishes some vacancies as "Empresa confidencial": `companyName` is `null` and `confidentialCompany` is `true`. The tests had 1 of 10 (pre-filled input), 1 of 8 (daily watch), 2 of 10 (accountants) and none of 10 (wider export). Advertisements published by a private person (a name instead of a company) are skipped and not returned at all.
- **Remote work is rare.** The first wider export I tried asked for remote sales vacancies in Jalisco paying at least 10,000 pesos, posted in the last 30 days: the whole search matched only 5 vacancies, so the run saved 5 and stopped. The export above drops the work mode filter.
- **Highlighted vacancies.** The site pins a few paid vacancies (`isSponsored` is `true`) at the top of every list, whatever the filters. The Actor checks the filters again on each vacancy and drops the ones that do not match, so a state, work mode, contract, hours or salary filter is exact. 5 of the 10 vacancies of the pre-filled test and 8 of the 10 of the accountants test were highlighted.
- **Search by words follows the site.** The site decides what a word matches (related titles included), so check a few results.
- **The contract label "Nómina".** The site files its "Becario / Prácticas" contract under this label: `employmentType` is `internship`. "Honorarios" gives `freelance`.
- **Dates are Mexico City time.** `datePosted` and `validThrough` carry the `-06:00` offset: convert if you work in UTC. The site keeps vacancies for about two months.
- **`experienceLevel` and `postalCode` do not exist on OCC**, and `skills` and `benefits` are filled only when the employer filled them (2 of the 8 vacancies of the daily-watch test listed skills).
- **Some vacancies have no detail.** A vacancy withdrawn between the list and the detail request keeps the data of the list (title, employer, place, salary label) and the rest stays `null`.
- **An anti-bot shield sits in front of the site.** The Actor uses a Mexican residential proxy and retries a page several times; a run that keeps being blocked ends with the vacancies already saved and a "Partial result" message. The ten-vacancy tests above took 7 to 9 seconds, and the documentation of the Actor gives about 30 seconds for 50 vacancies.
- **Contacts.** Phone numbers, e-mail addresses, chat links and contact names are removed on a best-effort basis: a name in a sentence with no contact word around it cannot be told from any other proper noun. The five rows of the sample were checked by hand and by pattern, and hold none.
- **Credit.** OCC Mundial is a site of its own operator. The `url` field is the link to the advertisement on the site.
- **Polite by design.** One page per second and light parallel detail requests, public data only. The Actor never reads the recruiter's contact block and never opens the CV, candidate or login pages.
- This is an unofficial tool, not affiliated with OCC Mundial. Check the site's terms and the laws that apply to your use of the data.

## FAQ

**Do I need an account, a proxy or a browser?**
No. The Actor reads the public lists and the public detail of each vacancy. The site sits behind an anti-bot shield, so the Actor goes through a Mexican residential proxy that Apify provides and the price of a result covers.

**Can I scrape a single search I made on the site?**
Yes: paste the address of the results page (`occ.com.mx/empleos/...`) into `searchUrls`. The page number is ignored.

**Can I get all the vacancies of one employer?**
Yes: open the employer on OCC (`.../empleos/bolsa-de-trabajo-<Employer>`) and paste the address.

**Why is `companyName` empty?**
The employer chose to be confidential on the site. The row stays, with `confidentialCompany: true`.

**Why is the salary empty?**
The employer did not show it. The Actor never invents a number.

**How do I get only new vacancies every day?**
Set `publishedWithin` to `1`, tick `onlyNew` and schedule the Actor daily. Each run delivers, and charges, only what no earlier run of the same search already delivered.

**Why is there no `description`?**
It is off by default: add `"includeDescriptions": true` to the input.

**Does it return candidates or CVs?**
Never. Only the public job vacancies are read.

**Which formats can I export?**
JSON, CSV, Excel, XML, HTML table or RSS, from the dataset page or through the API, or integrations such as Google Sheets, webhooks and Zapier.

## Related Actors

- [Computrabajo Scraper · 18 Countries](https://apify.com/bibian/computrabajo-jobs-scraper): Computrabajo job postings in 18 countries, with company, city, salary, type and description.
- [Latin America Jobs Scraper · 3 Networks, 19 Countries](https://apify.com/bibian/latin-america-jobs-scraper): job postings from Bumeran, Computrabajo and Gupy across Latin America, Mexico included, in one schema.
- [Bumeran Jobs Scraper · Zonajobs & Laborum, 7 Countries](https://apify.com/bibian/latam-jobs-bumeran-scraper): Bumeran, Zonajobs, Laborum and Multitrabajos jobs in 7 countries, with salary and work mode.

## Feedback

Need another site, filter or field? Open an issue in the Issues tab of the Actor on Apify and say what you need: requests are read, and the most asked ones are built next.
