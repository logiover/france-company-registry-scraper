# France Company Registry Scraper — API / cURL examples

Call the hosted Actor **[logiover/france-company-registry-scraper](https://apify.com/logiover/france-company-registry-scraper)** over the Apify REST API. Documentation only — the Actor runs on Apify. Replace `YOUR_APIFY_TOKEN` with your token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations).

## Run synchronously and get dataset items in one call

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~france-company-registry-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "naf": "10.71C",
    "departement": "75",
    "etatAdministratif": "A",
    "maxResults": 1000
  }'
```

## Software companies in Lyon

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

## Get Excel (XLSX) directly

```bash
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~france-company-registry-scraper/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN&format=xlsx" \
  -H "Content-Type: application/json" \
  -d '{ "section": "C", "region": "84", "categorieEntreprise": "ETI", "maxResults": 500 }' \
  -o france-companies.xlsx
```

## Start an async run (large segment)

```bash
# 1) start
curl -X POST \
  "https://api.apify.com/v2/acts/logiover~france-company-registry-scraper/runs?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{ "departement": "75", "maxResults": 0 }'

# 2) poll the run
curl "https://api.apify.com/v2/actor-runs/RUN_ID?token=YOUR_APIFY_TOKEN"

# 3) fetch the dataset when SUCCEEDED
curl "https://api.apify.com/v2/datasets/DATASET_ID/items?token=YOUR_APIFY_TOKEN&format=csv" -o france-companies.csv
```

Docs: [Apify API reference](https://docs.apify.com/api/v2) · [run-sync-get-dataset-items](https://docs.apify.com/api/v2/act-run-sync-get-dataset-items-post)

More: [README](../README.md) · [CLI](./cli.md) · [JavaScript](./javascript.md) · [Python](./python.md)
