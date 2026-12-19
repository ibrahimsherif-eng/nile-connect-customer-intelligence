# Nile Connect · Telecom Customer Data

![Format](https://img.shields.io/badge/Data-CSV-087F5B)

A starting point for investigating customer churn and service usage. The current repository contains three raw tables. Cleaning, segmentation, churn modeling and evaluation remain future work.

## Data map

All three files live in [Unclean_dataset](Unclean_dataset). The spellings below match the files on disk.

| File | Fields to inspect | Relationship |
| --- | --- | --- |
| `Customers.csv` | Tenure, plan, contract, monthly bill in EGP, support calls, churn | Candidate customer key is `customer_id` |
| `usage_behaviusage_behavior.csv` | Daily data volume, streaming, calls and roaming | Shares `customer_id` with customers |
| `service_transactions .csv` | Transaction ID and service | Header has no customer key. There is a space before the extension. |

## Inspect without printing customer records

Run this from the repository root using Python 3. No third-party packages are required.

```python
import csv
from pathlib import Path

for path in sorted(Path("Unclean_dataset").glob("*.csv")):
    with path.open(encoding="utf-8-sig", newline="") as stream:
        rows = csv.reader(stream)
        columns = next(rows)
        print(path.name, columns, sum(1 for _ in rows))
```

## Analysis plan

1. Establish provenance, reuse permissions and the observation window.
2. Check missing IDs, duplicate keys and unmatched customers before combining usage and account data. Keep transactions separate until a documented relationship is available.
3. Define when churn is measured. Exclude features observed after that cutoff, then compare a baseline against a held-out split.

No trained model, dashboard or verified performance results are included.

Ibrahim Sherif
