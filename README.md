# France Company Registry Scraper — SIREN, SIRET & B2B Leads (No API Key)

[![Apify Actor](https://img.shields.io/badge/Apify-Run%20Actor-00A67E?logo=apify&logoColor=white)](https://apify.com/logiover/france-company-registry-scraper)
[![No API key](https://img.shields.io/badge/No%20API%20key-required-2ea44f)](https://apify.com/logiover/france-company-registry-scraper)
[![Pay per result](https://img.shields.io/badge/Pricing-Pay%20per%20result-1C7ED6)](https://apify.com/logiover/france-company-registry-scraper)
[![Company Registry](https://img.shields.io/badge/Category-Company%20Registry-8B5CF6)](https://apify.com/logiover/france-company-registry-scraper)
[![Export](https://img.shields.io/badge/Export-JSON%20%7C%20CSV%20%7C%20Excel-F59E0B)](https://apify.com/logiover/france-company-registry-scraper)

> ### ▶️ [**Run the France Company Registry Scraper on Apify →**](https://apify.com/logiover/france-company-registry-scraper)
> Scrape France's official company registry (Annuaire des Entreprises / SIREN): SIREN & SIRET, legal form, head-office address, size and director (dirigeant) leads. **No API key, no login.**

Scrape France's **official company registry** — the **Annuaire des Entreprises**, built on the government's SIRENE database — for a clean, structured list of French companies. Filter by **activity, NAF / APE code, department, region, legal form or company size** and get the **SIREN & SIRET identifiers, company name, legal form, head-office address, employee bracket, active/ceased status and director (dirigeant) leads** in analysis-ready JSON. This **France company registry scraper** is the fastest no-code way to build French B2B lead lists, enrich a CRM or run KYC — **no login, no API key, no captcha, up to 10,000 companies per query.**

Every row includes the company's `dirigeants` — président, gérant, directeur général and corporate officers, each with their role (qualité) — so a single run becomes a targeted French prospect list you can export to Excel, CSV or JSON.

> 📄 This repository is **documentation only** — no Actor source code. The Actor runs on the Apify platform — [**open it here**](https://apify.com/logiover/france-company-registry-scraper).

---

## 📚 Table of contents

- [Why this France scraper](#-why-this-france-registry-scraper)
- [What you get](#-what-you-get--output-fields)
- [Use cases](#-use-cases)
- [Quick start (4 ways)](#-quick-start-4-ways)
- [Input reference](#-input-reference)
- [Output reference & sample JSON](#-output-reference)
- [Integrations & automation](#-integrations--automation)
- [Export formats](#-export-formats)
- [FAQ](#-frequently-asked-questions)
- [Related actors](#-related-actors-by-logiover)

## 🏆 Why this France registry scraper?

- **25+ fields per company** — SIREN, SIRET, name, NAF/APE activity, legal form, head-office address, size category and directors in one flat row.
- **Director / officer leads** — each row lists the company's `dirigeants` (président, gérant, directeur général, corporate officers) with their role (qualité).
- **Rich filtering** — search by name/activity, NAF-APE code, activity section (A–U), postcode, department, region, legal form and company-size category.
- **Active vs ceased status** — filter and flag active (`A`) vs ceased (`C`) companies — ideal for KYC and lead quality.
- **Company size category** — filter PME (small/medium), ETI (mid-cap) or GE (large enterprise) and read employee brackets.
- **Geo & address** — full head-office address plus postcode, city, department, region code and latitude/longitude.
- **Escape hatch** — `extraParams` passes any other supported registry query param as raw key/value.
- **Auto-paginate & de-dupe** — up to 10,000 companies per query, de-duped by SIREN.
- **No API key, no login** — only an Apify account is needed.
- **Export to JSON / CSV / Excel** and the full Apify REST API.

## 📦 What you get / output fields

One clean row per company — 25+ fields, flattened from the registry's nested JSON.

| Field | Description |
|-------|-------------|
| `siren` | French **SIREN** identifier (9 digits) |
| `name` | Full company name (nom_complet) |
| `legalName` | Registered legal name (raison sociale) |
| `acronym` | Company acronym (sigle), when present |
| `nafCode` | Main activity code (**NAF / APE**) |
| `nafSection` | Activity section letter (A–U) |
| `legalFormCode` | INSEE legal-form (catégorie juridique) code |
| `companyCategory` | Size category: **PME / ETI / GE** |
| `employeeRange` | INSEE employee-bracket code |
| `employeeYear` | Reference year of the employee bracket |
| `status` | Administrative status: `A` (active) or `C` (ceased) |
| `establishments` | Total number of establishments |
| `openEstablishments` | Number of open / active establishments |
| `createdDate` | Company creation date (YYYY-MM-DD) |
| `siret` | **SIRET** — 14-digit head-office establishment identifier |
| `address` | Head-office full address line |
| `zip` | Head-office postcode |
| `city` | Head-office city (libelle_commune) |
| `departement` | Head-office department code |
| `region` | Head-office INSEE region code |
| `latitude` / `longitude` | Head-office coordinates |
| `directors` | Directors / officers (dirigeants), joined by `; ` with role in parentheses |
| `directorCount` | Number of directors / officers |
| `url` | Annuaire des Entreprises page for the company |
| `scrapedAt` | Scrape timestamp (ISO 8601) |

> 💡 **No emails or phone numbers.** The open SIREN registry does **not** publish company email or phone. You get official identity (SIREN/SIRET), full head-office address, activity, legal form, size and directors — a strong base you can enrich with contact-finder tools.

## 💡 Use cases

- **France B2B lead generation** — build targeted French prospect lists by activity + department with company name, address and directors.
- **Sales prospecting** — filter active firms by NAF code and company size and reach the right officer (président, gérant, directeur général).
- **Market research** — count and profile companies by NAF/APE code, region, size category and creation date.
- **KYC / compliance & due diligence** — verify SIREN / SIRET, legal form and active vs ceased status against the official register.
- **Competitor mapping** — survey every company in a vertical or town and benchmark size and status.
- **CRM enrichment** — look companies up by name or SIREN and append official registry fields.

## 🚀 Quick start (4 ways)

### 1. Apify Console (no code)

1. Open the Actor: **[apify.com/logiover/france-company-registry-scraper](https://apify.com/logiover/france-company-registry-scraper)**.
2. Click **Try for free**.
3. Set filters (e.g. a `naf` code + a `departement`), or just type a name/activity in `query`, and click **Start**.
4. Open the **Output** tab — one row per company, ready to export.

### 2. Apify CLI

```bash
npm install -g apify-cli
apify login
apify call logiover/france-company-registry-scraper --input '{
  "naf": "10.71C",
  "departement": "75",
  "etatAdministratif": "A",
  "maxResults": 1000
}'
```

### 3. API / cURL (run-sync, get dataset items)

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~france-company-registry-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "naf": "62.01Z",
    "codePostal": "69002",
    "maxResults": 2000
  }'
```

### 4. apify-client (JavaScript & Python)

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/france-company-registry-scraper').call({
  section: 'C',            // manufacturing
  region: '84',            // Auvergne-Rhône-Alpes
  categorieEntreprise: 'ETI',
  maxResults: 500,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.dir(items, { depth: null });
```

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/france-company-registry-scraper").call(run_input={
    "query": "conseil informatique",
    "maxResults": 500,
})

for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item["siren"], item["name"], item.get("directors"))
```

> More detailed, copy-pasteable snippets live in [`examples/`](./examples): [CLI](./examples/cli.md) · [API / cURL](./examples/api-curl.md) · [JavaScript](./examples/javascript.md) · [Python](./examples/python.md).

## 📥 Input reference

Every field is optional — run with just a `query`, or combine filters for a precise segment.

| Field | Type | Description |
|-------|------|-------------|
| `query` | string | Free-text search over name / activity / person, e.g. `boulangerie`, `conseil informatique`. |
| `naf` | string | Activity / NAF-APE code, e.g. `62.01Z` (software), `10.71C` (bakery), `56.10A` (restaurants); comma-separate several. |
| `section` | string (dropdown) | Activity section letter A–U, e.g. `C` (manufacturing), `F` (construction), `J` (information & communication). |
| `codePostal` | string | Head-office postcode, e.g. `75001` Paris, `69002` Lyon. |
| `departement` | string (dropdown) | Department code, e.g. `75` Paris, `13` Bouches-du-Rhône, `69` Rhône, `2A` Corse-du-Sud. |
| `region` | string (dropdown) | INSEE region code, e.g. `11` Île-de-France, `84` Auvergne-Rhône-Alpes, `93` PACA. |
| `natureJuridique` | string (dropdown) | Legal form code, e.g. `5710` (SAS), `5499` (SARL), `1000` (sole trader). |
| `categorieEntreprise` | string (dropdown) | Company size: `any` / `PME` / `ETI` / `GE`. |
| `etatAdministratif` | string (dropdown) | Status: `any` / `A` (active — best for leads) / `C` (ceased). |
| `estAssociation` | string (dropdown) | Associations: `any` / `true` (only) / `false` (exclude). |
| `extraParams` | object | Any other raw registry query param as key/value (escape hatch). |
| `maxResults` | integer | Cap (default `200`, `0` = unlimited; the registry caps deep pagination at 10,000 records per query). |
| `useProxy` | boolean | Route through Apify Proxy. Default `true`. |
| `proxyConfiguration` | object | Proxy override — the default AUTO proxy is plenty for the open registry. |

> **Finding NAF/APE & region codes:** NAF/APE codes use the `nn.nnX` format (`62.01Z` software, `10.71C` bakery, `56.10A` restaurants). Region codes are INSEE 2-digit codes (`11` Île-de-France, `84` Auvergne-Rhône-Alpes). Or just use `query` for a name search and read the `nafCode` / `region` columns in the output.

## 📤 Output reference

One clean row per company — 25+ fields. Trimmed sample record:

```json
{
  "siren": "478455793",
  "name": "BOULANGERIES BG (B B G)",
  "legalName": "BOULANGERIES BG",
  "acronym": "B B G",
  "nafCode": "10.71C",
  "nafSection": "C",
  "legalFormCode": "5710",
  "companyCategory": "GE",
  "employeeRange": "22",
  "employeeYear": "2023",
  "status": "A",
  "establishments": 596,
  "openEstablishments": 574,
  "createdDate": "2004-08-25",
  "siret": "47845579305205",
  "address": "615 AVENUE DE LA CHAFFINE 13160 CHATEAURENARD",
  "zip": "13160",
  "city": "CHATEAURENARD",
  "departement": "13",
  "region": "93",
  "latitude": "43.8903640316375",
  "longitude": "4.82612901648503",
  "directors": "BERNARD BLACHERE (Président de SAS); MARIE BLACHERE (Directeur Général); HOLDING BERNARD BLACHERE (Président de SAS)",
  "directorCount": 3,
  "url": "https://annuaire-entreprises.data.gouv.fr/entreprise/478455793",
  "scrapedAt": "2026-07-06T00:00:00.000Z"
}
```

## 🔌 Integrations & automation

- **Schedules** — run on a [schedule](https://docs.apify.com/platform/schedules) to refresh your French company segments daily, weekly or monthly.
- **Webhooks** — trigger downstream systems on run completion via [Apify webhooks](https://docs.apify.com/platform/integrations/webhooks).
- **Google Sheets / CRM / BI tools / S3** — push companies to your stack through Apify's [integrations](https://docs.apify.com/platform/integrations).
- **Zapier / Make / n8n / Pipedream** — build automated France B2B lead pipelines and enrichment flows.
- **REST API** — read results live from the [dataset API](https://docs.apify.com/api/v2).

## 📦 Export formats

Every run writes to an Apify dataset that exports in one click to:

- **JSON**
- **JSONL** (newline-delimited)
- **CSV**
- **Excel (XLSX)**
- **XML**
- **HTML table** / **RSS**

One company = one row. Export from the Console or pull any format via the API.

## ❓ Frequently Asked Questions

### How do I scrape French company data (SIREN / SIRET)?
Set filters — for example a `naf` activity code plus a `departement` — or just type a name/activity in `query`, and run the Actor. It queries France's official registry, auto-paginates, de-dupes by SIREN and returns one clean JSON row per company with SIREN, SIRET, legal form, address, size and directors — no code required.

### Does France have a public company API — is this an API alternative?
Yes. The French government publishes the **Annuaire des Entreprises** as a fully open JSON API built on the official SIRENE database. This Actor is a friendly, filterable **recherche-entreprises / SIRENE API alternative**: set filters in a form, run, and download a clean dataset with pagination handled and nested fields flattened — **no key, no login, no signup**.

### Can I get French company data without an API or login?
Yes. There is no registry account, login or API key required — only an Apify account. The Actor reads publicly available registry data over direct HTTP and returns it as a structured dataset.

### Does it include director / officer names?
Yes — every row lists the company's **dirigeants** (directors / officers): président, manager (gérant), CEO (directeur général) and any corporate officers, each with their role (qualité), straight from the official open data.

### Does it include company emails and phone numbers?
No. The open SIREN registry does **not** publish company email or phone numbers, so those fields are not available here. You get the official company identity (SIREN/SIRET), head-office address, activity, legal form, size and directors — a strong base to enrich with contact-finder tools.

### How do I export French company data to CSV or Excel?
Run the Actor, then export the resulting dataset as **CSV, JSON, Excel or XML** from the Apify Console, or pull it via the Apify API. Every run writes one row per company, ready for spreadsheets or your CRM.

### How much data can I get?
The registry hard-caps deep pagination at **10,000 records per query**. For larger segments, split your run by department, postcode or activity code and combine the datasets. Set `maxResults` to control the cap per run.

### How do I get a list of restaurants in Paris with SIREN numbers?
Set `naf` to `56.10A` (restaurants) and `departement` to `75` (Paris), then run. You get every Paris restaurant with SIREN, SIRET, address and directors, ready to export to CSV.

### Can I filter active companies only?
Yes. Set `etatAdministratif` to `A` to keep only active companies — the best-quality base for lead generation — or `C` for ceased/closed companies. Combine with `categorieEntreprise` (PME / ETI / GE) to target a company-size band.

### Is scraping the Annuaire des Entreprises legal?
This Actor reads only the **official open data** the French government publishes under an open licence (Licence Ouverte / Etalab). Credit the source (Annuaire des Entreprises / data.gouv.fr) and follow the applicable terms and law, e.g. **GDPR** when handling director names.

## 🔗 Related actors by logiover

Building a cross-border company dataset? Pair France with the rest of the official-registry suite:

| Country / registry | Actor |
|---|---|
| 🇬🇧 UK | [UK Companies House Bulk Scraper](https://apify.com/logiover/uk-companies-house-bulk-scraper) |
| 🇫🇮 Finland | [Finland Company Registry Scraper](https://apify.com/logiover/finland-company-registry-scraper) |
| 🇸🇪 Sweden | [Allabolag Scraper](https://apify.com/logiover/allabolag-scraper) |

👉 Browse all **[logiover actors on Apify Store](https://apify.com/logiover)** — 180+ scrapers across company registries, real estate, jobs, crypto, social media & B2B data.

---

## 📄 Documentation only

This repository contains **documentation only** — no Actor source code. The Actor runs on the Apify platform.

▶️ **Run it:** **[apify.com/logiover/france-company-registry-scraper](https://apify.com/logiover/france-company-registry-scraper)**

Licensed under the [MIT License](./LICENSE) · © 2026 logiover. Not affiliated with, endorsed by, or sponsored by the French government or data.gouv.fr. The underlying data is published as official open data (Licence Ouverte / Etalab).
