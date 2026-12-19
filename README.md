# Nile Connect · Telecom Customer Data

Three raw telecom tables support a first investigation into churn and service usage. **Only 2,000 of 3,000 distinct account IDs have matching usage records.** This guide shows how to reproduce that count before deciding which records to keep.

[Table definitions](#data-map) · [Coverage check](#can-the-tables-be-joined) · [Analysis plan](#analysis-plan)

## Data map

All three files live in [Unclean_dataset](Unclean_dataset). The spellings below match the files on disk.

| File | Fields to inspect | Relationship |
| --- | --- | --- |
| `Customers.csv` | Tenure, plan, contract, monthly bill in EGP, support calls, churn | Candidate customer key is `customer_id` |
| `usage_behaviusage_behavior.csv` | Daily data volume, streaming, calls and roaming | Shares `customer_id` with customers |
| `service_transactions .csv` | Transaction ID and service | Header has no customer key. There is a space before the extension. |

## Inspect the schema locally

Run both examples from the repository root with Python 3. They print column names and aggregate counts without displaying account records.

No third-party packages are required.

```python
import csv
from pathlib import Path

for path in sorted(Path("Unclean_dataset").glob("*.csv")):
    with path.open(encoding="utf-8-sig", newline="") as stream:
        rows = csv.reader(stream)
        columns = next(rows)
        print(path.name, columns, sum(1 for _ in rows))
```

## Can the tables be joined?

![Two thousand of three thousand distinct customer IDs have a usage row](docs/assets/coverage.svg)

*Computed from exact identifier strings in this checkout. Counts exclude headers and precede deduplication.*

| Table | Rows | Columns | Distinct first-column keys |
| --- | ---: | ---: | ---: |
| Customers | 3,015 | 18 | 3,000 customer IDs |
| Usage | 2,000 | 13 | 2,000 customer IDs |
| Service transactions | 12,993 | 2 | 4,500 transaction IDs |

An inner join would omit **1,000 distinct customer IDs**. A left join retains them, but first examine the 15 excess account rows. Repeated identifiers may represent different observations. A missing usage row cannot be interpreted as zero usage without further evidence.

```mermaid
flowchart TD
    A[Customer records] --> B[Audit repeated IDs]
    B --> C[Define one row per customer]
    D[Usage records] --> E[Check key uniqueness]
    C --> F[Proposed left join]
    E --> F
    F --> G[Flag missing usage]
    H[Transaction and service] --> I[Separate service analysis]
```

*Proposed preparation workflow. The service file cannot be attached to customers using the current headers.*

### Reproduce the coverage check

```python
import csv
from pathlib import Path

def keys(filename):
    path = Path("Unclean_dataset") / filename
    with path.open(encoding="utf-8-sig", newline="") as stream:
        return [row["customer_id"] for row in csv.DictReader(stream)]

accounts = keys("Customers.csv")
usage = keys("usage_behaviusage_behavior.csv")
print("Excess account rows", len(accounts) - len(set(accounts)))
print("Matched IDs", len(set(accounts) & set(usage)))
print("Without usage", len(set(accounts) - set(usage)))
```

For churn work, split by customer so repeated records cannot cross the train/test boundary. A first analysis should compare churn prevalence for accounts with and without a usage match. Confirm the collection period before using late payments or support calls as predictors.

## Analysis plan

1. Establish provenance, reuse permissions and the observation window.
2. Check missing IDs, duplicate keys and unmatched customers before combining usage and account data. Keep transactions separate until a documented relationship is available.
3. Define when churn is measured. Exclude features observed after that cutoff, then compare a baseline against a held-out split.

No trained model, dashboard or verified performance results are included.

Ibrahim Sherif
