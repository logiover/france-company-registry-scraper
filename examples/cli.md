# France Company Registry Scraper — Apify CLI examples

Run the hosted Actor **[logiover/france-company-registry-scraper](https://apify.com/logiover/france-company-registry-scraper)** from your terminal with the Apify CLI. Documentation only — the Actor runs on Apify.

## Install & log in

```bash
npm install -g apify-cli
apify login
```

## Bakeries in Paris (active only)

```bash
apify call logiover/france-company-registry-scraper --input '{
  "naf": "10.71C",
  "departement": "75",
  "etatAdministratif": "A",
  "maxResults": 1000
}'
```

## Software companies in Lyon

```bash
apify call logiover/france-company-registry-scraper --input '{
  "naf": "62.01Z",
  "codePostal": "69002",
  "maxResults": 2000
}'
```

## Mid-cap (ETI) manufacturers in Auvergne-Rhône-Alpes

```bash
apify call logiover/france-company-registry-scraper --input '{
  "section": "C",
  "region": "84",
  "categorieEntreprise": "ETI",
  "maxResults": 500
}'
```

## Restaurants in Paris with SIREN

```bash
apify call logiover/france-company-registry-scraper --input '{
  "naf": "56.10A",
  "departement": "75",
  "etatAdministratif": "A",
  "maxResults": 1000
}'
```

## Save the output to a local file

```bash
apify call logiover/france-company-registry-scraper \
  --input '{ "query": "conseil informatique", "maxResults": 500 }' \
  --output-dataset > france-companies.json
```

Docs: [Apify CLI reference](https://docs.apify.com/cli)

More: [README](../README.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md) · [Python](./python.md)
