# France Company Registry Scraper — Python (apify-client) examples

Call the hosted Actor **[logiover/france-company-registry-scraper](https://apify.com/logiover/france-company-registry-scraper)** from Python with the official [`apify-client`](https://pypi.org/project/apify-client/). Documentation only — the Actor runs on Apify.

## Install

```bash
pip install apify-client
```

## Scrape an activity + department and read companies

```python
from apify_client import ApifyClient

client = ApifyClient("YOUR_APIFY_TOKEN")

run = client.actor("logiover/france-company-registry-scraper").call(run_input={
    "naf": "10.71C",       # bakery
    "departement": "75",   # Paris
    "etatAdministratif": "A",
    "maxResults": 1000,
})

for c in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(f"{c['siren']} — {c['name']} — {c.get('city', '')}")
```

## Build a director (dirigeant) lead list

```python
run = client.actor("logiover/france-company-registry-scraper").call(run_input={
    "naf": "62.01Z",       # software
    "region": "11",        # Île-de-France
    "etatAdministratif": "A",
    "maxResults": 2000,
})

leads = []
for c in client.dataset(run["defaultDatasetId"]).iterate_items():
    if c.get("directorCount", 0) > 0:
        leads.append({
            "company": c["name"],
            "siren": c.get("siren"),
            "directors": c.get("directors"),
            "city": c.get("city"),
            "naf": c.get("nafCode"),
        })

print(f"{len(leads)} companies with named directors")
```

## Segment by NAF code with pandas

```python
import pandas as pd

run = client.actor("logiover/france-company-registry-scraper").call(run_input={
    "section": "C",        # manufacturing
    "region": "84",        # Auvergne-Rhône-Alpes
    "maxResults": 2000,
})

items = list(client.dataset(run["defaultDatasetId"]).iterate_items())
df = pd.DataFrame(items)
print(df.groupby("nafCode")["siren"].count().sort_values(ascending=False).head(15))
```

## Export to Excel

```python
with open("france-companies.xlsx", "wb") as f:
    f.write(client.dataset(run["defaultDatasetId"]).download_items(item_format="xlsx"))
```

Docs: [apify-client Python](https://docs.apify.com/api/client/python/)

More: [README](../README.md) · [CLI](./cli.md) · [API / cURL](./api-curl.md) · [JavaScript](./javascript.md)
