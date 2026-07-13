# France Company Registry Scraper — JavaScript (apify-client) examples

Call the hosted Actor **[logiover/france-company-registry-scraper](https://apify.com/logiover/france-company-registry-scraper)** from Node.js with the official [`apify-client`](https://www.npmjs.com/package/apify-client). Documentation only — the Actor runs on Apify.

## Install

```bash
npm install apify-client
```

## Scrape an activity + department and read companies

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: 'YOUR_APIFY_TOKEN' });

const run = await client.actor('logiover/france-company-registry-scraper').call({
  naf: '10.71C',        // bakery
  departement: '75',    // Paris
  etatAdministratif: 'A',
  maxResults: 1000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
for (const c of items) {
  console.log(c.siren, c.name, c.city, c.directors ?? '');
}
```

## Build a director (dirigeant) lead list

```javascript
const run = await client.actor('logiover/france-company-registry-scraper').call({
  naf: '62.01Z',        // software
  region: '11',         // Île-de-France
  etatAdministratif: 'A',
  maxResults: 2000,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();

const leads = items
  .filter((c) => c.directorCount > 0)
  .map((c) => ({
    company: c.name,
    siren: c.siren,
    directors: c.directors,
    city: c.city,
    naf: c.nafCode,
  }));

console.log(`${leads.length} companies with named directors`);
```

## Enrich a single company by name or SIREN

```javascript
const run = await client.actor('logiover/france-company-registry-scraper').call({
  query: 'BOULANGERIES BG',
  maxResults: 5,
});

const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.dir(items[0], { depth: null });
```

## Export to Excel

```javascript
import { writeFileSync } from 'node:fs';

const buffer = await client.dataset(run.defaultDatasetId).downloadItems('xlsx');
writeFileSync('france-companies.xlsx', buffer);
```

Docs: [apify-client JS](https://docs.apify.com/api/client/js/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [Python](./python.md)
