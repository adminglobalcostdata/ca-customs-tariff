# Canada Customs Tariff - 12,463 items with MFN rates

[![Apify Actor](https://img.shields.io/badge/Apify-Actor-1f6feb)](https://apify.com/phonic_lily/ca-customs-tariff) ![Licence](https://img.shields.io/badge/licence-Reproduction_of_Federal_Law_Order-blue) ![Records](https://img.shields.io/badge/records-12%2C463-green)

Search 12,463 Canadian Customs Tariff items (CBSA): MFN duty, preferential tariffs, units, by tariff item or description. Embedded unofficial copy of public federal law, pay per record.

## What you get
- **12,463 records**, each carrying its own `license` and `attribution` fields, ready to republish with the required credit.
- A **100-record free sample** in this repository: [`sample.jsonl`](sample.jsonl) and [`sample.csv`](sample.csv) (opens as a table on GitHub).
- The **full dataset** as a filterable API (JSON, CSV, Excel), no scraping, no login: [Canada Customs Tariff - 12,463 items with MFN rates on Apify](https://apify.com/phonic_lily/ca-customs-tariff).

## One record
```json
{
  "tariff_item": "0101.21.00",
  "hs4": "0101",
  "statistical_suffix": "00",
  "chapter": "01",
  "description": "Live horses, asses, mules and hinnies. - Horses: - Pure-bred breeding animals",
  "unit": "NMB",
  "mfn_tariff": "Free",
  "preferential_tariffs": "CCCT, LDCT, GPT, UST, MXT, CIAT, CT, CRT, IT, PT, COLT, JT, PAT, HNT, KRT, CEUT, UAT, CPTPT, UKT: Free"
}
```

## Quick start
Python:
```python
from apify_client import ApifyClient
client = ApifyClient('<YOUR_APIFY_TOKEN>')
run = client.actor('phonic_lily/ca-customs-tariff').call(run_input={'maxResults': 10})
for item in client.dataset(run['defaultDatasetId']).iterate_items():
    print(item)
```
Or from the command line:
```bash
curl -X POST 'https://api.apify.com/v2/acts/phonic_lily~ca-customs-tariff/run-sync-get-dataset-items?token=<YOUR_APIFY_TOKEN>' \
  -H 'Content-Type: application/json' -d '{"maxResults": 10}'
```
Pricing is pay-per-record on Apify (see the Actor page); the sample here is free.

## Fields
| Field | Description |
|---|---|
| `tariff_item` | Tariff item NNNN.NN.NN. |
| `hs4` | HS heading, derived. |
| `statistical_suffix` | Statistical suffix. |
| `chapter` | Chapter. |
| `description` | Description. |
| `unit` | Unit of measure. |
| `mfn_tariff` | MFN tariff. |
| `preferential_tariffs` | Preferential tariffs text. |

## Data, licence and attribution
CBSA Customs Tariff chapters (HTML tables), reproduced under the Reproduction of Federal Law Order (SI/97-5): anyone may reproduce enactments without charge or permission, provided due diligence is exercised on accuracy and the reproduction is not represented as an official version. Rows are tariff items with an MFN rate; section/heading grouping rows are omitted. Unit '-' is the source's marker. Informational only; the Customs Tariff legislation prevails. Null means the source gives no value; it is never 0.

**Licence:** Reproduction of Federal Law Order (SI/97-5), unofficial copy

**Attribution:** Source: Canada Border Services Agency, Customs Tariff. Reproduced under the Reproduction of Federal Law Order (SI/97-5). Not an official version: the Customs Tariff legislation prevails.

Snapshot date: 2026-07. Empty values are `null`, never 0.

## Cite this dataset
GitHub's *Cite this repository* button reads [`CITATION.cff`](CITATION.cff).

## Feedback
Found an error or want a field added? Open an issue in this repository.

## More open data APIs

Part of the [open data APIs catalogue](https://github.com/adminglobalcostdata/open-data-apis): all datasets by theme, with free samples. Fields, extract and FAQ for this dataset: [adminglobalcostdata.github.io/datasets/ca-customs-tariff.html](https://adminglobalcostdata.github.io/datasets/ca-customs-tariff.html).

Same theme:
- [EU TARIC Tariff Measures - 162k duties by HS code](https://github.com/adminglobalcostdata/eu-taric-tariff-measures)
- [UK Tariff Quotas 2026 - 779 quotas with volumes](https://github.com/adminglobalcostdata/uk-trade-tariff-quotas)
- [US HTS Tariff - 14,300 codes with duty rates](https://github.com/adminglobalcostdata/us-hts-tariff)
- [Australia Working Tariff: 5,735 Codes & Rates](https://github.com/adminglobalcostdata/au-working-tariff)
- [HS Code Concordance - US, EU, Canada, Australia](https://github.com/adminglobalcostdata/customs-hs-code-concordance)
- [HS Code Duties and Trade Flows: US EU CA AU](https://github.com/adminglobalcostdata/hs-code-duties-and-trade-flows)
